Gopher2600 provides three screenshot modes. Each mode is best suited to a different type of display "kernel", although you can choose to use any mode with any type of ROM.

### Hotkeys

Screenshotting is available when in `play mode`. It is not available in `debugger` mode.

* `F12` is used to save a `single frame` screenshot

* `Shift-F12` will cause a `double frame` screenshot to be saved

* `Ctrl-F12` will create a `triple frame` screenshot

### Methods

_To view the following example images at a larger size, right-click on the image and select "Open In New Tab"_

**Single Frame**

The first of the three modes is the `single frame` screenshot. As the name suggests, this is an image created from a single frame of emulation. The two examples below are all of the game `Pitfall`. The first without CRT effects enabled and the second with effects enabled

<table align="center">
	<tr>
		<td align="center">
                    <img src="https://github.com/user-attachments/assets/504e1e36-4433-44ec-af8a-c99ca384eb5a" height=25% width=auto>
                </td>
		<td align="center">
                    <img src="https://github.com/user-attachments/assets/28c564e8-1e56-4200-a300-128a605b201e" height=25% width=auto>
                </td>
	</tr>
</table>

This third image is with effects enabled and with the TV bevel enabled.

<table align="center">
	<tr>
		<td align="center">
                    <img src="https://github.com/user-attachments/assets/59a43085-6aa1-4d8b-a8f1-42986fdff594" height=25% width=auto>
                </td>
        </tr>
</table>

**Double Frame**

The `double frame` screenshot method is good for ROMs that use a `flicker` kernel. In a flicker kernel, the TV image quickly alternates between two images  to create the impression of a single image. This can create an effective game display but it also means that special care is required when taking screenshots.

The images below are from the game `Zookeeper` by `Champ Games`. This game relies almost exclusively on a flicker kernel and so use of the `double frame` method is essential to get good results. A screenshot created with the `single frame` method would produce relatively poor results for this game.

<table align="center">
	<tr>
		<td align="center">
                    <img src="https://github.com/user-attachments/assets/5f37127e-400b-4eae-ba6d-2730db91935e" height=25% width=auto>
                </td>
		<td align="center">
                    <img src="https://github.com/user-attachments/assets/b9190b5f-b373-4969-9a53-6b088da8d52a" height=25% width=auto>
                </td>
	</tr>
</table>

**Triple Frame**

The `triple frame` method is useful for the very few games that use a three-frame flicker kernel. For example, the `ChronoColour` display method invented by Andrew Davie, can be captured effectively by the `triple frame` method.

The images below are from CDFJ version of Boulderdash, created by Davie.

<table align="center">
	<tr>
		<td align="center">
                    <img src="https://github.com/user-attachments/assets/062500d5-4b2d-447b-9381-dc0ac4222ca8" height=25% width=auto>
                </td>
		<td align="center">
                    <img src="https://github.com/user-attachments/assets/c6d613b1-fd52-4ddb-9014-8da254634073" height=25% width=auto>
                </td>
	</tr>
</table>

### Using the Wrong Method

Using the `single frame` method on a flicker kernel can produce disappointing results. To illustrate the importance of using the "correct" method, the two images below are of `Zookeeper` and `Boulderdash` created with the `single frame` method. 

<table align="center">
	<tr>
		<td align="center">
                    <img src="https://github.com/user-attachments/assets/948e133a-6f70-4006-9221-722ee4247eb9" height=25% width=auto>
                </td>
		<td align="center">
                    <img src="https://github.com/user-attachments/assets/da743182-e863-489f-85a5-9c9fa3993b27" height=25% width=auto>
                </td>
	</tr>
</table>

You can also mistakenly create a double or triple frame screenshot for a game that does not use flicker kernel. This isn't always a bad thing however. Indeed, in many instances you probably won't notice any difference. But for games with a lot of movement a triple frame capture can produce noticeable differences.

The two images below demonstrate the difference in the case of the game `Wabbit`. The first image was created with the `single frame` method and the  second image was created by the `triple frame` method.

<table align="center">
	<tr>
		<td align="center">
                    <img src="https://github.com/user-attachments/assets/6dc6d93f-5722-4f1e-ae8e-b2d11e57b090" height=25% width=auto>
                </td>
		<td align="center">
                    <img src="https://github.com/user-attachments/assets/f24a5fb5-54e9-4e67-ba96-6ddcce755998" height=25% width=auto>
                </td>
	</tr>
</table>


### Files

#### Filenames

Screenshot filenames will include whether the name of the ROM file (without extension), the date/time (to make the filename unique) and the screenshot method.

Some examples:

* scrshot_Pitfall_20250604_142634_single.jpg
* scrshot_zookeeper_20200308_demo2_NTSC_20250604_143331_double.jpg
* scrshot_Wabbit_20250604_143419_triple.jpg

#### Location

The screenshot files will be saved in the current working directory. This will be different depending on how you launch the emulator but for example, launching from a desktop icon will mean the screenshots will appear on your desktop. 

#### Image Dimensions

The dimensions of the saved image will be the same as the emulator window.


### Limitations

The Screenshot facility is currently only available when Gopher2600 is compiled with the OpenGL 3.2 renderer.

To help make sure the quality of the screenshot is good, the amount of RF Noise is reduced to zero for the duration of the screenshotting process. You may therefore see the TV image change slightly during that brief period. Similarly, the play screen overlay is omitted from screenshots and may flicker slightly.
