## `onCreate` event

Calls after the constructor.

```js
onCreate() {
    this.myVar = 123;
}
```

## `onBegin` event

Calls before `onUpdate` and `onDraw` events but after `onCreate`.

```js
onBegin() {
    this.pos = cv.center.copy(); // override position
}
```

## `onUpdate` event

Calls before `onDraw`

```js
onUpdate() {
    this.pos = cv.center.copy(); // always in the center of screen
}
```

## `onDraw` event

You can draw your object here. *Note: The instance is already at position x, y*

```js
onDraw() {
    this.circle(0, 0, 100, 100);
    this.fill('red'); // draw red circle
}
```
## `onDestroy` event

Calls after destroying object (instance).

```js
onDestroy() {
    console.log('i am dead');
}
```