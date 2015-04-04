Add something in the future:

* Use underscore in Sass variables as colours and also mix-ins. 

**Good:** `$site_static_color`

**Bad:** `$site-static-color`

* Use dash in all HTML id's and classes.

**Good:** `#site-header`

**Bad:** `site_header` 

* Use dash 


# git

When creating a new branch:
* Small caps
* underscore as space
* Informing 

**Great:** `git branch site_header_html`

**Great:** `git branch site_header_to_wordpress`

**Great:** `git branch site_header_to_redux`

Good: `git branch new_feature`

Good: `git branch new_longer_feature_name`

Bad: `git branch newFeature`

Bad: `git branch something_23124`

Bad: `git branch New_feature`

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