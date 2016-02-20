### Entry point

Kha's entry point is Main.hx. Setup Wyngine's update() and render() from there:

	package;

	import kha.Scheduler;
	import kha.System;
	import wyn.Wyngine;

	class Main
	{
		public static function main ()
		{
			System.init("Hurdles", 800, 600, onInit);
		}

		static function onInit ()
		{
			// Notes:
			// - Wyngine.FIT_XXX is only used in html5 target for now
			// - MyMenuScreen is an example of the first screen for your game

			var engine = new Wyngine(800, 600, Wyngine.FIT_HEIGHT);
			Wyngine.addScreen(new MyMenuScreen());

			System.notifyOnRender(engine.render);
			Scheduler.addTimeTask(engine.update, 0, 1/60);
		}
	}

### Template screen

Assuming your game begins from MyMenuScreen, here's an example template class:

        import kha.graphics2.Graphics;
	import kha.Assets;
	import wyn.WynScreen;

	class MyMenuScreen extends WynScreen
	{
		public function new ()
		{
                        super();
			Assets.loadEverything(onLoadEverything);
		}

		function onLoadEverything ()
		{
			// init your game variables here
		}

		override public function update ()
		{
			super.update();

			// game logic here
		}

		override public function render (g:Graphics)
		{
			super.render(g);

			// Wyngine handles the rendering of all objects via each
			// individual components (e.g. WynSprite, WynButton...),
			// so this function is actually optional.

			// If you don't want to use Wyngine components, or just
			// want to render raw image/shapes, you can override this
			// function and handle them yourself.
		}
	}

### Managers

Wyngine tries not to assume which input you will use, by lumping them all in one input class. So, you get to decide what managers to use, e.g.:

	// Usually do this during the initialising of your game
	Wyngine.addManager(new WynKeyboard()); // If your game is for mobile only, then you don't need this
	Wyngine.addManager(new WynAudio()); // If your game has no audio, then you don't need this
	Wyngine.addManager(new WynTouch()); // If your game is for desktop only, then you don't need this
	Wyngine.addManager(new WynMouse()); // If your game is for mobile only, then you don't need this
	Wyngine.addManager(new WynTween()); // if you don't use tweening, then you don't need this

### GameObjects and Component usage

If you are familiar with Unity's component-based objects, then Wyngine works similarly:

	// Create a gameObject at position (x,y)
	var go = new WynObject(0, 0);

	// ... Then add as many components as you like to it,
	// and offset it based on the gameObject's position.

	// example image
	var sprite = new WynSprite(imageWidth, imageHeight);
	sprite.setImage(Assets.images.mySprite, { x:0, y:0, w:sourceWidth, h:sourceHeight });
	sprite.setOffset(-imageWidth/2, -imageHeight/2); // center the image
	go.addComponent(sprite);

	// example text
	var text = new WynText("Hello World", Assets.fonts.MyFont, fontSize, {
		valign: wyn.component.VAlign.TOP,
		halign: wyn.component.HAlign.MIDDLE
	});
	text.setOffset(100, 50);
	go.addComponent(text);

	// Once you're done, don't forget to add the gameObject to your screen
	addToFront(go);
	
### Input checking

Keyboard inputs are checked via string, lower-cased:

	// Common keyboard keys are accepted
	if (WynKeyboard.isDown(" ")) { ... } // check for spacebar
	if (WynKeyboard.isDown("z")) { ... } // check for "z" key
	if (WynKeyboard.isDown("4")) { ... } // check for numeric "4" key

	// For more info on what special keys are accepted, check kha's Sources/kha/Key.hx class.
	if (WynKeyboard.isDown("enter")) { ... } // check for enter key
	if (WynKeyboard.isDown("left")) { ... } // check for left key

Touch inputs

	if (WynTouch.isDown(0)) { ... } // checks if 1st finger is pressed down
	if (WynTouch.isDown(4)) { ... } // checks if 5th finger is pressed down
	if (WynTouch.isHeld(0)) { ... } // checks if 1st finger is held
	if (WynTouch.isUp(0)) { ... } // checks if 1st finger is released
	if (WynTouch.isAnyDown()) { ... } // checks if any touch is pressed down
	if (WynTouch.isAny()) { ... } // checks if any touch is held

Mouse inputs

Similar to touch, except there's only 3 buttons (left, right, middle clicks)

	if (WynMouse.isDown(0)) { ... }
	if (WynMouse.isHeld(0)) { ... }
	if (WynMouse.isUp(0)) { ... }
	if (WynMouse.isAnyDown()) { ... }
	if (WynMouse.isAny()) { ... }

### Input listening

In case you want to listen for inputs, you can do it the Kha way, or let Wyngine handle it, e.g.:

	// Assuming you have a function for mousedown ...
	function onMouseDown (index:Int x:Int, y:Int) { ... }

	// ... you can notify and denotify the event, like this
	WynMouse.notifyStart(onMouseDown);
	WynMouse.removeStart(onMouseDown);

