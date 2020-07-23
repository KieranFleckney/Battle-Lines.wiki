# Canvas Renderer

This will draw the generated pattern on a canvas provided.

| Name | Type | Description |
| ---- | ---- | ----------- |
| Canvas | CanvasElement | a html canvas or node [canvas](https://github.com/Automattic/node-canvas) |
| ColourOne | string | HEX colour or CSS gradient (**Only** HEX) |
| ColourTwo | string | HEX colour or CSS gradient (**Only** HEX) |

### Examples
```js
let canvas = document.getElementById('canvas');
{
    Canvas: canvas,
    ColourOne: '#4AD4B9',
    ColourTwo: '#9D5CF2',
}
```

```js
let canvas = document.getElementById('canvas');
{
    Canvas: canvas,
    ColourOne: 'to top left, #009bff, #01ff00',
    ColourTwo: '220deg, #FF0000, #C512EB'
}
```

```js
let canvas = document.getElementById('canvas');
{
    Canvas: canvas,
    ColourOne: '#01ff00',
    ColourTwo: '#FF0000, #C512EB'
}
```