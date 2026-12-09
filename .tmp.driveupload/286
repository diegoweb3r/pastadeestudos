
# Elyse's Loops

### Instructions

When working with arrays, you sometimes want to execute code for each value in the array. This is called iterating or looping over the array.

Here we will look at the case where you do not want to modify the array in the process. For transforming arrays, see Concept Array Transformations instead.

### The for Loop

The most basic way to iterate over an array is to use a `for` loop, see Concept For Loops.

```javascript
const numbers = [6.0221515, 10, 23];

for (let i = 0; i < numbers.length; i++) {
  console.log(numbers[i]);
}
// => 6.0221515
// => 10
// => 23
```

### The for...of Loop

When you want to work with the value directly in each iteration and do not require the index at all, you can use a `for...of` loop.

`for...of` works like the basic `for` loop shown above, but instead of having to deal with the index as a variable in the loop, you are provided with the value directly.

```javascript
const numbers = [6.0221515, 10, 23];

// Because re-assigning number inside the loop will be very
// confusing, disallowing that via const is preferable.
for (const number of numbers) {
  console.log(number);
}
// => 6.0221515
// => 10
// => 23
```

Just like in regular `for` loops, you can use `continue` to stop the current iteration and `break` to stop the execution of the loop entirely.

### The forEach Method

Every array includes a `forEach` method that can be used to loop over the elements in the array.

`forEach` accepts a callback as a parameter. The callback function is called once for each element in the array. The current element, its index and the full array are provided to the callback as arguments. Often, only the current element or the index are used.

```javascript
const numbers = [6.0221515, 10, 23];

numbers.forEach((number, index) => console.log(number, index));
// => 6.0221515 0
// => 10 1
// => 23 2
```

There is no way to stop the iteration once the `forEach` loop was started. The statements `break` and `continue` do not exist in this context.

### Task 1 - Count Cards of a Particular Type

As a budding magician, Elyse needs to analyze her deck in lots of different ways. To keep things simple, she only uses cards with values 1-10.

Elyse wants to know how many cards of a particular type she has in her deck.

Write a function `cardTypeCheck` that takes two parameters: an array of cards (Elyse's deck) and the type of card to count.

**Note**

The function should use `forEach` and return the number of cards in the deck of the specified type.

```javascript
const cardType = 3;
cardTypeCheck([1, 2, 3, 4], cardType);
// => 1
```

### 💡 Solution

```javascript
export function cardTypeCheck(stack, card) {
  // 🚨 Use .forEach
  let count = 0;
  stack.forEach((item) => {
    if (item === card) {
      count++;
    }
  });

  return count;
}
```

### Task 2 - Count Odd or Even Cards

For another trick, Elyse needs to know how many odd or even cards there are in her deck.

Implement a function `determineOddEvenCards` that takes in two parameters: an array of cards (Elyse's deck), and a boolean (`true` is analogous to 'even', and `false` is analogous to 'odd').

This function should return a single number: the number of odd or even cards there are (depending on the value of the second argument) in the deck.

**Note**

To practice, use a `for...of` loop in the function implementation this time.

```javascript
determineOddEvenCards([1, 2, 3, 1, 5, 6], true);
// => 2

determineOddEvenCards([1, 2, 3, 1, 5, 6], false);
// => 4
```

### 💡 Solution

```javascript
export function determineOddEvenCards(stack, type) {
  // 🚨 Use a `for...of` 
  let count = 0
   for (const card of stack ){
     if ((type && card % 2 === 0) || (!type && card % 2 !== 0)){
       count++
     }
   }
  return count;
}
```
