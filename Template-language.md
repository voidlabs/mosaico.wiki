# Work in progress
We currently have a complete "low level" template language: we are working on a simpler template language to get started solving most content-editing issues without the need to learn a whole language...
Stay tuned, and contact us to let us know your needs, so we can take them into consideration for the next releases!

# Where to start
Go to templates, create a new folder e.g. "mytemplate" and name your template "mytemplate/template-mytemplate.html". THen go to "index.html" and look for "viewModel" initialization and add your template reference there, so to make it show up in your index.
```grunt makeThumbs:main:mytemplate``` will create the needed thumbnails for your template

# STEP1: Defining blocks
As a start you need a data-ko-container="main" on the wrapper tag that contains your blocks and a data-ko-block="nameOfYouBlock" in each children of this container that you want to be draggable/droppable in the container.

At this time you can only have a single "container" and it has to be named "main".

Make sure the container is not a <table> because the browser will ad a <tbody> tag that will be the only children.
So data-ko-container should be added to a <div> or a <td>.
Also, at this time it is not supported to use it on <tbody> because we don't support having blocks defined on <tr> tags. Your blocks should be defined in <tables> tags (this is also a best practice for creating email because some email client is not happy to have one big long table, and it is better to have separate tables that looks like a single one.

Blocks can be defined as "standalone" (not inside a container) or as children of the container: in the latter case you cannot have more tags between the container and the blocks.

data-ko-block="internalNameOfYourBlock" attribute must be added to every block your want to define. children of a data-ko-container not including the data-ko-block will be discarded (your can use to sample your template when you open it in a browser, but they will be dropped by mosaico).

Use the "Block" postfix when you name your block.

Also make sure running an html validator in your template so to avoid wasting time in weird behaviours: mosaico parser may not be forgiving like your browser.

Once you defined your blocks you should be able to run the makeThumbs script and to load your template in mosaico: it should give you on the left the list of your draggable blocks with their thumbnails and on the right you should see your template where data-ko-container has been emptied and accept your blocks to be dropped there.

# WARNING
Here is just a raw list of language constructs: at this time you can't learn from this document. Get in touch with us so we know there is interest in learning Mosaico template-language!

## Current language structures

### data-ko Attributes:

data-ko-display="condition" => the element and children are displayed only when condition is true.

data-ko-wrap="condition" => if condition is false this element is removed (but the content is kept)

data-ko-container="main" (container name must be "main" at this time) => defines the block container
- at this time you can't use this on <table> or <tbody> or <tr>. Use it on <td> or <div> tags.

data-ko-block="blockname" => defines a new block 

data-ko-editable="propname" => define an editable content (image or text)
- for img: data-ko-placeholder-height/data-ko-placeholder-width
- for inline elements, or for div: mosaico automatically use the multiline editing (and the big toolbar) when you use data-ko-editable on <td> or <div> tags while it uses the single line editing (and the smaller toolbar) when you use it on other tags.

data-ko-link="propname" => alias for data-ko-unwrap + -ko-attr-href


### -ko-properties as CSS styles:


-ko-bind-text: @prop => replaces the content of the tag with the text contained in prop variable

-ko-bind-html: @prop => replaces the content of the tag with the html contained in prop variable

-ko-attr-#attrname#: @prop => replaces the value of the attribute #attrname# with the value of prop

-ko-#propertyname#: @prop => replaces the value of the CSS property #propertyname# with the value of prop variable.


#### Shorthands
border-color: red transparent; -ko-border-color: @borderColor transparent;

#### Values needing non spaced concatenation
font-size: 30px; -ko-font-size: @[vertical]px;
background-image: url('background.png'); -ko-background-image: url('@[backgroundSrc]');

#### Expressions
width: 50px 3px; -ko-width: @[100 - imageWidth]px 3px;
#### Ternary
width: 50px 3px; -ko-width: @[imageWith]px @[imageWith > 100 ? 10 : 5]px;

## ADVANCED

    <style>
    @supports -ko-blockdefs {
      type { 
        label: ...;
        widget|extend|properties: ...;
        help: ....;
      }
      type:preview { ... }
    }
    </style>

[data-ko-block=blockName] special selector



When referencing a variable for the first time it will be automatically defined.

When you use -ko-attr-* or -ko-* it must be preceeded by the related attribute/property that will be used as default value.
