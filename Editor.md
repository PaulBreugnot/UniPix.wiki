# Editor

The *editor* is the place where you can edit your models, and more precisely the *color map* associated to your model.

This distinction is actually quite important conceptually, because in the future the same *profile* or *color map* could be associated to several sprites, in order to generate a consistent model collection from several sprites.

[[https://github.com/PaulBreugnot/UniPix/blob/master/docs/pictures/editor/editor.png|alt=Editor]]

You can open the editor for a given sprite from the [Edit Menu](Gallery#edit-menu) or with the *Edit Model* button.

[[https://github.com/PaulBreugnot/UniPix/blob/master/docs/pictures/editor/edit_model.png|alt=Edit Model]]

## Toolbar

[[https://github.com/PaulBreugnot/UniPix/blob/master/docs/pictures/editor/toolbar.png|alt=Toolbar]]

### Save

The save button will save to the database any changes you made, including : 
- Pixel Size
- Generation Max Height
- Individual Color Map Items

### Download STL

Build and download the .stl file corresponding to the model **currently saved** in the database.

### Re-build

Re-generate the color map associated to the model with the base algorithm, **overriding all the manual changes that you could have performed on this sprite.**

## Size Menu

[[https://github.com/PaulBreugnot/UniPix/blob/master/docs/pictures/editor/size_menu.png|alt=Size Menu]]

### Pixel Size

The *pixel size* parameter represents the width of the pixels, in mm. Any change will dynamically update the preview.

### Generation Max Height

The *generation max height* parameter represents the maximum pixel height that will be used when a *re-build* is triggered. This parameter is not directly linked to the actual maximum height of the model, and you are free to set pixels with a bigger height in the color map.

### Sizes

*Height*, *Width* and *Thickness* of the current model, in mm.

## Color Map

[[https://github.com/PaulBreugnot/UniPix/blob/master/docs/pictures/editor/colormap_menu.png|alt=Color Map]]

The *color map* is the most important feature of sprite edition. It allows you to customize each height that represents a given color in the model. As with other size fields, those heights are given in mm.

The preview is updated dynamically as you are editing the model. When a row is selected, the corresponding color is highlighted in blue in the preview window.

## Preview Window

[[https://github.com/PaulBreugnot/UniPix/blob/master/docs/pictures/editor/sprite_view.png|alt=Sprite View]]

The preview windows shows you the current state of the model, with the selected color highlighted in blue.