Table of content:

1. Structure
2. Selectors
3. Properties
4. Property Ordering
5. Vendor Prefixes

### Property Ordering - Concentric CSS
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