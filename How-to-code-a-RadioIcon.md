# RadioIcons
![demo](https://i.imgur.com/RvvgeOW.png)
[RadioIcons](https://bananapuncher714.github.io/RadioBoard/io/github/bananapuncher714/radioboard/providers/canvas/RadioIcon.html) are elements that fit into a [RadioCanvas](https://bananapuncher714.github.io/RadioBoard/io/github/bananapuncher714/radioboard/providers/canvas/RadioCanvas.html), which is a [MapDisplayProvider](https://bananapuncher714.github.io/RadioBoard/io/github/bananapuncher714/radioboard/api/MapDisplayProvider.html). Radio icons are easier to use since they can be re-used multiple times and with other RadioIcons. First, we will create a class that implements RadioIcon. We save the `RadioCanvas` object when our icon is initialized and dispose of it when it is terminated.
```Java
public class ExampleRadioIcon implements RadioIcon {
	private RadioCanvas canvas;
	private int width;
	private int height;
	
	@Override
	public int[] getDisplay() {
		return null;
	}

	@Override
	public int getHeight() {
		return width;
	}

	@Override
	public int getWidth() {
		return height;
	}

	@Override
	public void init( RadioCanvas canvas ) {
		this.canvas = canvas;
	}

	@Override
	public void onClick( Entity entity, DisplayInteract action, int x, int y ) {
	}

	@Override
	public void terminate() {
		canvas = null;
	}
}
```
Next, we will make it cycle through a given list of colors on left click. Our `display()` method should return an `int[]` of RGBA colors. We will also need to update our display when our rectangle is left clicked.
```Java
public class ExampleRadioIcon implements RadioIcon {
	private RadioCanvas canvas;
	private Color[] colors;
	private int width;
	private int height;
	private int colorIndex = 0;
	
	public ExampleRadioIcon( int width, int height, Color... colors ) {
		Validate.isTrue( colors.length > 0, "At least 1 color must be provided!" );
		this.colors = colors.clone();
		this.width = width;
		this.height = height;
	}
	
	@Override
	public int[] getDisplay() {
		int[] colorArray = new int[ width * height ];
		Arrays.fill( colorArray, colors[ colorIndex ].getRGB() );
		return colorArray;
	}

	@Override
	public int getHeight() {
		return width;
	}

	@Override
	public int getWidth() {
		return height;
	}

	@Override
	public void init( RadioCanvas canvas ) {
		this.canvas = canvas;
	}

	@Override
	public void onClick( Entity entity, DisplayInteract action, int x, int y ) {
		if ( action == DisplayInteract.LEFT_CLICK ) {
			colorIndex = ( colorIndex + 1 ) % colors.length;
			canvas.update( this );
		}
	}

	@Override
	public void terminate() {
		canvas = null;
	}
}
```
The `RadioCanvas#update( RadioIcon )` method will call the `getDisplay()` method and update for all players viewing. This is much simpler than a [MapDisplayProvider](https://bananapuncher714.github.io/RadioBoard/io/github/bananapuncher714/radioboard/api/MapDisplayProvider.html) and can be used multiple times, on the same [`RadioCanvas`](https://github.com/BananaPuncher714/RadioBoard/blob/master/io/github/bananapuncher714/radioboard/providers/canvas/RadioCanvas.java). Now, to use it, we will create a new `RadioCanvas` and add 2 of our example RadioIcons to it. We assign arbitrary coordinates and different dimensions to both of our RadioIcons.
```Java
public class RadioBoardExample extends JavaPlugin {
	@Override
	public void onEnable() {
		MapDisplay display = new RBoard( "color_example", 0, 6, 6 );
		FrameManager.INSTANCE.registerDisplay( display );
		
		for ( Player player : Bukkit.getOnlinePlayers() ) {
			display.addObserver( new RadioObserver( player.getUniqueId() ) );
		}
		
		RadioCanvas canvas = new RadioCanvas( 768, 768 );
		ExampleRadioIcon icon1 = new ExampleRadioIcon( 200, 500, Color.RED, Color.ORANGE, Color.YELLOW, Color.GREEN, Color.CYAN, Color.BLUE, Color.MAGENTA, Color.BLACK, Color.WHITE );
		ExampleRadioIcon icon2 = new ExampleRadioIcon( 500, 200, new Color( 255, 255, 255, 255 ), new Color( 255, 255, 255, 200 ), new Color( 255, 255, 255, 150 ), new Color( 255, 255, 255, 100 ), new Color( 255, 255, 255, 50 ), new Color( 255, 255, 255, 0 ) );
		
		canvas.loadIcon( icon1, 200, 100 );
		canvas.loadIcon( icon2, 100, 200 );
		
		display.setSource( canvas );
	}
}
```
If we want to add more people, calling the MapDisplay#update( RadioObserver... ) is required to update the map for them. On server restart, all displays are removed, so there is no need to explicitly terminate the provider or display.

Once you set up a board and load it onto the server, it should look like this:
![multiple images](https://i.imgur.com/eZjYH2Q.gif)

Note that another feature of the RadioCanvas is the ability to combine semi-transparent RadioIcons on top of one another, so there is no need to worry about improper overlapping or anything like that.