# Making your own providers for displays
In the [previous section](https://github.com/BananaPuncher714/RadioBoard/wiki/Tutorial-for-server-owners), we covered how to make basic displays and boards. Here, you'll learn how to make custom displays to display whatever stuff you want. RadioBoard supports gifs, images, buttons, switches, and a cloud effect by default.

## A basic display file
A basic display file is located under `/plugins/RadioBoard/providers/` and looks like this:
```YAML
width: 768
height: 768
background-image: "example/nyan_cat_background.jpg"
elements:
  - [...]
  - [...]
  - [...]
```
It contains a `width`, `height`, an optional `background`, and a list of `elements`. There are currently 5 different elements, and should be enough for most applications you might need. Each element contains basic components:
```YAML
element:
  - type: "<TYPE>"
    x: <x offset>
    y: <y offset>
    width: <width>
    height: <height>
    data:
      [...]
      [...]
  - type: "<TYPE>"
    x: <x offset>
    y: <y offset>
    width: <width>
    height: <height>
    data:
      [...]
      [...]
  - type: "<TYPE>"
    x: <x offset>
    y: <y offset>
    width: <width>
    height: <height>
    data:
      [...]
      [...]
```
The `type` can be `IMAGE`, `GIF`, `BUTTON`, `SWITCH`, or `CLOUD`. The `x` and `y` represent the amount of pixels that images are offset, from the top left corner. The `width` and the `height` represent the total height and width of the element.

The `data` is specific per `type` of element:
### IMAGE
The image must be located relative to `/plugins/RadioBoard/images/`
```YAML
    data:
      image: "<image file>"
```
### GIF
The gif must be located relative to `/plugins/RadioBoard/images/`
```YAML
    data:
      gif: "<gif file>"
```
### BUTTON
The button requires more than image files. It needs a `clicked-image` and an `unclicked-image` file which are shown whenever a button is pressed/unpressed. The `command` is what gets ran by either the player or the server whenever the button is pressed. It must be a list of commands. When ran, if the command starts with a `/`, then it will be run by the player. It also automatically translates `%player_name%` to the name of the player when ran. The `button-delay` is how long the button will stay pressed. When pressed, players cannot press the button until it un-presses.
```YAML
    data:
      clicked-image: "<image file>"
      unclicked-image: "<image file>"
      command:
      - "<command>"
      - "<command>"
      button-delay: <delay in milliseconds>
```
### SWITCH
This is straightforward and similar to the button. Switches have 2 states, and run commands whenever changing their state. They also have 2 images, for the off and on state. The commands act the same as the commands for the buttons.
```YAML
    data:
      on-image: "<image file>"
      on-command:
      - "<command>"
      - "<command>"
      off-image: "<image file>"
      off-command:
      - "<command>"
```
### CLOUD
The `CLOUD` type is slightly different. Rather than being a main image, it acts as an overlay, so it can give a rectangular region a *cloudy* effect. The `transparency` is how transparent the cloud will be. A value of `0` means it is fully transparent, and a value of `255` means its fully opaque. The `delay` is how often the cloud updates in milliseconds. Do not set this too low, particularly if the cloud covers a large area, like 9 item frames, or else it may cause the client issues.
```YAML
    data:
      transparency: <number from 0-255>
      delay: <delay in milliseconds>
```
![shinoa cloudy](https://i.imgur.com/oxy8i6w.png)
## How to load and test your display
To test, first make sure you have a board constructed in-game and a provider file saved in `/plugins/RadioBoard/providers/`. Run the command `/radioboard display create <name> <map-id> <display-file> <width> <height>`, where the `name` of your display can be anything you want. The `map-id`, `width` and `height` should be the same as your board. The `display-file` should be the name of the display file you saved under `/plugins/RadioBoard/providers/`. You can use the same `name` if you already made one before since it will overwrite the old one.