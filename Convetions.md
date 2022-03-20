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
All type exports should be [https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-8.html](type only exports)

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