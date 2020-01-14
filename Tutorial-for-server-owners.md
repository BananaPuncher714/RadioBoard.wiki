# How to start with RadioBoard
## First steps
The first thing you'll want to do is create a **6x6** wall, all out of the **same material**:
![wall](https://i.imgur.com/QFSwUTQ.png)
Then, place an item frame on the **top left corner** of the wall.
![frame](https://i.imgur.com/FdI8nKG.png)
Afterwards, _while looking at the item frame_, run the command `/radioboard board create example 0`. This will create a BoardFrame, and should display a welcome screen that looks somewhat like this:
![welcome](https://i.imgur.com/e1s4W9f.png)
Congratulations! You have now created your first fully functioning board and display! Now, if you click on the words at the top, it will tell you messages, and the button at the bottom should give you sticks. This is just one example of how you can use these boards. **Note that no two boards should share the same ids if you want them to use different displays.** For example, if one display starts at 0, and is a 6 by 6 board, then the next display has to start at 36, since the first display takes up map slots 0-35.

Remember that **boards** are the wall of maps that you built in game, and **displays** are what shows on the maps. You can use the command `/radioboard list boards` to view all boards and `/radioboard list displays` to view all displays. Now, lets say that you want to _get rid_ of the board or the display. The command `/radioboard display remove example_display` will remove the display, and stop it from working. The command `/radioboard board remove example` will remove the board you just created.

So now you know how to make boards. It's as simple as using the `/radioboard board create <name> <map-id>` and the `/radioboards board remove <name>` commands. Note that when building a board, the wall on which you want the board to be should be the **same material**! Next, you'll learn how to make the actual stuff that gets shown, or the displays.
## Where do I go to make displays?
Inside the `/plugins/RadioBoard/` folder there should be 2 folders named `images/` and `providers/`. The `images/` folder is where RadioBoard checks when loading images. The `providers/` folder is where our display files are going to go. Currently there should be a file called `example-canvas.yml` inside the `/plugins/RadioBoard/providers/` folder. It should look like this:
```YAML
width: 768
height: 768
background-image: "example/nyan_cat_background.jpg"
elements:
  - type: "SWITCH"
    x: 50
    y: 120
    width: 400
    height: 100
    data:
      on-image: "example/logo.png"
      on-command:
      - "/tellraw %player_name% [\"\",{\"text\":\"Thanks for using \",\"color\":\"gold\"},{\"text\":\"RadioBoard\",\"color\":\"light_purple\"},{\"text\":\"!\",\"color\":\"gold\"}]"
      off-image: "example/logo.png"
      off-command:
      - "/tellraw %player_name% {\"text\":\"Be sure to check out the documentation!\",\"color\":\"gold\",\"clickEvent\":{\"action\":\"open_url\",\"value\":\"https://github.com/BananaPuncher714/RadioBoard/wiki\"}}"
  - type: "GIF"
    x: 480
    y: 80
    width: 250
    height: 188
    data:
      gif: "example/kurisu.gif"
  - type: "IMAGE"
    x: 360
    y: 470
    width: 320
    height: 260
    data:
      image: "example/shinoa-smirk.png"
  - type: "BUTTON"
    x: 150
    y: 550
    width: 160
    height: 80
    data:
      clicked-image: "example/on-switch.png"
      unclicked-image: "example/off-switch.png"
      command:
      - "give %player_name% stick"
      button-delay: 500
```
The first 2 things you'll see are the `width` and `height`. The width and the height should be in pixels, and be the same size as how large you want your board to be. For example, if your board is 6 by 6, and each map is 128 pixels wide and high, the width and height should be 6*128, or 768. The next is the `background-image`. This is optional, but will allow you to set an image for the back if you want. It will be auto resized to fit the board completely. The image should exist in the `/plugins/RadioBoard/images/` folder.

The next thing in the example is the `elements` section. This contains a list of elements that will go on your board. Let's start by making a simple board with an `IMAGE` element. Copy and paste the code below into a new file called `my-canvas.yml` and place it into the `/plugins/RadioBoard/providers/` folder.
```YAML
width: 768
height: 768
background-image: "example/nyan_cat_background.jpg"
elements:
  - type: "IMAGE"
    x: 0
    y: 0
    width: 640
    height: 520
    data:
      image: "example/shinoa-smirk.png"
```
Then, go in game and re-create the **6x6** board you made in the beginning of the tutorial, if it doesn't exist already. Once you do that, run the command `/radioboard display create my_canvas 0 my-canvas.yml 6 6`. It should show up on the board you made and look like this:
![my canvas](https://i.imgur.com/3C6vfo9.png)
The command follows the format `/radioboard display create <name> <map-id> <provider-file> <map width> <map height>`. If you type `/radioboard list displays` it should show your display:
![my display](https://i.imgur.com/V6wCmh2.png)
So now you know how to remove and create your own boards and basic displays. You can make _as many boards and displays_ as you want around your server for your players to see! Just remember that in order for a display to show on a board, **the `map-id` of both need to be the same**. To find out more about making your own provider files for displays, check out the [next section](https://github.com/BananaPuncher714/RadioBoard/wiki/How-to-configure-a-new-provider-YAML-file)!