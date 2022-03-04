<h1>Learning the Basics</h1>
I know this looks really long, but don't be overwhelmed! I've tried to split all the different topics into bite-sized sections.<br>
You've got this! :smile:

<h2>Installation</h2>
If you haven't installed JSCII already, follow the instructions <a href="https://github.com/eboatwright/JSCII/wiki/Getting-Started">here</a>.

<h2>Basic Game Loop</h2>
In your game's JavaScript file, override the init(), update(), and render() functions.<br>
Note that init() has to return true at the end.<br><br>

```
init = function() {
    return true;
}

update = function() {
}

render = function() {
}
```

These functions will *automatically* be called in the right order.

<h2>Basic Rendering</h2>
In your render() function put this code for rendering a char to the screen.<br><br>

```
render = function() {
    FONT.renderChar(AT, 5, 5, WHITE, BLACK);
}
```

This will render an @ at the tile coordinates 5, 5 with a white color, on a black background.<br>
(Check the constants.js file / section for all the characters)

<h2>Player Movement and Input</h2>
For player movement, we'll make a variable called playerPosition at the top of our script.<br><br>

```
var playerPosition = vector2(5, 5);
```

We'll then, check for keyboard input in update()<br><br>

```
update = function() {
    if(keyDown("ArrowUp"))
        playerPosition.y -= 1;
    if(keyDown("ArrowDown"))
        playerPosition.y += 1;
    if(keyDown("ArrowLeft"))
        playerPosition.x -= 1;
    if(keyDown("ArrowRight"))
        playerPosition.x += 1;
}
```

Then, in render() we'll change the render position to playerPosition.<br><br>

```
render = function() {
    FONT.renderChar(AT, playerPosition.x, playerPosition.y, WHITE, BLACK);
}
```

<h2>Entities</h2>
So. Let's refactor our script to use JSCII's Entities and Components.<br><br>

First, let's make an Entity for the player.<br><br>

```
class Player extends Entity {
    constructor(position = vZero()) {
        super("player", position, ["player"]);
    }

    init() {
    }

    update() {
    }

    render() {
    }
}
```

You'll notice, that this isn't a *typical* Entity system. That's the idea. JSCII uses what I like to call a *Pseudo*-ECS.<br>
You'll also notice, the little `vZero()` That's shorthand for vector2(0, 0).
The super() call, has 3 parameters. ID, Position, and Tags. It's always a good idea, (and required with some "engine" features of JSCII) that the player has a "player" tag. Let's continue with the update() and render() functions.<br><br>

```
update() {
    if(keyDown("ArrowUp"))
        this.position.y -= 1;
    if(keyDown("ArrowDown"))
	this.position.y += 1;
    if(keyDown("ArrowLeft"))
	this.position.x -= 1;
    if(keyDown("ArrowRight"))
	this.position.x += 1;
}
```

This checks for the up, down, left and right cursor / arrow keys, and move's the entity accordingly.<br>
Now for rendering.<br><br>

```
render(level) {
    FONT.renderChar(AT, this.position.x, this.position.y, WHITE, BLACK);
}
```

Now let's refactor the rest of the code! Here's the finished code so far.<br><br>

```
class Player extends Entity {
    constructor(position = vZero()) {
        super("player", position, ["player"]);
    }

    init() {
    }

    update() {
        if(keyDown("ArrowUp"))
            this.position.y -= 1;
        if(keyDown("ArrowDown"))
    	    this.position.y += 1;
        if(keyDown("ArrowLeft"))
	    this.position.x -= 1;
        if(keyDown("ArrowRight"))
	    this.position.x += 1;
    }

    render() {
        FONT.renderChar(AT, this.position.x, this.position.y, WHITE, BLACK);
    }
}

var player;

init = function() {
    player = new Player(vector2(5, 5));
    player.init();
    return true;
}

update = function() {
    player.update();
}

render = function() {
    player.render();
}
```

<h2>Level</h2>

Now, if you made an entire game doing everything like this, it would get cluttered *very* fast.<br>

So, how do we fix it? In JSCII, we use a *Level*.<br>
It's like a Scene in Unity or Godot, but it's called a Level because it handles other stuff too.<br><br>

Let's incorporate this into our little game.<br><br>

```
var level;

...

init = function() {
    level = new Level();
    level.addEntity(new Player(vector2(5, 5)));
    level.init();
    return true;
}

update = function() {
    level.update();
}

render = function() {
    level.render();
}
```

We start out, by removing the player variable, and making a variable named level. Then, we create it in the init function, (I do this so that if you need to restart the game, you can just call init()) then we call level.init(), level.update() and level.render() in init(), update() and render().<br><br>

Next, we need to do something in the Player Entity. The init(), update() and render() functions of an Entity, actually get level as a parameter! Let's add that.<br><br>

```
class Player extends Entity {
    ...
    init(level) {
    }

    update(level) {
        ...

    render(level) {
        ...
```

<h2>Components</h2>

So *now* if we tried to make a game with this... it would still be pretty cluttered.<br>

So what else can we do? **Components**. Components are things we can add to Entities, to add more functionality. So, what functionality do we have? Player movement. So, let's make a PlayerController component!<br><br>

```
class PlayerController extends Component {
    constructor(entity) {
        super(entity);
    }

    update(level) {
	if(keyDown("ArrowUp"))
	    this.entity.position.y -= 1;
	if(keyDown("ArrowDown"))
	    this.entity.position.y += 1;
	if(keyDown("ArrowLeft"))
            this.entity.position.x -= 1;
	if(keyDown("ArrowRight"))
	    this.entity.position.x += 1;
    }
}
```

