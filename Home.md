# UniPix Manual

**UniPix** is an OpenSource Web Application, powered by [Django](https://www.djangoproject.com/), [Vue.js](https://vuejs.org/) and [Babylon.js](https://www.babylonjs.com/), that allows you to convert 2D sprites and pixel arts into printable 3D models.

No modeling skill is required to build your unique model : you just need to set up pixel heights by color directly in the editor, to finally export .stl file that you can import in your favourite 3D slicer.

# Table of contents
1. [Gallery](#gallery)
   1. [Import sprites](#import-sprites)
   2. Preview
   3. Rename and delete

2. Editor
   1. Toolbar
   2. Global parameters
   3. Color Map
   4. Export to .stl

# Gallery
The *Gallery* is that place where you can preview all your saved sprites.

![Gallery]("https://github.com/PaulBreugnot/UniPix/blob/master/docs/pictures/gallery/gallery.png")

## Import sprites

![Upload Button]("pictures/gallery/upload_button.png")

The *Upload New Sprite* button allows you to import a new sprite.

![Upload]("pictures/gallery/upload.png")

### Input File

For now, only the **.png** input format is supported.

Important notes about the input file :
- It should represents the sprite in its **original resolution**.
  Meaning that **one pixel visually represented** must be represented as **one pixel in the file**.
  If the sprite look like 16x16, the file must be 16x16 (or similar), but a screenshot from Twitter won't work.

- Pixels that you don't want to be modelled (such as the background) must be *transparent pixels*, with a null 
  alpha value.


### Upload file

When you click on *upload*, the following operations occur :
- the image file is sent to the server
- it is then parsed to be represented as a "pixel map", and saved to the database
- a basic "color map" is generated, that you can then modify and that is used to
  preview your model in the application or to build .stl files.


