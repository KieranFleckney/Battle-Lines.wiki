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

See the implentation of the TextRenderer Below:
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

### Standard Config Values

### Grid
### Cell