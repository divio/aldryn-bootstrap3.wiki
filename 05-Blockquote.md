## Blockquote

> For quoting blocks of content from another source within your document.

###introduction

The basic dom structure of the bootstrap blockquote is this:

`<blockquote>
  <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Integer posuere erat a ante.</p>
</blockquote>`


so the equivalent structure in "structure mode" is:

`boostrap3 plugin "blockquote"`

`boostrap3 plugin "text"`


In order to achieve this you will need the aldryn bootstrap3 plugin and the text-plugin


### Usage

1. In your project switch to structure mode and add the boostrap3 plugin "blockquote"

2. Add a text plugin inside the blockquote plugin

3. add a text

>it should look like this [example](https://www.dropbox.com/s/smp3z4kn44cxy5l/blockquote.png?dl=0) 

***


### Cite tag

If you wish to add the cite tag 

you will need to change to source in the CKeditor and add this line

`<footer>Someone famous in <cite title="Source Title">Source Title</cite></footer>`

>[example](https://www.dropbox.com/s/drigztf5vb9imd1/blockquote-cite.png?dl=0)
