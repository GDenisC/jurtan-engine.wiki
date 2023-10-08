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
    this.fillColor('red');
    this.fillRect(0, 0, 20, 20); // fillRect(x, y, width, height). x and y are 0.
  }
}
```

Now you can add it to canvas:

```js
new MyObject().addToCanvas();
```

Now you can see a small red rectangle in the left top corner.

Full code:

```js
import { Canvas, Instance } from '../je/index.js';

const cv = new Canvas({
  width: 1366,
  height: 768,
  ratio: true
});

class MyObject extends Instance {
  onDraw() {
    this.fillColor('red');
    this.fillRect(0, 0, 20, 20);
  }
}

new MyObject().addToCanvas();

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
  height: 768,
  ratio: true
});

class MyObject extends Instance {
  onDraw() {
    this.fillColor('red');
    this.fillRect(0, 0, 20, 20);
  }
}

class MyGame extends Scene {
  onCreate() { // this event is called only once at start!
    this.addChild(new MyObject());
  }
}

cv.start();
```
You can see a small red rectangle too.
> Note: don't use scenes for game objects, use only one scene to render all your objects (e.g. main menu scene, game scene, settings scene, etc.).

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

now you can see image in the left top corner. (don't forget `new Block().addToScene()`);

But if you want to see in center of canvas use this:
```js
import { Canvas, ImageInstance, Point } from '../je/index.js'; // add Point class

...

const block = new Block();
block.pos = new Point(cv.center.x, cv.center.y);
block.addToScene();
```
Now you can see the full image.