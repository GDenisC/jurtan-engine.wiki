# Class `Instance`

You can add an `Instance` class to your code by this:

```js
import { Canvas, Instance } from '../je/index.js';
```

or:

```js
import { Instance } from '../je/instance.js';
```

`Instance` is a game object.

```js
class MyObject extends Instance {
  onDraw() {
    this.fillColor = 'red';
    this.rectangle(0, 0, 20, 20); // rectangle(x, y, width, height). x and y are 0.
    this.fill();
  }
}
```

Now you can add it to game:

```js
new MyObject().addToMain();
```

Now you can see a small red rectangle in the left top corner.

Full code:

```js
import { Canvas, Instance } from '../je/index.js';

const cv = new Canvas({
  width: 1366,
  height: 768
});

class MyObject extends Instance {
  onDraw() {
    this.fillColor = 'red';
    this.rect(0, 0, 20, 20);
    this.fill();
  }
}

new MyObject().addToMain();

cv.start();
```

# Class `Scene`

You can add a `Scene` class to your code by this:

```js
import { Canvas, Scene } from '../je/index.js';
```

Scene is an game object too. But it automatically adds to canvas and can has child elements.

Here's an example:
```js
import { Canvas, Instance, Scene } from '../je/index.js';

const cv = new Canvas({
  width: 1366,
  height: 768
});

class MyObject extends Instance {
  onDraw() {
    this.fillColor = 'red';
    this.rect(0, 0, 20, 20);
    this.fill();
  }
}

class MyGame extends Scene {
  onCreate() { // this event is called only once at start!
    this.add(new MyObject());
  }
}

cv.start();
```
You can see a small red rectangle too.

> [!WARNING]
> Don't use scenes for game objects, use only one scene to render all your objects (e.g. main menu scene, game scene, settings scene, etc.).

# Class `ImageInstance`

```js
import { Canvas, ImageInstance } from '../je/index.js';
```

`ImageInstance` is an `Instance`. But now it renders an image.

```js
class Block extends ImageInstance {
  onDraw() {
    this.drawSelf(); // draws an image
  }
}
```

now you can see image in the left top corner.

> [!NOTE]
> add `new Block().addToMain()` in your code if doesn't work.

But if you want to see in center of canvas use this:
```js
import { Canvas, ImageInstance } from '../je/index.js'; // add Point class

...

const block = new Block();
block.pos = cv.center.copy(); // copy center position
block.addToMain();
```
Now you can see the full image.

# Render
## Drawing rects

```js
this.rectangle(x, y, width, height); // draw a rectangle at an angle to the center.
```

## Drawing circles

```js
this.circle(x, y, radius); // draw a circle at an angle to the center.
```

## Drawing polygons

> [!IMPORTANT]
> At the moment, the `polygon` method not used at an angle to the center.

```js
this.polygon(N); // draw a polygon with N-th number of edges.
this.polygon(N, { scale: 2 });
this.polygon(N, { rotation: 45 });
this.polygon(N, { scale: 2, rotation: 30 });
```

## Drawing custom path

> [!IMPORTANT]
> At the moment, the `path` method not used at an angle to the center.

```js
this.path([new Point(0, 0), new Point(0, 1), new Point(1, 1), new Point(0, 1)]); // draw a rectangle.
```

## Text
### Fill text

```js
this.fillText(x, y, ...text);
this.fillText(x, y, 'Number:', 1); // fill "Number: 1" text in x, y position
```

### Stroke text

```js
this.strokeText(x, y, ...text);
this.strokeText(x, y, 'Number:', 1); // stroke "Number: 1" text in x, y position
```

### Measure text

```js
const metrics = this.measureText(...text);
```

## Translate

```js
this.translate(x, y);
```

### Safe translate

```js
this.save();
{
    this.translate(x, y);
    /* code translated with x, y */
}
this.restore();
/* code translated as default */
```

### drawImage
Draw an image (required to create it).
```js
this.drawImage(image, x, y, width, height);
```

### fill
Fill in the selected area.
```js
this.fill();
this.fill('red'); // fast fillColor
```

### stroke
Stroke in the selected area.
```js
this.stroke();
this.stroke('blue'); // fast strokeColor
```

## Properties

### lineWidth
Change the width of the lines for the `stroke` method.
```js
this.lineWidth = 10;
```

### fontAlign
Set align for text.
```js
this.fontAlign = 'center';
```

### fontBaseline
The same as `fontAlign` but horizontally.
```js
this.fontBaseline = 'middle';
```

### font
```js
this.font = '32px Intel'; // '<font resolution>px <font name>'
```

### fillColor
```js
this.fillColor = 'red';
this.fillColor = [255, 0, 0]; // RGB
this.fillColor = Color.create(255, 0, 0); // don't forget to import `Color`
```

### strokeColor
The same as `fillColor` but for the `stroke` method.
```js
this.strokeColor = 'red';
```

### alpha
```js
this.alpha = 0.1;
/* code */
this.alpha = 1; // reset alpha
```