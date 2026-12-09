
# Coordinate Transformation

### Introduction

<p align="justify">
Closures are a programming pattern in JavaScript which allows variables from an outer lexical scope to be used inside of a nested block of code. JavaScript supports closures transparently, and they are often used without knowing what they are.
</p>

```javascript
// Top-level declarations are global-scope
const dozen = 12;

{
  // Braces create a new block-scope
  // Referencing the outer variable is a closure.
  const twoDozen = dozen * 2;
}

// Because of the block-scope declaration, twoDozen is not available here.
twoDozen;
// => Uncaught ReferenceError: twoDozen is not defined
```

<p align="justify">
Besides braces `{}`, functions (and classes) also create new scopes, and can enclose values:
</p>

```javascript
const dozen = 12;

// Functions create a new function-scope and block-scope.
// Referencing the outer variable here is a closure.
function nDozen(n) {
  // This is declared inside the function scope, and uses the top-level scope.
  // This works, and encloses the value 12.
  const twoDozen = dozen * 2;

  // This only uses the locally declared variable and the passed argument to the parameter `n`
  return (twoDozen / 2) * n;
}

// Because of the function-scope declaration, twoDozen is not available here.
twoDozen;
// => Uncaught ReferenceError: twoDozen is not defined
```

<p align="justify">
As the `twoDozen` examples show, values can be enclosed in a nested scope (function, block, etc.), but cannot be pulled out of that context. In the majority of cases, it is intended in Modern JavaScript that a value does not leak to an outside scope.
</p>

#### Closures to save state and pass along values

<p align="justify">
Using a mutable variable declaration (like `let` or `var`) allows for some state to be preserved:
</p>

```javascript
let counter = 0;

// This function closure increments the counter's state in the outer lexical context.
// This way the counter can be shared between many calling contexts.
export function increment() {
  counter += 1;
  return counter;
}

increment();
// => 1

counter;
// => 1
```

#### Enclosing values without leaking the state

<p align="justify">
Combining the two ideas: enclosing a value to preserve state, and enclosed values do not leak to the outside, it's possible to create private values.
</p>

<p align="justify">
The most common method is to make a function that returns a function which encloses some state.
</p>

```javascript
export function makeCounter() {
  let counter = 0;

  // This returns a new function that encloses the local variable counter
  return function increment() {
    counter += 1;
    return counter;
  };
}

// Counter did not leak
counter;
// => Uncaught ReferenceError: counter is not defined

// This creates a new counter.
// This assigns the increment function to the variable myFirstCounter.
const myFirstCounter = makeCounter();

typeof myFirstCounter;
// => function

myFirstCounter.name;
// => increment

myFirstCounter();
// => 1
myFirstCounter();
// => 2

// This creates new counter (with new, separate local state / enclosed counter variable)
const mySecondCounter = makeCounter();

mySecondCounter();
// => 1

// It does not affect the first counter.

myFirstCounter();
// => 3
```

**Note**

<p align="justify">
Many programmers find closures a hard concept, and returning a function from a function is not common or not even possible in all programming languages. If you want more reading material, the guide on MDN on Closures is quite comprehensive.
</p>

### Instructions

<p align="justify">
Your design company has primarily been working with CSS transformations to build web pages. After some discussion, a decision is made to start using JavaScript to perform some calculations dynamically. Some of your teammates are less experienced with JavaScript, so you decide to use a function closure to create reusable transformation for `{x, y}` coordinate pairs.
</p>

#### Task 1 - Implement the translate2d function

<p align="justify">
Implement the `translate2d` function that returns a function making use of a closure to perform a repeatable 2d translation of a coordinate pair.
</p>

<p align="justify">
In Geometry, translation refers to moving points, vectors or shapes the same distance in one direction. It can be interpreted as addition of a constant to every point.
</p>

```javascript
const moveCoordinatesRight2Px = translate2d(2, 0);
const result = moveCoordinatesRight2Px(4, 8);
// result => [6, 8]
```

### 💡 Solution

```javascript
export function translate2d(dx, dy) {
    return function moveCoordinates(x, y){
      let results = [x + dx, y + dy]
      return results;
    }
}
```

#### Task 2 - Implement the scale2d function

<p align="justify">
Implement the `scale2d` function that returns a function making use of a closure to perform a repeatable 2d scale of a coordinate pair.
</p>

<p align="justify">
In geometry, uniform scaling refers to enlarging or shrinking vectors or shapes in the same direction. It can be interpreted as multiplying every point by a constant (scaling factor).
</p>

<p align="justify">
For this exercise, assume only positive scaling values.
</p>

```javascript
const doubleScale = scale2d(2, 2);
const result = doubleScale(6, -3);
// result => [12, -6]
```

### 💡 Solution

```javascript
export function scale2d(sx, sy) {
      return function moveCoordinates(x, y){
      let results = [x * sx, y * sy]
      return results;
    }
};
```

#### Task 3 - Compose transformation functions

<p align="justify">
Combine two transformation functions to perform a repeatable transformation. This is often called function composition, where the result of the first function `f(x)` is used as the input to the second function `g(x)`.
</p>

```javascript
const moveCoordinatesRight2Px = translate2d(2, 0);
const doubleCoordinates = scale2d(2, 2);
const composedTransformations = composeTransform(
  moveCoordinatesRight2Px,
  doubleCoordinates,
);
const result = composedTransformations(0, 1);
// result => [4, 2]
```

### 💡 Solution

```javascript
export function composeTransform(f, g) {
  return function(x, y) {
    const moveCoordinatesRight2Px = f(x, y);

    const doubleCoordinates = g(
      moveCoordinatesRight2Px[0],
      moveCoordinatesRight2Px[1]
    );
    return doubleCoordinates;
  };
}
```

#### Task 4 - Implement the memoizeTransform function

<p align="justify">
Implement the `memoizeTransform` function. It takes a function to memoize, then returns a new function that remembers the inputs to the supplied function so that the last return value can be "remembered" and only calculated once if it is called again with the same arguments.
</p>

<p align="justify">
Memoizing is sometimes used in dynamic programming. It allows for expensive operations to be done only once since their results are remembered. Note that in this exercise only the last result is remembered, unlike some solutions in dynamic programming that memoize all results.
</p>

```javascript
const tripleScale = scale2d(3, 3);
const memoizedScale = memoizeTransform(tripleScale);

memoizedScale(4, 3); // => [12, 9], this is computed since it hasn't been computed before for the arguments
memoizedScale(4, 3); // => [12, 9], this is remembered, since it was computed already
```

### 💡 Solution

```javascript
export function memoizeTransform(f) {
  // To narrow the type of the return variable, add `/** @type {[number, number]} */` above it.
    let lastX = null;
    let lastY = null;
    let lastResult = null;
    return function(x, y) {
      if (x === lastX && y === lastY && lastResult !== null) {
        return lastResult;
      }

      lastResult = f(x, y);
      lastX = x;
      lastY = y;
      return lastResult;
  };
}
```
