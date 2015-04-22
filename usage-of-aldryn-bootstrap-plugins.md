# Have a look on how you can install these boostrap3 plugins

## Grid



>Bootstrap includes a responsive, mobile-first fluid grid system that appropriately scales up to 24 columns as the device or viewport size increases. It includes predefined classes for easy layout options, as well as powerful mixins for generating more semantic layouts.

###introduction

The basic dom structure of the bootstrap grid is this:

`<div class="container">`

     <div class="row">

          <div class="col-md-24">


so the equivalent structure in "structure mode" is:

`style plugin "container"`

     boostrap plugin "row"

          boostrap plugin "column"


In order to achieve this we will need the [style plugin](https://github.com/aldryn/aldryn-style)
and aldryn bootstrap3 plugin

so please check on manage addons [if the style plugin has the class "container"](https://www.dropbox.com/s/abflxhbr0n56cz9/style-plugin.png?dl=0)

###usage

1. In your project switch to structure mode and add the style plugin with the class "container"

2. Add the row plugin 

3. Add the column plugin

>it should look like this [example](https://www.dropbox.com/s/rkp6yza7ros4zdd/grid.png?dl=0) 

***


##Row

The row holds the columns together

When you create a row, you can automatically create the columns inside this row for faster development.

[example](https://www.dropbox.com/s/wqsnhsjugf4hfia/row.png?dl=0)

##Column

In the **advanced section** you can add classes to this column

[example](https://www.dropbox.com/s/eh7xc1yiayzzzus/column.png?dl=0)

you also can change the tag.