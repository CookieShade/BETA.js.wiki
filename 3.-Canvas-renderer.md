## The canvas renderer interface

A BETA.js canvas renderer object is essentially a more convenient wrapper for an [HTMLCanvasElement](https://developer.mozilla.org/en/docs/Web/API/HTMLCanvasElement), with access to extra data properties and, most importantly, many functions for rendering on the canvas.

### Conventions
Positions and sizes are in pixels. The origin (0, 0) is at the top-left of the canvas, the positive x-axis goes to the right, and the positive y-axis goes downwards.

Angles start at on the positive x-axis, passing the positive y-axis at 90°. As such, 0° points right, 90° points down, 180° points left and 270° points up.

A `color` parameter accepts either a [CSS color value](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value), a [CanvasGradient](https://developer.mozilla.org/en-US/docs/Web/API/CanvasGradient) or a [CanvasPattern](https://developer.mozilla.org/en-US/docs/Web/API/CanvasPattern) (see the Mozilla Developer Network's [tutorial on the subject](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Applying_styles_and_colors) to learn more).
Because a BETA.js color object converts to a string representing a CSS color value, it can be passed directly to a `color` argument.

For the purposes of this documentation page, an instance of a BETA.js canvas renderer object will be referred to as `renderer`.

### Data properties

#### renderer.id
Contains the HTML `id` attribute of the <canvas> element.

#### renderer.canvas
Contains the HTMLCanvasElement which is rendered upon.

#### renderer.context
Contains the [CanvasRenderingContext2D](https://developer.mozilla.org/en/docs/Web/API/CanvasRenderingContext2D), which provides the base API used in all rendering functions.

#### renderer.width
Contains the width of the canvas, in pixels. Changing this property won't have any effect on the canvas.

#### renderer.height
Contains the height of the canvas, in pixels. Changing this property won't have any effect on the canvas.

#### renderer.size
Contains a vector representing the size of the canvas, in pixels. Changing this property won't have any effect on the canvas.

### Functions

#### BETA.getRenderer(id)
Constructs a renderer object from a `<canvas>` element with the specified `id` atrribute.
```js
var renderer = BETA.getRenderer("myCanvas");
```

#### renderer.resize(x, y)
Resizes the renderer canvas, including its CSS size, to a certain size, in pixels.
```js
renderer.resize(1920, 1080);
```

#### renderer.resizeByVector(vector)
Resizes the renderer canvas, including its CSS size, to a certain size, in pixels.
```js
renderer.resizeByVector({x: 1920, y: 1080});
```

#### renderer.resizeToMax()
Resizes the renderer canvas, including its CSS size, to the size of the browser window.
```js
renderer.resizeToMax();
```

#### renderer.line(posA, posB, thickness, color)
Draws a line between two points on the canvas.
```js
renderer.line({x: 30, y: 30}, {x: 20, y: 50}, 1, "Black");
```

#### renderer.fillCircle(pos, radius, color)
Draws a filled circle on the canvas.
```js
renderer.fillCircle({x: 100, y: 50}, 50, "Red");
```

#### renderer.lineCircle(pos, radius, thickness, color)
Draws the circumference of a circle on the canvas.
```js
renderer.lineCircle({x: 100, y: 50}, 50, 2, "#AAA");
```

#### renderer.fillSector(pos, radius, startAngle, endAngle, color)
Draws a filled circle sector on the canvas.
```js
renderer.fillSector({x: 100, y: 50}, 50, 90, 135, "Blue")
```

#### renderer.lineSector(pos, radius, startAngle, endAngle, thickness, color)
Draws the outline of a circle sector on the canvas.
```js
renderer.lineSector({x: 100, y: 50}, 50, 90, 135, 1, "#303030");
```

#### renderer.arc(pos, radius, startAngle, endAngle, thickness, color)
Draws a circle arc on the canvas.
```js
renderer.arc({x: 100, y: 50}, 50, 90, 135, 1, "#303030");
```

#### renderer.fillRect(pos, size, color)
Draws a filled rectangle on the canvas.
```js
renderer.fillRect({x: 50, y: 30}, {x: 30, y: 50}, BETA.hwb(270, 30, 0);
```

#### renderer.lineRect(pos, size, thickness, color)
Draws the perimeter of a rectangle on the canvas.
```js
renderer.lineRect({x: 50, y: 30}, {x: 30, y: 50}, BETA.hwb(0, 30, 100);
```

#### renderer.fillPolygon(posArray, color)
Draws a filled polygon on the canvas. `posArray` is an array of vectors which defines the vertices of the polygon.
```js
renderer.fillPolygon([{x: 50, y: 30}, {x: 100, y: 20}, {x: 70, y: 70}], "rgb(150, 75, 0)");
```

#### renderer.linePolygon(posArray, thickness, color)
Draws the perimeter of a polygon on the canvas. `posArray` is an array of vectors which defines the vertices of the polygon.
```js
renderer.fillPolygon([{x: 50, y: 30}, {x: 100, y: 20}, {x: 70, y: 70}], 3, "rgb(75, 75, 75)");
```

#### renderer.clear()
Clears the entire canvas of any colored pixels. Mostly used for rendering multiple frames after one another.
```js
renderer.clear();
```

#### renderer.clearRect(pos, size)
Clears a rectangular portion of the canvas of any colored pixels.
```js
renderer.clear({x: 50, y: 30}, {x: 30, y: 50});
```

#### renderer.fill(color)
Fills the entire canvas with the same color or pattern.
```js
renderer.fill("Black");
```

#### renderer.drawImage(img, pos, [size])
Renders a image (specifically, a [CanvasImageSource](https://developer.mozilla.org/en-US/docs/Web/API/CanvasImageSource)) on the canvas. If a size is provided, the image is resized to fit that size. If not, the image is rendered at its default size.
```js
var image = document.getElementById("myImage");
renderer.drawImage(image, {x: 50: y: 30}, {x: 400, y: 300});
```

#### renderer.text(pos, text, font, size, color)
Renders some text on the canvas in a given font.
The font is specified as a [CSS font](https://developer.mozilla.org/en-US/docs/Web/CSS/font), and the font size is in CSS pixels.
```js
renderer.text({x: 100, y: 100}, "Hello world!, "Arial", 16, "Black");
```

#### renderer.translate(x, y)
Moves the origin of the coordinate system by a certain number of pixels.
```js
renderer.translate(-200, 100);
```

#### renderer.translateByVector(vector)
Moves the origin of the coordinate system by a certain number of pixels.
```js
renderer.translateByVector({x: -200, y: 100});
```

#### renderer.scale(x, y)
Scales the coordinate system axes by a factor each.
```js
renderer.scale(2, 1.5);
```

#### renderer.scaleByVector(vector)
Scales the coordinate system axes by a factor each.
```js
renderer.scaleByVector({x: 2, y: 1.5});
```

#### renderer.rotate(degrees)
Rotates the coordinate system around the origin by an angle in degrees.
```js
renderer.rotate(90);
```

#### renderer.rotateRad(radians)
Rotates the coordinate system around the origin by an angle in radians.
```js
renderer.rotateRad(Math.PI/2);
```

#### renderer.save()
Saves the orientation of the current coordinate system, and pushes it onto a stack.
```js
renderer.save(); //default state saved
renderer.rotate(90);
renderer.scale(2, 2);
```

#### renderer.restore()
Reverts the coordinate system to the previously saved orientation, and removes it from the stack.
```js
renderer.save(); //default state saved
renderer.rotate(90);
renderer.scale(2, 2);

renderer.restore(); //reverted to default state
```