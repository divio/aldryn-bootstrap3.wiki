### Carousel

> A slideshow component for cycling through elements, like a carousel. Nested carousels are not supported.


### Introduction

The basic dom structure of the bootstrap carousel is this:

[click here](http://getbootstrap.com/javascript/#carousel)


so the equivalent structure in "structure mode" is:

`boostrap3 plugin "carousel"`

`boostrap3 plugin "carousel-slide"`


In order to achieve this you will need the aldryn bootstrap3 plugin


### Usage

1. In your project switch to structure mode and add the boostrap3 plugin "carousel"

2. you can choose the type of carousel (standard by default)

3. add a carousel-slide to your carousel plugin

> it should look like this [example](https://www.dropbox.com/s/ftsqfihc0ctckam/carousel-structure.png?dl=0) 

***


### Add a custom style

You can also add a custom style to yoiur carousel to your set. In order to do so, go to the control panel > manage addons > aldryn bootstrap3 addon > add a style name to the style field

This action will force you to deploy your project.

>[example](https://www.dropbox.com/s/lc2uxhaopwdm5ik/carousel-add-style-.png?dl=0)

To add additional styles within your settings.py just simply add::

    GALLERY_STYLES = 'feature'

### Add the custom style to the templates

To be able to use your own style carousel you need to copy the templates from the standard folder to your own.

E.g. if the new style we added is "text-carousel" just create a folder in with the same name in 
templates > aldryn_bootstrap3 > plugins > carousel > "text-carousel"

>[example](https://www.dropbox.com/s/qgyd8eg8r33k4qy/carousel-add-style.png?dl=0)

### Style your carousel

you can style your new style carousel by addig the class

`.carousel-style-"your-style-carousel"`

>E.g. if the own style carousel has the name "text-carousel"

>the class will be:

>`.carousel-style-text-carousel`