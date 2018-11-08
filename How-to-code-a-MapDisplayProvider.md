# MapDisplayProviders
![demo](https://i.imgur.com/RvvgeOW.png)
[MapDisplayProviders](https://bananapuncher714.github.io/RadioBoard/io/github/bananapuncher714/radioboard/api/MapDisplayProvider.html) are given a [MapDisplay](https://github.com/BananaPuncher714/RadioBoard/blob/master/io/github/bananapuncher714/radioboard/api/MapDisplay.java) and are responsible for providing [Frames](https://bananapuncher714.github.io/RadioBoard/io/github/bananapuncher714/radioboard/api/Frame.html) which detail where a Minecraft colored image should go. First we'll create a class that implements it. We will save the `MapDisplay` when the `provideFor()` method is called so we can use it in the future if we need. We'll also remove it when the `stopProviding()` method is called.
```Java
public class ExampleMapDisplayProvider implements MapDisplayProvider {
	private MapDisplay display;
	
	@Override
	public Frame getSource() {
		return null;
	}

	@Override
	public void interactAt( Entity entity, DisplayInteract action, int x, int y ) {

	}

	@Override
	public void provideFor( MapDisplay display ) {
		this.display = display;
	}

	@Override
	public void stopProviding() {
		display = null;
	}
}
```
Now, let's say we want our display to display a list of colors, and cycle through them anytime a player left clicks anywhere. We need to update the display when the `provideFor()` method is called, as well as when a left click is detected.
```Java
public class ExampleMapDisplayProvider implements MapDisplayProvider {
	private MapDisplay display;
	private Color[] colors;
	private int colorIndex = 0;
	
	public ExampleMapDisplayProvider( Color... colors ) {
		Validate.isTrue( colors.length > 0, "At least 1 color must be provided!" );
		this.colors = colors.clone();
	}
	
	@Override
	public Frame getSource() {
		if ( display != null ) {
			int width = display.getMapWidth() << 7;
			int height = display.getMapHeight() << 7;
			int[] colorArray = new int[ width * height ];
			Arrays.fill( colorArray, colors[ colorIndex ].getRGB() );
			
			byte[] minecraftColorArray = JetpImageUtil.dither( width, colorArray );
			Frame frame = new Frame( 0, 0, minecraftColorArray, width );
			
			return frame;
		}
		return null;
	}

	@Override
	public void interactAt( Entity entity, DisplayInteract action, int x, int y ) {
		if ( action == DisplayInteract.LEFT_CLICK ) {
			colorIndex = ( colorIndex + 1 ) % colors.length;
                        display.update();
		}
	}

	@Override
	public void provideFor( MapDisplay display ) {
		this.display = display;
		display.update();
	}

	@Override
	public void stopProviding() {
		display = null;
	}
}
```
We call the `MapDisplay#update()` method, which calls our `getSource()` method, which in turn gives a new [`Frame`](https://github.com/BananaPuncher714/RadioBoard/blob/master/io/github/bananapuncher714/radioboard/api/Frame.java) object. A `Frame` object contains an `x` and `y` offset from the top left corner of our display, and a `byte[]`, which we got by calling the `JetpImageUtil#dither()` to convert our `int[]` of color into a Minecraft color compatible format. That's all there is to making a MapDisplayProvider. Now all we have to do is construct a new [MapDisplay](https://bananapuncher714.github.io/RadioBoard/io/github/bananapuncher714/radioboard/api/MapDisplay.html), add our provider, and add observers!

We are going to make a new [`RBoard`](https://github.com/BananaPuncher714/RadioBoard/blob/master/io/github/bananapuncher714/radioboard/RBoard.java), which is the implementation for a MapDisplay. We can put this in our `onEnable` to create and display the board for all online players:
```Java
public class RadioBoardExample extends JavaPlugin {
	@Override
	public void onEnable() {
		MapDisplay display = new RBoard( "color_example", 0, 6, 6 );
		FrameManager.INSTANCE.registerDisplay( display );
		
		for ( Player player : Bukkit.getOnlinePlayers() ) {
			display.addObserver( new RadioObserver( player.getUniqueId() ) );
		}
		
		display.setSource( new ExampleMapDisplayProvider( Color.RED, Color.ORANGE, Color.YELLOW, Color.GREEN, Color.CYAN, Color.BLUE, Color.MAGENTA, Color.BLACK, Color.WHITE ) );
	}
}
```
If we want to add more people, calling the `MapDisplay#update( RadioObserver... )` is required to update the map for them. On server restart, all displays are removed, so there is no need to explicitly terminate the provider or display.

Once you set up a board and start your server, you should get a result that looks like this:
![image](https://i.imgur.com/jUbLbxO.gif)
Left clicking it should cause it to cycle its various colors.