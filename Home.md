# UniPix Manual

**UniPix** is an OpenSource Web Application, powered by [Django](https://www.djangoproject.com/), [Vue.js](https://vuejs.org/) and [Babylon.js](https://www.babylonjs.com/), that allows you to convert 2D sprites and pixel arts into printable 3D models.

No modeling skill is required to build your unique model : you just need to set up pixel heights by color directly in the editor, to finally export .stl file that you can import in your favourite 3D slicer.

# Table of contents
1. [Gallery](#gallery)
   1. [Import sprites](#import-sprites)
   2. [Preview](#preview)
   3. [Edit Menu](#edit-menu)

2. Editor
   1. Toolbar
   2. Global parameters
   3. Color Map
   4. Export to .stl

# Gallery
The *Gallery* is the place where you can preview all your saved sprites.

[[https://github.com/PaulBreugnot/UniPix/blob/master/docs/pictures/gallery/gallery.png|alt=Gallery]]

## Import sprites

[[https://github.com/PaulBreugnot/UniPix/blob/master/docs/pictures/gallery/upload_button.png|alt=Upload Button]]

The *Upload New Sprite* button allows you to import a new sprite.

[[https://github.com/PaulBreugnot/UniPix/blob/master/docs/pictures/gallery/upload.png|alt=Upload]]

### Input File

For now, only the **.png** input format is supported.

Important notes about the input file :
- It should represents the sprite in its **original resolution**.
  Meaning that **one pixel visually represented** must be represented as **one pixel in the file**.
  If the sprite look like 16x16, the file must be 16x16 (or similar), but a screenshot from Twitter won't work.

- Pixels that you don't want to be modelled (such as the background) must be *transparent pixels*, with a null 
  alpha value. Tools such as [Gimp](https://www.gimp.org/) and many other image edition softwares can help you to prepare your sprites.

- Notice that **UniPix** is still in development, and the application is literally running in *development* mode, with an [sqlite](https://sqlite.org/index.html) database not made for production but prototyping. In consequence, the maximum sprite size can be limited, depending on your configuration.

Here are some examples of valid sprites : 
[[https://github.com/PaulBreugnot/UniPix/blob/master/examples/kirby_jumping.png|alt=kirby]]
[[https://github.com/PaulBreugnot/UniPix/blob/master/examples/link_awakening.png|alt=link]]
[[https://github.com/PaulBreugnot/UniPix/blob/master/examples/megamanX_shooting_fullarmor.png|alt=mega man x]]

Others can be found in the [example directory](https://github.com/PaulBreugnot/UniPix/tree/master/examples), also available on your local machine once you have installed **UniPix**. Do not hesitate to use them for experiments!

[The Spriters Resource](https://www.spriters-resource.com/) is an excellent web site that can provide you many spritesheets for all you favourite retro games :wink:

### Upload file

When you click on *upload*, the following operations occur :
- the image file is sent to the server
- it is then parsed to be represented as a "pixel map", and saved to the database
- a basic "color map" is generated, that you can then modify and that is used to
  preview your model in the application or to build .stl files.

## Preview

Once uploaded, you can preview your sprite in two modes.

### 2D Preview

SVG representation of the sprite, so that it always looks cool. :stuck_out_tongue: 

[[https://github.com/PaulBreugnot/UniPix/blob/master/docs/pictures/gallery/vile_2d.png|alt=Vile 2D]]

### 3D Preview

An animated [Babylon.js](https://www.babylonjs.com/) preview of the model.

[[https://github.com/PaulBreugnot/UniPix/blob/master/docs/pictures/gallery/vile_3d.png|alt=Vile 3D]]

Notice that displaying multiple 3D sprites at the same time can quickly become **VERY** resource consuming for your browser, so use it with caution... :grin: 

## Edit Menu

The menu at the top hand corner of each sprite allows you to perform various operations.

[[https://github.com/PaulBreugnot/UniPix/blob/master/docs/pictures/gallery/edit_menu.png|alt=Edit Menu]]

### Rename 

Allows you to rename the sprite.

[[https://github.com/PaulBreugnot/UniPix/blob/master/docs/pictures/gallery/rename.png|alt=Rename]]

### Delete

Pop up a confirm delete window.

[[https://github.com/PaulBreugnot/UniPix/blob/master/docs/pictures/gallery/delete.png|alt=Delete]]

### Edit Model

Open the editor with the sprite. Same as the *Edit model* button.
