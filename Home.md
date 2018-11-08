# Welcome to the RadioBoard wiki!
![kurisu gif](https://i.imgur.com/sDYRBcj.gif)

Here you can find all sorts of useful information on how to configure and set up RadioBoard from scratch! There will also be a tutorial on how to use the API, for developers.
## Download:
Get it [here](https://www.spigotmc.org/resources/radioboard.62210/)
## Links for server owners:
- [Tutorial start](https://github.com/BananaPuncher714/RadioBoard/wiki/Tutorial-for-server-owners)
## Links for developers:
- [Tutorial start](https://github.com/BananaPuncher714/RadioBoard/wiki/Tutorial-for-developers)
- [Javadocs](https://bananapuncher714.github.io/RadioBoard/)
## An explanation on how RadioBoard works:
RadioBoard is split into two components, the Minecraft in-game boards and the virtual map displays. The boards are made immune to all damage(except the kill command) and contain maps with an incrementing data value from the top left item frame to the bottom right item frame. When a player clicks or interacts somehow, vector math is used to calculate the exact location on the map where a player is looking. From that location, the exact coordinates where a player clicked are determined.

The virtual map displays have providers that give frames, which are images with an X and Y offset to display on the boards. Using floyd-steinberg dithering and fast color matching, the images are converted to use Minecraft color and divided off into the minimal amount of map packets and then sent to all viewers.