## Exports

### Export placement
Just like all imports appear at the top, all exports should appear at the bottom

```ts
// Instead of
export const getRandomItem = ()=>{}

export const doSomething = ()=>{}


// do
const getRandomItem = ()=>{}
const doSomething = ()=>{}
export { doSomething, getRadomItems }
```

### Types
All type exports should be [type only exports](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-8.html)

```ts
// instead of 
type MyType = { p: string }

export { MyType }

// do
type MyType = { p: string }
export type { MyType }
```

### Sorting
Exports should be sorted i.e
```ts
// instead of
export { someThing,  aThing, theThing, otherThing }

// do
export { aThing, otherThing, someThing, theThing }
```

## Enums
### Using enums as types
When using enums as types only, use type only imports i.e
```ts
// Instead of
import { MyEnum } from '../somewhere';

function myFunc(a: MyEnum) {}

// do
import type { MyEnum } from '../somewhere';
function myFunc(a: MyEnum) {}
```


### Creation and usage
Use [string enums](https://www.typescriptlang.org/docs/handbook/enums.html#numeric-enums) in preference to [numeric enums](https://www.typescriptlang.org/docs/handbook/enums.html#numeric-enums) 

```ts
// instead of 
enum Direction {
  Up,
  Down,
  Left,
  Right,
}

// do 
enum Direction {
  Up = "UP",
  Down = "DOWN",
  Left = "LEFT",
  Right = "RIGHT",
}
```

### Use descriptive enum values.
```ts
// instead of
enum Direction {
  Up = 'x',
  Down = 'y',
  Left = 'z',
  Right = 'a',
}

// do 
enum Direction {
  Up = "UP",
  Down = "DOWN",
  Left = "LEFT",
  Right = "RIGHT",
}
```
``` 
