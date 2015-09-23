# Work in progress
We currently have a complete "low level" template language: we are working on a simpler template language to get started solving most content-editing issues without the need to learn a whole language...
Stay tuned, and contact us to let us know your needs, so we can take them into consideration for the next releases!

# WARNING
Here is just a raw list of language constructs: at this time you can't learn from this document. Get in touch with us so we know there is interest in learning Mosaico template-language!

## Current language structures

### data-ko Attributes:

data-ko-display="condition" => the element and children are displayed only when condition is true.

data-ko-wrap="condition" => if condition is false this element is removed (but the content is kept)

data-ko-block="blockname" => defines a new block 

data-ko-editable="propname" => define an editable content (image or text)
- for img: data-ko-placeholder-height/data-ko-placeholder-width
- for inline elements, or for div.

data-ko-container="main" (container name must be "main" at this time) => defines the block container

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
