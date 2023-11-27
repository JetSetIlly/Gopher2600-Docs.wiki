Gopher2600 provides three screenshot modes:

The `single` frame method. This is good choice for ROMs that do not have a flickering
screens. The downside is of this method is that it does not reproduce the CRT phosphor
effect, although other CRT effects are reproduced.

The `motion` method reproduces all CRT effects including the phosphor effect and as the
name suggests it is quite good at capturing motion. This mode also tries to smooth flickering
screens, which is good for those types of ROMS, but it also means that it is not always
a good choice for non-flickering displays with moving elements.

The image below is an example of an image captured with the `motion` method. The game is `Wabbit`
and in this case the `single` frame method would produce an adequate image. 

![](https://github.com/JetSetIlly/Gopher2600-Docs/blob/master/wiki_screenshots/crt_composite_Wabbit_20230529_213657.jpg)

The `composite` method captures motion in a different way and is good for both non-flickering
screens and screens with significant flicker. It is also excellent at capturing motion blur
of moving elements.

The image below is of Champ Games' Zookeeper. This game makes significant use of 30Hz flicker and
screenshot made with the `single` frame method would be woefully inadequate. The `composite` method
successfully creates the illusion of a single 60Hz frame.

![](https://github.com/JetSetIlly/Gopher2600-Docs/blob/master/wiki_screenshots/crt_motion_zookeeper_20200308_demo2_NTSC_20230529_214120.jpg) 

### Hotkeys ###

`F12` is used to save a `single` frame screenshot

`Shift-F12` will cause a `motion` screenshot to be saved

`Ctrl-F12` will create a `composite` screenshot

### Filenames ###

Screenshot filenames will include whether the CRT effects were enabled, the
name of the ROM file (without extension), the date/time (to make the filename
unique) and the screenshot method (along with frame exposure).

Some examples:

* pix_single_Pitfall_20230529_211501.jpg
* crt_motion_zookeeper_20200308_demo2_NTSC_20230529_211551.jpg
* crt_composite_Wabbit_20230529_211522.jpg

### Image Dimensions ###

Currently, the dimensions of the saved image will be the same as the displayed screen.


### Limitations ###

The Screenshot facility is currently only available when Gopher2600 is compiled with the OpenGL 3.2 renderer.