Each component takes in what entity it is attached to. Then, it passes it to the super() and the Component class will handle it.<br>
Components also have an init(), update() and render(), though just like Entity, you don't have to use them all.<br><br>

So how do we add Components to Entities? You might be thinking. *Well*, this is how!<br><br>

```
class Player extends Entity {
    constructor(position = vZero()) {
        super("player", position, ["player"]);
        this.controller = new PlayerController(this);
        this.renderer = new CharRenderer(this, "default", AT, WHITE, BLACK);
    }
    ...
    update(level) {
        this.controller.update(level);
    }
    
    render(level) {
        this.renderer.render(level);
    }
}
```

We just add it as a property of the Entity! JSCII also comes with a CharRenderer Component, so we add that to the Player too.<br>
The CharRenderer takes 5 parameters. Entity, RenderLayer, Char, Foreground Color, and Background Color. The render layer is initialized in the Level when you create a new one. Although, you'll notice, that we didn't pass anything through. That's because, Level has 3 default render layers. Default, lighting, and ui. (It renders in the order: default first, then lighting, then ui. So UI is on top, and default is on bottom)<br><br>

Here's *all* the code so far!

```
class PlayerController extends Component {
    constructor(entity) {
        super(entity);
    }

    update(level) {
        if(keyDown("ArrowUp"))
            this.entity.position.y -= 1;
        if(keyDown("ArrowDown"))
            this.entity.position.y += 1;
        if(keyDown("ArrowLeft"))
            this.entity.position.x -= 1;
        if(keyDown("ArrowRight"))
            this.entity.position.x += 1;
    }
}

class Player extends Entity {
    constructor(position = vZero()) {
        super("player", position, ["player"]);
        this.controller = new PlayerController(this);
        this.renderer = new CharRenderer(this, "default", AT, WHITE, BLACK);
    }

    update(level) {
        this.controller.update(level);
    }

    render(level) {
        this.renderer.render(level);
    }
}

var level;

init = function() {
    level = new Level();
    level.addEntity(new Player(vector2(5, 5)));
    level.init();
    return true;
}

update = function() {
    level.update();
}

render = function() {
    level.render();
}
```

<h2>Tilemap</h2>
Our game is looking a little empty. So, let's add a tilemap!<br>
Adding a Tilemap, is very easy in JSCII, because the Level class handles it all for you!<br><br>

```
// If you haven't read the past sections, look at those to get some context :)

const TILESET = [
    new Tile(SPACE, BLACK, BLACK, []),
    new Tile(PERIOD, MID_DARK_GREEN, BLACK, []),
    new Tile(HASH, MID_GRAY, DARK_GRAY, ["solid"]),
];

...
    var tiles = [
        [0, 1, 0, 1, 0],
        [0, 2, 0, 0, 0],
        [1, 2, 2, 1, 1],
        [1, 0, 1, 1, 1],
        [0, 0, 1, 0, 0],
    ];
    level = new Level(["default"], new Tilemap("tilemap", TILESET, tiles));
...
```

So, we start off by making a constant, TILESET. This keeps track of *all* the different tiles in our game.<br>
Tile takes in 4 parameters. Char, Foreground Color, Background Color, and Tags.<br>
(Notice, that the last one has a "solid" tag)<br>
So, these tiles represent: empty space, grass, and a wall.<br><br>

Next, is the tiles. (I'm only using a 5x5 tilemap for simplicity's sake, but you can make yours as big as you want)<br>
You're probably wondering what the numbers mean. Well, each number is the index of the Tile it represents. So, the 0 is the first one, 1 is the second, and 2 is the third!<br><br>

Then you'll notice that the level is different now. I'm passing in only 1 render layer, (default) for simplicity, because we don't have any UI. (Maybe in a future tutorial ;))<br>
Then, we pass a tilemap straight through! We're inputing 3 parameters into Tilemap: ID, tileset, and tiles. (Tilemap also has other parameters, but we're only using these 3).<br><br>

And just like that, Level handles everything for us! (How handy! ;))

<h2>Collisions and Actions</h2>
You might try it out, and notice that the wall doesn't stop the player! So let's implement collisions with JSCII's built in Actions!<br>

An Action, (Just like Entity and Component) is a class that you extend to make your own. JSCII comes with a *basic* MoveAction that you can use for simple prototypes, that handles tilemap collisions!<br>
Let's implement that.<br><br>

```
class PlayerController extends Component {
    ...
    update(level) {
        var direction = vector2(0, 0);
        if(keyDown("ArrowUp"))
            direction.y -= 1;
        if(keyDown("ArrowDown"))
            direction.y += 1;
        if(keyDown("ArrowLeft"))
            direction.x -= 1;
        if(keyDown("ArrowRight"))
            direction.x += 1;

        new MoveAction(this.entity, level, direction).perform();
    }
}
```

So this is *basically* an overhaul of the PlayerController, so let's cover it again.<br>
First, we create a direction vector2, and modify that with the keyboard input instead of directly controlling the Entity's position.<br>
Next, we create a MoveAction() with the Entity that this component belongs to, the level, and the direction the player wants to move.<br>

Then, we *immediately* perform that action. An Action can be performed as many times as you want, though it will use the same parameters.<br>

Also, something that you should know about the MoveAction, is that it will *only* recognize something as a wall, if the tile has the tag "solid". So, double-check that and make sure you have that. :)


<h2>End</h2>
And that's the end of this tutorial! Props to you if you made it all the way through, and I hope you like JSCII! More tutorials, and documentation are coming soon, so stay tuned!

***

Next: [Documentation](https://github.com/eboatwright/JSCII/wiki/Documentation)