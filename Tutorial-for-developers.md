# How to get started with the RadioBoard API
Javadocs can be found [here](## Tutorials: For more, check out the [Github wiki](https://github.com/BananaPuncher714/RadioBoard/wiki) and [repo](https://github.com/BananaPuncher714/RadioBoard)! You can find the javadocs [here](https://bananapuncher714.github.io/RadioBoard/))
## Basics first
Before you start adding in classes, don't forget to add `RadioBoard` as a dependency/soft-dependency to your `plugin.yml`!!!

## Where to start
Depending on what you want to do, there are 2 places you can start. The first is with the [MapDisplayProvider](https://bananapuncher714.github.io/RadioBoard/io/github/bananapuncher714/radioboard/api/MapDisplayProvider.html), which provides frames directly to the [MapDisplay](https://github.com/BananaPuncher714/RadioBoard/blob/master/io/github/bananapuncher714/radioboard/api/MapDisplay.java), or you can start with the [RadioIcons](https://bananapuncher714.github.io/RadioBoard/io/github/bananapuncher714/radioboard/providers/canvas/RadioIcon.html) which offers less direct but more modular customization.

### MapDisplayProvider
The [MapDisplayProvider](https://bananapuncher714.github.io/RadioBoard/io/github/bananapuncher714/radioboard/api/MapDisplayProvider.html) interface lets you directly draw frames to the MapDisplay, which is the highest level display object. A MapDisplayProvider is responsible for giving frames and handling click/projectile events and can be very simple. The [GifPlayer](https://github.com/BananaPuncher714/RadioBoard/blob/master/io/github/bananapuncher714/radioboard/providers/GifPlayer.java) and [ImageProvider](https://github.com/BananaPuncher714/RadioBoard/blob/master/io/github/bananapuncher714/radioboard/providers/ImageProvider.java) are implementations and can serve as examples for how they are used.

Find out more here.

### RadioIcons
[RadioIcons](https://bananapuncher714.github.io/RadioBoard/io/github/bananapuncher714/radioboard/providers/canvas/RadioIcon.html) are lower level display elements for the [RadioCanvas](https://github.com/BananaPuncher714/RadioBoard/blob/master/io/github/bananapuncher714/radioboard/providers/canvas/RadioCanvas.java), but are very effective and multiple can be used per canvas. The only thing a RadioIcon is responsible for is giving an RGB int array and receiving click/projectile events. Examples are the [RadioIconButton](https://github.com/BananaPuncher714/RadioBoard/blob/master/io/github/bananapuncher714/radioboard/providers/canvas/RadioIconButton.java), [RadioIconSwitch](https://github.com/BananaPuncher714/RadioBoard/blob/master/io/github/bananapuncher714/radioboard/providers/canvas/RadioIconSwitch.java), [RadioIconImage](https://github.com/BananaPuncher714/RadioBoard/blob/master/io/github/bananapuncher714/radioboard/providers/canvas/RadioIconImage.java), [RadioIconGif](https://github.com/BananaPuncher714/RadioBoard/blob/master/io/github/bananapuncher714/radioboard/providers/canvas/RadioIconGif.java), and the [RadioIconCloud](https://github.com/BananaPuncher714/RadioBoard/blob/master/io/github/bananapuncher714/radioboard/providers/canvas/RadioIconCloud.java).

Find out more here.