# Canvas class

```js
new Canvas(options);
```

You can change options of canvas in `options` argument.

## Resolution (width and height)

```js
new Canvas({
    width: 1920,
    height: 1080
});
```

Now window of canvas is bigger.

## Fullscreen

> [!NOTE]
> Fullscreen is __disabled__ by default.

```js
new Canvas({ // width, height don't need when fullscreen enabled
    fullscreen: true
});
```

Now your canvas has `fullscreen` feature.

## Ratio

> [!NOTE]
> Ratio is __enabled__ by default.

```js
new Canvas({
    width: 1366,
    height: 768,
    ratio: false
});
```

Now your canvas is more pixelated.

## More
TODO