# BETA.js docs
Please note, these documentation pages are *not finished!* Changes can and will be made, and shouldn't be relied on completely yet! Actually, that applies to the entire library, so watch out. If you encounter any issues about either the library or documentation, feel free to [open a GitHub Issue](https://github.com/CookieShade/BETA.js/issues/new).

### Requirements
A modern browser, with support for:
- `requestAnimationFrame()`
- `Object.create()`
- `Element#getBoundingClientRect()`
- `<canvas>` element
- etc.

Tested to work on Chrome 51 and Firefox 47.  
*Should* also work on:  
- Chrome 24+  
- Firefox 23+  
- Internet Explorer 10+  
- Opera 15+  
- Safari 6.1+

### Usage
- Download the library, or have it hosted on the internet

- Include the library by adding this line to your HTML file:
```html
<script src="path/to/BETA.js"></script>
```

- The `BETA` namespace is now defined and ready to be used!

It is not recommended to link directly to the GitHub repository, as it may change at any time, breaking your code. It is possible, however, to link to a specific version of the library on GitHub by following [this GitHub Help article](https://help.github.com/articles/getting-permanent-links-to-files/)

### Credits
- Mikael Tylmad and Pontus Walck for creating [advanced.js](https://github.com/datorklubben/Spelprogrammering-med-JavaScript-och-Canvas), the primary inspiration for this library

- Alvy Ray Smith for conversions from the [HSV](http://alvyray.com/Papers/CG/hsv2rgb.htm) and [HWB](http://alvyray.com/Papers/CG/hwb2rgb.htm) color formats to normal RGB