# Config Pincer Mode
![](https://i.imgur.com/5GqC7LY.png)

| Name | Type | Description |
| ---- | ---- | ----------- |
| BattleFieldSize| number | number of dots you would like the battle size to be. This is the area in which the dots fight over |
| ColourOneSize | number | The size in the of centre for the colour one (Blue in above) |
| ColourOneMaxLenght (optional) | number | The max size a line can be for the center (Blue in above) fighting for dots. This can be a number between 1-BattleFieldSize or a percentage %. *Default:* BattleFieldSize |
| ColourTwoMaxLenght (optional) | number | The max size a line can be for the left/right side fighting for dots. This can be a number between 1-BattleFieldSize or a percentage %. *Default:* BattleFieldSize |
| ColourTwoBiasFactor (optional) | number | The bias factor for the left/right side on even lines from being created.  Thin can a number between 0-100. *Default:* 75|
| LastSingleCellBiasFactor (optional) | number | When the pattern is generated sometimes it leaves a very noticeable single dot at the end of the battlefield, this gives it a change to remove this.  Thin can a number between 0-100. *Default:* 50|

### Example
```js
let modeConfig = {
	           BattleFieldSize: 20,
                   ColourOneSize: 10,
                   ColourOneMaxLenght: 75%,
                   ColourTwoBiasFactor: 25
                 }
```