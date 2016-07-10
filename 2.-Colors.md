## Colors in BETA.js
A BETA.js color object is created by any of the color functions described below.
A color object contains color in [RGBA format](https://en.wikipedia.org/wiki/RGBA_color_space), and has four data properties:

`r`, `g` and `b` are integers in the range [0, 255], and represent the red, green and blue color channels respectively.
`a` is a number in the range [0, 1] and represents the alpha channel.

All colors also inherit a `toString` function property, which causes them to convert nicely to strings in CSS `rgba()` notation when needed.
```js
var string = color.toString(); // "rgba(150, 75, 0, 0.75)"
```

### Functions
BETA.js includes a few functions to enable the use of several color formats, as well as enable color operations between color formats.

#### BETA.rgba(red, green, blue, alpha)
Constructs a color object with the given color channels.
`red`, `green`, `blue` are integers in [0, 255],
`alpha` is a number in [0, 1]
```js
var color = BETA.rgba(200, 150, 100, 0.5); // Color {r: 200, g: 150, b: 100, a: 0.5} => "rgba(200, 150, 100, 0.5)"
```

#### BETA.rgb(red, green, blue)
Shorthand for `BETA.rgba(red, green, blue, 1)`
`red`, `green`, `blue` are integers in [0, 255]
```js
var color = BETA.rgb(200, 150, 100); // Color {r: 200, g: 150, b: 100, a: 1} => "rgb(200, 150, 100)"
```

#### BETA.hsla(hue, saturation, lightness, alpha)
Constructs an RGB color from [HSL color coordinates](https://en.wikipedia.org/wiki/HSL_and_HSV), with an additional alpha channel.
`hue` is an angle in degrees,
`saturation` and `lightness` are percentages [0, 100],
`alpha` is a number in [0, 1]
```js
var color = BETA.hsla(300, 100, 50, 0.75); // Color {r: 255, g: 0, b: 255, a: 0.75} => "rgba(255, 0, 255, 0.75)"
```

#### BETA.hsl(hue, saturation, lightness)
Alias for `BETA.hsla(hue, saturation, lightness, 1)`
`hue` is an angle in degrees,
`saturation` and `lightness` are percentages [0, 100]
```js
var color = BETA.hsl(300, 100, 50); // Color {r: 255, g: 0, b: 255, a: 1} => "rgb(255, 0, 255)"
```

#### BETA.hsva(hue, saturation, value, alpha)
Constructs an RGB color from [HSV color coordinates](https://en.wikipedia.org/wiki/HSL_and_HSV), with an additional alpha channel.
`hue` is an angle in degrees,
`saturation` and `value` are percentages [0, 100],
`alpha` is a number in [0, 1]
```js
var color = BETA.hsva(300, 100, 50, 0.75); // Color {r: 128, g: 0, b: 128, a: 0.75} => "rgba(128, 0, 128, 0.75)"
```

#### BETA.hsv(hue, saturation, value)
Alias for `BETA.hsva(hue, saturation, value, 1)`
`hue` is an angle in degrees,
`saturation` and `value` are percentages [0, 100]
```js
var color = BETA.hsv(300, 100, 50); // Color {r: 128, g: 0, b: 128, a: 1} => "rgb(128, 0, 128)"
```

#### BETA.hwba(hue, whiteness, blackness, alpha)
Constructs an RGB color from [HWB color coordinates](https://en.wikipedia.org/wiki/HWB_color_model), with an additional alpha channel.
`hue` is an angle in degrees,
`whiteness` and `blackness` are percentages [0, 100],
`alpha` is a number in [0, 1]
```js
var color = BETA.hwba(300, 25, 50, 0.5); // Color {r: 128, g: 64, b: 128, a: 0.5} => "rgba(128, 64, 128, 0.5)"
```

#### BETA.hwb(hue, whiteness, blackness)
Alias for `BETA.hwba(hue, whiteness, blackness, 1)`
`hue` is an angle in degrees,
`whiteness` and `blackness` are percentages [0, 100]
```js
var color = BETA.hwb(300, 25, 50); // Color {r: 128, g: 64, b: 128, a: 1} => "rgb(128, 64, 128)"
```