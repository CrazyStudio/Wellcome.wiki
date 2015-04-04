# git

When creating a new branch:
* Small caps
* underscore as space
* Informing 

Good: `git branch new_feature`

Good: `git branch new_longer_feature_name`

Bad: `newFeature`

Bad: `something_23124`

Bad: `New_feature`

# HTML

# PHP

**Adding a filter or action.**

**Use:** `add_filter( 'wp_title'...` _( a space and single quotes )_

Not: `add_filter( "wp_title"...` or `add_filter('wp_title'...`

# SASS Code Standard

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




# JS