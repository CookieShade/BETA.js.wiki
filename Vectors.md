## Vectors
In BETA.js, a vector is considered to be any object with `x` and `y` properties set to numbers. Mathematically, it represents a Euclidean 2D vector *(x, y)*

Example: `var vector = {x: 2, y: -3}` represents the vector *(2, -3)*

Make sure you really pass vectors to any function that take vectors as arguments, as the library does not currently (as of 4 Jul 2016) properly error-check for invalid arguments.

### Functions
BETA.js includes many functions to make working with vectors easier.

#### BETA.vector(x, y)
Returns a new vector with the specified *x* and *y* components.
```js
var vector = BETA.vector(2, -3);
```

#### BETA.v(x, y)
Alias for `BETA.vector`.

#### BETA.vCopy(v)
Copies a vector's *x* and *y* components into a new vector.
```js
var copy = BETA.vCopy({x: 2, y: -3});
```

#### BETA.vStringify(v)
Converts a vector into a pretty string.
```js
var str = BETA.vStringify({x: 2, y: -3}); // "(2, -3)"
```

#### BETA.vAdd(v1, v2)
Adds two vectors together, and returns the result.
```js
var sum = BETA.vAdd({x: 2, y: -3}, {x: 5, y: 2.5}); // {x: 7, y: -0.5}
```

#### BETA.vSubtract(v1, v2)
Subtracts one vector from another, and returns the result.
```js
var diff = BETA.vSubtract({x: 2, y: -3}, {x: 5, y: 2.5}); // {x: -3, y: -5.5}
```

#### BETA.vScale(v1, v2)
Multiplies two vectors component-wise, and returns the result.
```js
var prod = BETA.vScale({x: 2, y: -3}, {x: 5, y: 2.5}); // {x: 10, y: -7.5}
```

#### BETA.vDot(v1, v2)
Returns the [dot product](https://en.wikipedia.org/wiki/Dot_product) of two vectors.
```js
var dot = BETA.vDot({x: 2, y: -3}, {x: 5, y: 2.5}); // 2.5
```

#### BETA.vScalarMult(v, s)
Multiplies each component by a number, and returns the result.
```js
var prod = BETA.vScalarMult({x: 2, y: -3}, 3); // {x: 6, y: -9}
```

#### BETA.vScalarDiv(v, s)
Divides each component by a number, and returns the result.
```js
var quot = BETA.vScalarDiv({x: 2, y: -3}, 3); // {x: 0.6666666666666666, y: -1}
```

#### BETA.vMagnitude(v)
Gets the [magnitude](https://en.wikipedia.org/wiki/Magnitude_(mathematics)#Euclidean_vector_space) of a vector, the distance from the origin to the vector.
```js
var mag = BETA.vMagnitude({x: 3, y: 4}); // 5
```

#### BETA.vNormalize(v)
*not yet written*

#### BETA.vAngle(v)
*not yet written*

#### BETA.vFromPolar(radius, angle)
*not yet written*

#### BETA.vDistance(v1, v2)
*not yet written*

#### BETA.vGridDist(v1, v2)
*not yet written*

#### BETA.vRotate(vec, pivot, angle)
*not yet written*