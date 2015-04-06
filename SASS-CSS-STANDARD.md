Table of content:

1. Structure
2. Selectors
3. Properties
4. Property Ordering
5. Vendor Prefixes

### 4. Property Ordering - Concentric CSS
This is a ordering system where you take outside-in approach. You take the most important items and go down in important and how the box model apply the properties.  

* All production ready code needs to be in this format.
* We use a link-break between the property groups.

**All CSS properties, in order.**

    display: ;
    position: ;
    top: ;
    right: ;
    bottom: ;
    left: ;
 
    float: ;
    clear: ;

    visibility: ;
    opacity: ;
    z-index: ;

    margin: ;
    margin-top: ;
    margin-right: ;
    margin-bottom: ;
    margin-left: ;

    outline: ;

    border: ;
    border-top: ;
    border-right: ;
    border-bottom: ;
    border-left: ;

    border-width: ;
    border-top-width: ;
    border-right-width: ;
    border-bottom-width: ;
    border-left-width: ;

    border-style: ;
    border-top-style: ;
    border-right-style: ;
    border-bottom-style: ;
    border-left-style: ;

    border-color: ;
    border-top-color: ;
    border-right-color: ;
    border-bottom-color: ;
    border-left-color: ;

    background: ;
    background-color: ;
    background-image: ;
    background-repeat: ;
    background-position: ;
    cursor: ;

    padding: ;
    padding-top: ;
    padding-right: ;
    padding-bottom: ;
    padding-left: ;

    width: ;
    min-width: ;
    max-width: ;

    height: ;
    min-height: ;
    max-height: ;

    overflow: ;

    list-style: ;
    caption-side: ;

    table-layout: ;
    border-collapse: ;
    border-spacing: ;
    empty-cells: ;

    vertical-align: ;

    text-align: ;
    text-indent: ;
    text-transform: ;
    text-decoration: ;

    line-height: ;
    word-spacing: ;
    letter-spacing: ;
    white-space: ;
    color: ;

    font: ;
    font-family: ;
    font-size: ;
    font-weight: ;

    content: ;
    quotes: ;

Credit: brandon-rhodes





* Default z-index start at 10

## _bits file
The _bits is the file that store all global variables, colours and simple mix-ins. Its kind of like a fast dumping ground when you create a theme. Make sure that this file is not to big.

### **Tips and Tricks**

**Use map-get() when referring to colours.**

>  **_bits.scss**

>  $ui-color: (

>    brand         : #0081BA,

>    brand-light   : #9ACCE2,

>    brand-dark    : #036,

>    bad-news      : #C60C0C,

>    good-news     : #97C70A

>  );


> **references in other file**

> .foo {
>   color: map-get($ui-color, brand);
> }