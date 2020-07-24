You are able to pass in a custom renderer when you create the BattleLines Object. This allows you to renderer the pattern in any way you would like. I will provide example for both Typescript and Javascript.  
- [Typescript](#Typescript)
- [Javascript](#Javascript)
- [Standard Config Values](#Standard-Config-Values)
- [Grid](#Grid)
- [Cell](#Cell)


### Typescript

To created a custom renderer in typescript you will need created a class which implements the Interface "IRenderer". See IRenderer below:

```ts
interface IRenderer {
    Draw(points: Array<Array<Cell>>, args?: any): void;
    Export(opt?: any): any;
}
```
The Constructor takes a parameter of "any".  This value is the config which is passed in when creating the BattleLines object. Some values are added to your config no matter what, See this [section](#Standard-Config-Values).

See the implentation of the TextRenderer below:
```ts
class TextRenderer implements IRenderer {
    constructor(config: any) {
        if (config) {
            console.log(config);
        }
    }

    Draw(points: Array<Array<Cell>>): void {
        for (const row of points) {
            let currentLine: string = '';
            for (const point of row) {
                if (point.Type === CellTypes.Victory) {
                    currentLine += '+';
                } else if (point.Type === CellTypes.Defeat) {
                    currentLine += '-';
                } else if (point.Type === CellTypes.BattleGround) {
                    currentLine += '?';
                } else {
                    currentLine += '|';
                }
            }
            console.log(currentLine);
        }
    }

    Export(): void {
        console.log('Nothing to export :(');
    }
}
```

### Javascript
To created a custom renderer in Javascript you will need created a class object

#### Constructor():
**Parameters**  
object - config is passed in when creating the BattleLines object. Allows users to pass in data. Some values are added to your config no matter what, See this [section](#Standard-Config-Values).  

#### Draw():
**Parameters**  
2d Array - a 2d array which holds all the cell objects from the grid.

#### Export():
**Parameters**  
any - When you call BattleLines.Export(args) the args are passed into this function.  

See the implentation of the TextRenderer as Javascript below:
```js
class TextRenderer {
    constructor(config) {
        if (config) {
            console.log(config);
        }
    }

    Draw(points) {
        for (const row of points) {
            let currentLine = '';
            for (const point of row) {
                if (point.Type === 1) {
                    currentLine += '+';
                }
                else if (point.Type === 2) {
                    currentLine += '-';
                }
                else if (point.Type === 0) {
                    currentLine += '?';
                }
                else {
                    currentLine += '|';
                }
            }
            console.log(currentLine);
        }
    }

    Export() {
        console.log('Nothing to export :(');
    }
}
```
### Standard Config Values
When the renderer object is created it passes the rendererconfig to allow user settings to be passed to the renderer. However some default are add to this also.  
- **Width** from [config](Config)
- **Height** from [config](Config)
- **CellSize** from [config](Config)
- **Horizontal** from [config](Config)
- **Random** object "[SeedRand](#SeedRand)" generate random numbers using the seed. 
### Grid
Grid object holds the pattern which has been generated.
- **Rows** Number of rows
- **Columns** Number of Columns
- **Cells** 2d array of [cells](#Cell)
### Cell
- **X** position on grid
- **Y** position on grid
- **Type** the type of cell

**Cell Types**  
- 0 = BattleGround
- 1 = Victory
- 2 = Defeat
### SeedRand
SeedRand allows you to generate numbers using the current seed. This allows users to regenerate a pattern with a certain seed.  
  
You can use set the min and max values that can be generated with .Min & .Max variables.  
  
Then you can call .Next() to get the next number.