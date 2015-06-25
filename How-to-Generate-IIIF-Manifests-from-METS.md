There has been some interest around how to get existing objects with structural metadata into IIIF Presentation format for use in IIIF-compatible page turners.  I have decided to document my own efforts in hopes that others can see how [osullivan](https://github.com/IIIF/osullivan) is used for this purpose.  Below is a recipe for a barebones Rails 4 utility app that will make a simple object out of a METS file, and serve it up as a IIIF manifest when requested.  If you have a basic understanding of Rails you should be able to follow along and customize it to work with your own METS variants.  If you're only interested in using osullivan you can skip to the [Building the Manifest](#building-the-manifest) section.

## Setting up the App
The two tools we will need for the job are Nokogiri for parsing the METS XML and osullivan for building the IIIF Manifest.  After creating your new app, add the following lines to your Gemfile:

```
...

# Use Nokogiri for XML parsing
gem 'nokogiri', '>= 1.6.6.2'

# Use osullivan for Manifest creation
gem 'osullivan', '>= 0.0.3'

...
``` 

Let's generate our Metadata model and run the migration to create the table:

```
rails generate scaffold Metadata mets:longtext manifest:longtext title:string objid:string
bundle exec rake db:migrate
```

So, the idea is that we can create a new object by pasting a METS file into a text box.  When saved, the app will extract the title and objid from the METS, and generate a Manifest that will be served when '.json' is tacked onto the end of the object's "show" URL.  We will deal with the ```make_manifest``` method later, but we can add it to the callback list:

```
...
before_create :set_title, :set_objid, :make_manifest
before_update :set_title, :set_objid, :make_manifest

  private
    def set_title
      mets_doc  = Nokogiri::XML(self.mets)
      self.title = mets_doc.xpath('(//mods:titleInfo/mods:title/text())[1]', 'mods' => 'http://www.loc.gov/mods/v3')
      self.title.blank? ? "untitled" : self.title
    end

  private
    def set_objid
      mets_doc  = Nokogiri::XML(self.mets)
      self.objid = mets_doc.xpath('string(//mets:mets/@OBJID)', 'mets' => 'http://www.loc.gov/METS/')
    end

...

```

Next, we're going to make sure that we can get to the object using the OBJID instead of the Rails internal id.  We will use the objid to allow the new app to play nice with the rest of our infrastructure which uses the persistent "objid" identifier to refer to objects.

```
...

  def to_param
    objid
  end

  #our objid is a string, so if it's an integer, then fall back to find the object via the Rails ID 
  def self.find(input)
    input.to_i == 0 ? find_by_objid(input) : super
  end

...
```
## Building the Manifest

Start building a manifest with osullivan

```
...
  private
    def make_manifest
      seed = {
        '@id' => 'http://localhost:3000/metadata/#{self.objid}',
        'label' => self.title
      }
      # Any options you add are added to the object
      self.manifest = IIIF::Presentation::Manifest.new(seed)
    end
...
```
_**Note:** for some reason, I needed to add ``` require 'iiif/presentation' ``` to the top of the model file even though it's in the Gemfile.  May not be loading correctly._

I spun up the rails server and noticed the json data in the manifest textarea after creating a record.  Huzzzaaah! A baby manifest!  While we're at it, let's add a Sequence:

```
# make a sequence
sequence = IIIF::Presentation::Sequence.new()
sequence['@id'] = "#{m['@id']}/seq/"
m.sequences << sequence
```
## Dealing with METS
Now we're starting to really get our hands dirty.  The next step is to iterate over the mets:structMap and add sequences and canvases and images to grow our baby manifest. So, yet again, we create a Nokogiri doc from the METS, get our ordered list, and also grab all the image files from the fileSec:

```
mets_doc  = Nokogiri::XML(self.mets)

#get structMap ... start with ordered image list
ol = mets_doc.xpath('//mets:structMap/mets:div/mets:div[@TYPE="OrderedList"]/mets:div', 'mets' => 'http://www.loc.gov/METS/')

#get fileSec
files = mets_doc.xpath('//mets:fileSec/mets:fileGrp[@USE="deliverables"]/mets:file', 'mets' => 'http://www.loc.gov/METS/', 'xlink' => 'http://www.w3.org/1999/xlink')
```

Our mets:file references have two different identifiers in addition to a URN associated with them.  One identifier (@ADMID) is used by the mets:techMD section and the other (@ID) is used by mets:structMap section.  In order to easily access both sections from our file, I'm going to create a hash with both of these identifiers:

```
files_hash = Hash.new

files.each do |file|
  fid = file.xpath('string(@ID)', 'mets' => 'http://www.loc.gov/METS/', 'xlink' => 'http://www.w3.org/1999/xlink')
  fadmid = file.xpath('string(@ADMID)', 'mets' => 'http://www.loc.gov/METS/', 'xlink' => 'http://www.w3.org/1999/xlink')
  files_hash[fid] = fadmid
end  
```
It's trivial to get the label and order number from our structMap, and now we can use that file_hash to get at the image dimensions to set on each canvas: 

```
ol.each do |item|
        label = item.xpath('string(@LABEL)', 'mets' => 'http://www.loc.gov/METS/')
        order = item.xpath('string(@ORDER)', 'mets' => 'http://www.loc.gov/METS/')
        item_id = item.xpath('string(mets:fptr/@FILEID)', 'mets' => 'http://www.loc.gov/METS/')

        item_aid = files_hash[item_id]

        iw = '//techMD[@ID="' + item_aid + '"]//imageWidth/text()'
        ih = '//techMD[@ID="' + item_aid + '"]//imageHeight/text()'

        img_width = mets_doc.xpath(iw, 'mets' => 'http://www.loc.gov/METS/').to_s
        img_height = mets_doc.xpath(ih, 'mets' => 'http://www.loc.gov/METS/').to_s
	
         # let's print out the img_width to make sure this is working...
	puts img_width
end
```
Uh oh!  Nothing!  Looking at the mets:techMD section I think there's a namespace issue in getting at our image dimensions:

```
<mets:techMD ID="uoma">
  <mets:mdWrap MDTYPE="NISOIMG">
    <mets:xmlData>
      <mix xmlns="http://www.loc.gov/mix/v20" xsi:schemaLocation="http://www.loc.gov/mix/v20 http://www.loc.gov/standards/mix/mix20/mix20.xsd">
        <BasicImageInformation>
          <BasicImageCharacteristics>
            <imageWidth>5674</imageWidth>
            <imageHeight>7200</imageHeight>
          </BasicImageCharacteristics>
        </BasicImageInformation>
      </mix>
    </mets:xmlData>
  </mets:mdWrap>
</mets:techMD>
```

I'm sure there's a better way to do this, but I don't mind being a bit sloppy here in the interest of getting working code.  I'm going to clone the mets_doc and wipe out the namespaces with Nokogiri's ```remove_namespaces``` method for this one step:

```
slop = mets_doc.clone
slop.remove_namespaces!

ol.each do |item|
        label = item.xpath('string(@LABEL)', 'mets' => 'http://www.loc.gov/METS/')
        order = item.xpath('string(@ORDER)', 'mets' => 'http://www.loc.gov/METS/')
        item_id = item.xpath('string(mets:fptr/@FILEID)', 'mets' => 'http://www.loc.gov/METS/')

        item_aid = files_hash[item_id]

        iw = '//techMD[@ID="' + item_aid + '"]//imageWidth/text()'
        ih = '//techMD[@ID="' + item_aid + '"]//imageHeight/text()'

        img_width = slop.xpath(iw, 'mets' => 'http://www.loc.gov/METS/').to_s
        img_height = slop.xpath(ih, 'mets' => 'http://www.loc.gov/METS/').to_s
	
        # let's print out the img_width to make sure this is working...
	puts img_width
end
```
## Adding Canvases
Hooray, it works! Now we can remove our puts statement and actually add all this data to the Canvas.  The full block would look like this:
```
ol.each do |item|
  label = item.xpath('string(@LABEL)', 'mets' => 'http://www.loc.gov/METS/')
  order = item.xpath('string(@ORDER)', 'mets' => 'http://www.loc.gov/METS/')
  item_id = item.xpath('string(mets:fptr/@FILEID)', 'mets' => 'http://www.loc.gov/METS/')
  #the techmd uses the ADMID so we need to use our files_hash as a "lookup table"
  item_aid = files_hash[item_id]

  iw = '//techMD[@ID="' + item_aid + '"]//imageWidth/text()'
  ih = '//techMD[@ID="' + item_aid + '"]//imageHeight/text()'
  i_urn = '//mets:file[@ADMID="' + item_aid +'"]/mets:FLocat/@xlink:href'

  img_width = slop.xpath(iw, 'mets' => 'http://www.loc.gov/METS/').to_s
  img_height = slop.xpath(ih, 'mets' => 'http://www.loc.gov/METS/').to_s
  img_id = mets_doc.xpath(i_urn, 'mets' => 'http://www.loc.gov/METS/', 'xlink' => 'http://www.w3.org/1999/xlink').to_s.sub(/^urn:pudl:images:deliverable:/,'')

  canvas = IIIF::Presentation::Canvas.new()
  canvas['@id'] = "#{m['@id']}/canvas/#{order}"

  canvas.width = img_width.to_i
  canvas.height = img_height.to_i
  canvas.label = label

  # placeholder: put the code for adding images here

  m.sequences.first.canvases << canvas
  self.manifest = m.to_json(pretty:false)
end
```
## Adding Images
So, that is a long block.  In fact, we're going to need to make it longer because in the same pass we are going to want to add the Images to the Canvas before adding it to the sequence.  The following code replaces the "placeholder" comment in the previous example:

```
...
service = IIIF::Presentation::Resource.new('@context' => 'http://iiif.io/api/image/2/context.json', 'profile' => 'http://iiif.io/api/image/2/level2.json', '@id' => "http://libimages.princeton.edu/loris2/#{img_id}")

image = IIIF::Presentation::ImageResource.new()

image['@id'] = "http://libimages.princeton.edu/loris2/#{img_id}/full/#{img_width},#{img_height}/0/default.jpg"
image.format = "image/jpeg"
image.width = canvas.width
image.height = canvas.height
image.service = service

images = IIIF::Presentation::Resource.new('@type' => 'oa:Annotation', 'motivation' => 'sc:painting', '@id' => "#{canvas['@id']}/images", 'resource' => image)

canvas.images << images
...
```
## Wrapping Up
You'll probably want to clean up your Views so that it's not spilling giant text blobs of metadata to the "show" view, and so you can't actually edit the Manifest.  The last thing we want to do is make sure it's serving up just the manifest when a json request is made to the object.  So, in the ```metadata_controller.rb``` file you can flesh out the show like this:

```
  def show
    respond_to do |format|
      format.html { render :show }
      format.json { render :json => @metadatum.manifest}
    end
  end
```

And there you have it, we just made our METS presentable.  Spiiiffy!  Fork the [full app](https://github.com/sdellis/spiiiffy) and modify it for your own purposes. 