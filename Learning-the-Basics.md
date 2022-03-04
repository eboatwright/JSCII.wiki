:construction: Under construction! :construction:
<h1>Learning the Basics</h1>
<h2>Installation</h2>
If you haven't installed JSCII already, follow the instructions <a href="https://github.com/eboatwright/JSCII/wiki/Getting-Started">here</a>.

<h2>Basic Game Loop</h2>
In your game's JavaScript file, override the init(), update(), and render() functions<br><br>

```
init = function() {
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

<h2></h2>
:construction: Under construction! :construction:

***

Next: [Documentation](https://github.com/eboatwright/JSCII/wiki/Documentation)