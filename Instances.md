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