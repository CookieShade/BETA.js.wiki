## Vectors
In BETA.js, a vector is considered to be any object with `x` and `y` properties set to numbers. Mathematically, it represents a Euclidean 2D vector *(x, y)*

Example: `var vector = {x: 3, y: -4}` represents the vector *(3, -4)*

Make sure you really pass vectors to any function that take vectors as arguments, as the library does not currently (as of 4 Jul 2016) properly error-check for invalid arguments.

### Functions
BETA.js includes many functions to make working with vectors easier.

#### BETA.vector(x, y)
Returns a new vector with the specified *x* and *y* components.
```js
var vector = BETA.vector(3, -4); // {x: 3, y: -4}
```

#### BETA.v(x, y)
Alias for `BETA.vector`.
```js
var vector = BETA.v(3, -4); // {x: 3, y: -4}
```

#### BETA.vCopy(v)
Copies a vector's *x* and *y* components into a new vector.
```js
var copy = BETA.vCopy({x: 3, y: -4}); // {x: 3, y: -4}
```

#### BETA.vStringify(v)
Converts a vector into a pretty string.
```js
var string = BETA.vStringify({x: 3, y: -4}); // "(3, -4)"
```

#### BETA.vAdd(v1, v2)
Adds two vectors together, and returns the result.
```js
var sum = BETA.vAdd({x: 3, y: -4}, {x: 5, y: 2.5}); // {x: 8, y: -1.5}
```

#### BETA.vSubtract(v1, v2)
Subtracts one vector from another, and returns the result.
```js
var difference = BETA.vSubtract({x: 3, y: -4}, {x: 5, y: 2.5}); // {x: -2, y: -6.5}
```

#### BETA.vScale(v1, v2)
Multiplies two vectors component-wise, and returns the result.
```js
var product = BETA.vScale({x: 3, y: -4}, {x: 5, y: 2.5}); // {x: 15, y: -10}
```

#### BETA.vDot(v1, v2)
Returns the [dot product](https://en.wikipedia.org/wiki/Dot_product) of two vectors.
```js
var dot = BETA.vDot({x: 3, y: -4}, {x: 5, y: 2.5}); // 5
```

#### BETA.vScalarMult(v, s)
Multiplies each component by a number, and returns the result.
```js
var product = BETA.vScalarMult({x: 3, y: -4}, 3); // {x: 9, y: -12}
```

#### BETA.vScalarDiv(v, s)
Divides each component by a number, and returns the result.
```js
var quotient = BETA.vScalarDiv({x: 3, y: -4}, 3); // {x: 1, y: -1.3333333333333333}
```

#### BETA.vMagnitude(v)
Gets the [magnitude](https://en.wikipedia.org/wiki/Magnitude_(mathematics)#Euclidean_vector_space) of a vector, the distance from the origin to the vector.
```js
var magnitude = BETA.vMagnitude({x: 3, y: -4}); // 5
```

#### BETA.vNormalize(v)
[Normalizes](https://en.wikipedia.org/wiki/Unit_vector) a vector and returns the vector.
Normalizing a vector mean scaling a vector so that its magnitude becomes 1, and keeps the same direction as the original vector.
```js
var normalized = BETA.vNormalize({x: 3, y: -4}); // {x: 0.6, y: -0.8};
```

#### BETA.vAngle(v)
Gets the angle of a vector in degrees, with 0° being the positive x-axis and 90° being the positive y-axis.
```js
var angle = BETA.vAngle({x: 3, y: -4}); // -53.13010235415598
```

#### BETA.vFromPolar(radius, angle)
Constructs a vector from polar coordinates: a radius (magnitude) and an angle in degrees
```js
var vector = BETA.vFromPolar(5, -53.13010235415598); // {x: 3.0000000000000004, y: -3.9999999999999996}
```

#### BETA.vDistance(v1, v2)
Gets the [Euclidean distance](https://en.wikipedia.org/wiki/Euclidean_distance) between two vectors
```js
var dist = BETA.vDistance({x: 3, y: -4}, {x: 5, y: 2.5}); // 6.800735254367722
```

#### BETA.vGridDist(v1, v2)
Gets the grid distance, or [taxicab distance](https://en.wikipedia.org/wiki/Taxicab_geometry) between two points.
This means calulating the distance between each component separately, and adding the distances together.
```js
var dist = BETA.vGridDist({x: 3, y: -4}, {x: 5, y: 2.5}); // 8.5
```

#### BETA.vRotate(vec, pivot, angle)
Rotates a vector around a pivot point a certain number of degrees.
```js
var rotated = BETA.vRotate({x: 3, y: -4}, {x: 5, y: 2.5}, 90); // {x: 11.5, y: 0.49999999999999956}
```