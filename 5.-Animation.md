## The animation system
When displaying an animation, it is necessary to render multiple frames in quick succession. BETA.js provides a simple API for this purpose.

Although the API currently supports multiple separate animations running simultaneosly, it is currently not recommended to do so, as it might cause animations to run at significantly lower frame rates. Instead, it is recommended that multiple animations are combined into one call to `BETA.animate`.

#### BETA.animate(animationFn)
Calls a function every time the screen updates. The frame rate depends on the refresh rate of the monitor used. Returns a number which is the ID of the animation, which is used in `BETA.stopAnimation()`, described below.

The `animationFn` is called with one argument, which is the time since the last frame of the animation, in seconds. This measure, called delta time, is used to keep the speed of an animation independent of the frame rate, by multiplying the speed of an object with the delta time. See [this post](http://gamedev.stackexchange.com/a/35907) for a more detailed explaination of delta time.

```js
var renderer = BETA.getRenderer("myCanvas");

var position = {x: 50, y: 50};
var speed = {x: 20, y: 10};

BETA.animate(function (deltaTime)
{
    position.x += speed.x * deltaTime;
    position.y += speed.y * deltaTime;

    renderer.clear();
    renderer.fillCircle(position, 50, "lightblue");
});
```

#### BETA.stopAnimation(id)
Stops an animation from rendering any more frames. The `id` argument is the ID returned from calling `BETA.animate()`.

```js
var renderer = BETA.getRenderer("myCanvas");

var timeElapsed = 0;

var position = {x: 50, y: 50};
var speed = {x: 20, y: 10};

var id = BETA.animate(function (deltaTime)
{
    timeElapsed += deltaTime;

    position.x += speed.x * deltaTime;
    position.y += speed.y * deltaTime;

    renderer.clear();
    renderer.fillCircle(position, 50, "lightblue");

    if (timeElapsed > 5)
    {
        BETA.stopAnimation(id);
    }
});
```