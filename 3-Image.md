## Image

>Images in Bootstrap 3 can be made responsive-friendly via the addition of the .img-responsive class. This applies max-width: 100%;, height: auto; and display: block; to the image so that it scales nicely to the parent element.

###introduction

The basic dom structure of the bootstrap grid is this:

`<img src="..." class="img-responsive" alt="Responsive image">`


so the equivalent structure in "structure mode" is:

`boostrap3 plugin "image"`


In order to achieve this you will need the aldryn bootstrap3 plugin


###usage

1. In your project switch to structure mode and add the boostrap3 plugin "image"

2. You also can add it to the CKEditor

>it should look like this [example](https://www.dropbox.com/s/crts01c9hntlto9/link%3Abutton.png?dl=0) 

***


## img-responsive

By default the image plugin will add the class img-responsive.
In case you want to remove the class img-responsive e.g. (because on mobile the image will be too small):

Go to the bottom and click on the advanced field show and uncheck img-responsive.

>[example](https://www.dropbox.com/s/jmtzgle9v94vgy5/img-responsive.png?dl=0)

## Aspect ratio:

You can add an aspect ration to your image.
we provide:
1x1
4x3
16x9
21x9

1x1
3x4
9x16
10x16
9x21

