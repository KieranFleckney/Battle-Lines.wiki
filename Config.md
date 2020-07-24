# Config for the BattleLine constructor  
  
| Name | Type | Description |
| ---- | ---- | ----------- |
| width | number | The width of the canvas |
| height| number | The height of the canvas |
| cellSize | number | The size of the dots on the canvas in **px**. E.G if canvas width & height is 100 and cellSize is 10 you would get 10*10 dots |
| mode | class | The mode to use when generating pattern |
| modeConfig | object | The config for the mode |
| renderer (optional) | class | The renderer to use to display generated pattern. *Default:* TextRenderer |
| rendererConfig (optional) | object | Config for renderer. *Default:* Empty object|
| seed (optional) | number | The seed you would like to use to generate pattern. *Default:* Random|
| horizontal (optional) | boolen | Calculates/Draws pattern horizontal. *Default:* false|

### Examples
```js
  new BattleLines.Config(
      100,
      100,
      10,
      BattleLines.ClashMode,
      {
          BattleFieldSize: 5,
      }
  )
```

```js
  new BattleLines.Config(
      100,
      100,
      10,
      BattleLines.ScatterMode,
      {
          BattleFieldSize: 5,
      },
      BattleLines.TextRenderer,
      {},
      2020,
      true
  )
```