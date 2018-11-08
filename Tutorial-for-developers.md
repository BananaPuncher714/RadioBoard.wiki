# How to get started with the RadioBoard API
Javadocs can be found [here](https://bananapuncher714.github.io/RadioBoard/)
## Basics first
Before you start adding in classes, don't forget to add `RadioBoard` as a dependency/soft-dependency to your `plugin.yml`!!!

## Where to start
Depending on what you want to do, there are 2 places you can start. The first is with the [MapDisplayProvider](https://bananapuncher714.github.io/RadioBoard/io/github/bananapuncher714/radioboard/api/MapDisplayProvider.html), which provides frames directly to the [MapDisplay](https://github.com/BananaPuncher714/RadioBoard/blob/master/io/github/bananapuncher714/radioboard/api/MapDisplay.java), or you can start with the [RadioIcons](https://bananapuncher714.github.io/RadioBoard/io/github/bananapuncher714/radioboard/providers/canvas/RadioIcon.html) which offers less direct but more modular customization.

### MapDisplayProvider
The [MapDisplayProvider](https://bananapuncher714.github.io/RadioBoard/io/github/bananapuncher714/radioboard/api/MapDisplayProvider.html) interface lets you directly draw frames to the MapDisplay, which is the highest level display object. A MapDisplayProvider is responsible for giving frames and handling click/projectile events and can be very simple. The [GifPlayer](https://github.com/BananaPuncher714/RadioBoard/blob/master/io/github/bananapuncher714/radioboard/providers/GifPlayer.java) and [ImageProvider](https://github.com/BananaPuncher714/RadioBoard/blob/master/io/github/bananapuncher714/radioboard/providers/ImageProvider.java) are implementations and can serve as examples for how they are used.

Find out more [here](https://github.com/BananaPuncher714/RadioBoard/wiki/How-to-code-a-MapDisplayProvider).

### RadioIcons
[RadioIcons](https://bananapuncher714.github.io/RadioBoard/io/github/bananapuncher714/radioboard/providers/canvas/RadioIcon.html) are lower level display elements for the [RadioCanvas](https://github.com/BananaPuncher714/RadioBoard/blob/master/io/github/bananapuncher714/radioboard/providers/canvas/RadioCanvas.java), but are very effective and multiple can be used per canvas. The only thing a RadioIcon is responsible for is giving an RGB int array and receiving click/projectile events. Examples are the [RadioIconButton](https://github.com/BananaPuncher714/RadioBoard/blob/master/io/github/bananapuncher714/radioboard/providers/canvas/RadioIconButton.java), [RadioIconSwitch](https://github.com/BananaPuncher714/RadioBoard/blob/master/io/github/bananapuncher714/radioboard/providers/canvas/RadioIconSwitch.java), [RadioIconImage](https://github.com/BananaPuncher714/RadioBoard/blob/master/io/github/bananapuncher714/radioboard/providers/canvas/RadioIconImage.java), [RadioIconGif](https://github.com/BananaPuncher714/RadioBoard/blob/master/io/github/bananapuncher714/radioboard/providers/canvas/RadioIconGif.java), and the [RadioIconCloud](https://github.com/BananaPuncher714/RadioBoard/blob/master/io/github/bananapuncher714/radioboard/providers/canvas/RadioIconCloud.java).

Find out more [here](https://github.com/BananaPuncher714/RadioBoard/wiki/How-to-code-a-RadioIcon).

## After the basics
Note that RadioBoard does **not** _add_ or _remove_ observers to any displays that you make, so it is up to you to keep track and manage who is observing your displays. You do not have to remove the display since all displays get removed at server restart. If you would like to remove a display completely before server stop, you can get the [`FrameManager`](https://github.com/BananaPuncher714/RadioBoard/blob/master/io/github/bananapuncher714/radioboard/FrameManager.java), and with that you can fetch all the displays.
```Java
String displayId;
MapDisplay display = FrameManager.INSTANCE.removeDisplay( displayId );
display.terminate();
```

[`JetpImageUtil`](https://github.com/BananaPuncher714/RadioBoard/blob/master/io/github/bananapuncher714/radioboard/util/JetpImageUtil.java)([javadocs](https://bananapuncher714.github.io/RadioBoard/io/github/bananapuncher714/radioboard/util/JetpImageUtil.html)) is also a highly useful class that performs incredibly fast dithering and other assorted low level functions. Credits to `Jetp250`