## Images
BETA.js provides a few functions to help with loading and handling images. An image is stored as an [HTMLImageElement](https://developer.mozilla.org/en/docs/Web/API/HTMLImageElement), and are mostly used in BETA.js for rendering images using `renderer.drawImage()`.

#### BETA.loadImage(url)
Starts loading an image specified by a URL, and returns it.
Throws an `Error` if the URL does not point to a valid image.

```js
var image = BETA.loadImage("https://www.example.com/image.png");
```

#### BETA.doOnImgLoad(callback)
Calls a functions when all images fetched via `BETA.loadImage()` have fully loaded, and can be safely used. Any images loaded via other means are not considered.

```js
var image = BETA.loadImage("https://www.example.com/image.png");
var image = BETA.loadImage("https://www.example.com/image.png");
```

**Caution** Overriding the `onload` events of a image fetched via `BETA.loadImage()` may cause this function to behave unexpectedly.