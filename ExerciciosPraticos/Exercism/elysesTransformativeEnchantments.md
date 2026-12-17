# Elyses Destructured Enchantments

### Instructions

<p align="justify">

In JavaScript, the Array class has many powerful built-in methods for transforming arrays. These methods make it much easier to convert one array into another than it otherwise would be using a simple for loop or more direct manipulation.

Some methods are pure, meaning that they do not modify the original array. They return a new one instead. Other methods however manipulate the array they are called on and do not return the modified array.

Some of the most commonly used methods to transform arrays are presented below. A full list of available methods can be found in the MDN documentation.

</p>

#### map (pure)

<p align="justify">
Create a new array by transforming each element according to a function passed as an argument. These callback functions are often written as arrow functions.
</p>

```javascript
let arr = [1, 2, 3, 4];

const newArr = arr.map((value) => value - 1);
console.log(newArr);
// => [0, 1, 2, 3]
console.log(arr);
// => [1, 2, 3, 4]
```

<p align="justify">
It is worth noting that the resulting array will always be of the same length as the original.
</p>

#### filter (pure)

<p align="justify">
Creates an array by filtering the current one, given a filtering function (that returns true if the element should be kept and false if it should be removed).
</p>

```javascript
let arr = [1, 2, 3, 4];

arr.filter((value) => value % 2 === 0);
// => [2, 4]
```

#### reduce (pure)

<p align="justify">
Reduces the array to a single value using a function that takes an accumulator and the current element of the array as parameters. This function instructs how the current element must be merged into the accumulator and returns the accumulator that will be used on the next iteration.
</p>

```javascript
let arr = [1, 2, 3, 4];

// Get the sum of elements
arr.reduce((accumulator, currentValue) => accumulator + currentValue, 0);
// => 10

// Classify the numbers by whether they are odd or not
arr.reduce(
  (accumulator, currentValue) => {
    if (currentValue % 2 === 0) {
      accumulator.even.push(currentValue);
    } else {
      accumulator.odd.push(currentValue);
    }

    return accumulator;
  },
  { even: [], odd: [] },
);
// => { even: [2, 4], odd: [1, 3] }
```

#### reverse

<p align="justify">
Reverses the elements of an array.
</p>

```javascript
const arr = [1, 2, 3, 4];

arr.reverse();
// => [4, 3, 2, 1]
```

<p align="justify">
This method modifies the array it is called on.
</p>

#### slice (pure)

<p align="justify">
Given a start and an end index, creates a sub-array from the array passed as a parameter.

The element at the end index will not be included. Also, all parameters are optional: the start index defaults to 0, and the end index defaults to the array length.
</p>

```javascript
const arr = [1, 2, 3, 4];

arr.slice(1, 2); // [2]
arr.slice(1); // [2, 3, 4]
// You can also use negative numbers, that represent the indexes
// starting from the end of the array
arr.slice(-2); // [3, 4]
```

#### splice

<p align="justify">
Removes or replaces and/or adds new elements of an array.

It takes the following parameters:

- the index of the element where to start modifying the array
- the number of elements to delete
- the elements to insert in the array (optional)

splice returns the elements that have been removed.
</p>

```javascript
const arr = ['1', '2', '5', '6'];

// Insert an element at index 2
arr.splice(2, 0, '3');
console.log(arr);
// => ['1', '2', '3', '5', '6']

// Remove 2 elements, starting at index 3 and insert 2 elements
const removed = arr.splice(3, 2, '4', '5');
console.log(removed);
// => ['5', '6']
console.log(arr);
// => ['1', '2', '3', '4', '5']

// Remove 1 element at index 1
arr.splice(1, 1);
console.log(arr);
// => ['1', '3', '4', '5']
```

#### sort

<p align="justify">
By default, sort sorts the elements of an array by first converting them to strings and then applying string comparison (see Concept Comparison). The sorting happens in-place which means the original array is modified. sort also returns that modified array which is convenient if you want to chain other methods to it.

To customize the sorting behavior, you can pass a comparison function as an argument. The comparison function itself is called with two arguments which are two elements of the array. It then needs to return the following:
</p>

- a negative number if the first argument should be sorted before the second
- a positive number if the first argument should be sorted after the second
- 0 if the order of the elements should stay the same

<p align="justify">
Here is an example of how to use a custom comparison function can be used to sort an array of objects.
</p>

```javascript
const arr = [
  { name: 'Lydia', age: 7 },
  { name: 'Anne', age: 34 },
  { name: 'Holger', age: 59 },
];

arr.sort((item1, item2) => {
  if (item1.name < item2.name) {
    return -1;
  }
  if (item1.name > item2.name) {
    return 1;
  }
  return 0;
});
// => [ { name: 'Anne', age: 34 }, { name: 'Holger', age: 59 },
// { name: 'Lydia', age: 7 } ]
```

<p align="justify">

Elyse, magician-to-be, continues her training. She will be given a deck of cards and attempt to transform that deck. She will make certain cards appear, disappear, change their values, or completely rearrange themselves. To make things easier, she usually only starts with cards numbered 1 to 10, although some of the tricks may result in larger cards being created.

</p>

#### Task 1 - Double every card

<p align="justify">
Elyse wants to double the number of every card in the deck. This may result in higher cards than 1-10.
</p>

```javascript
const deck = [1, 2, 3, 4, 10];
seeingDouble(deck);
// => [2, 4, 6, 8, 20]
```

##### Solução
```javascript
export function seeingDouble(deck) {
  const newDeck = deck.map((card) => card * 2);
  return newDeck;
}

```

#### Task 2 - Triplicate every three

<p align="justify">
Elyse wants to triplicate every 3 found in the deck. If a deck started with a single 3, after the trick the deck would have three 3's in place of the original.
</p>

```javascript
const deck = [1, 3, 9, 3, 7];
threeOfEachThree(deck);
// => [1, 3, 3, 3, 9, 3, 3, 3, 7]
```

##### Solução
```javascript
export function threeOfEachThree(deck) {
  let newDeck = [];
  newDeck = deck.reduce ((acc , card) =>{
   if(card === 3){
     acc.push(3, 3, 3);
   } else {
     acc.push(card)
   }
    return acc;
  }, [])

  return newDeck;
}

```

#### Task 3 - Keep the middle two cards

<p align="justify">
Elyse will take a deck of ten cards, and make every card disappear except the middle two cards.
</p>

```javascript
const deck = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
middleTwo(deck);
// => [5, 6]
```

##### Solução
```javascript
export function middleTwo(deck) {
  let newDeck = deck.slice(deck.length / 2 - 1, deck.length / 2 + 1);

  return newDeck;
}

```

#### Task 4 - Perform the sandwich trick

<p align="justify">
Elyse wants to move the top and bottom cards of the deck into the middle, in reverse order.

You can assume that the deck has an even number of cards.
</p>

```javascript
const deck = [1, 2, 3, 5, 6, 10];
sandwichTrick(deck);
// => [2, 3, 10, 1, 5, 6]
```

##### Solução
```javascript
export function sandwichTrick(deck) {
  const edges = [deck.pop(), deck.shift()];
  deck.splice(deck.length / 2, 0, ...edges);
  return deck;
}

```

#### Task 5 - Keep only the twos

<p align="justify">
Elyse's favorite number today is 2. In this trick, every card that isn't a 2 will disappear from the deck.
</p>

```javascript
const deck = [1, 2, 3, 4, 10, 2];
twoIsSpecial(deck);
// => [2, 2]
```

##### Solução
```javascript
export function twoIsSpecial(deck) {
  let twoDeck = deck.filter(card => card === 2);
  return twoDeck;
}

```

#### Task 6 - Put the cards in order

<p align="justify">
Elyse wishes to demonstrate her mastery of reordering the cards perfectly - no matter how well shuffled.
</p>

```javascript
const deck = [10, 1, 5, 3, 2, 8, 7];
perfectlyOrdered(deck);
// => [1, 2, 3, 5, 7, 8, 10]
```

##### Solução
```javascript
export function perfectlyOrdered(deck) {
  const orderedDeck = deck.sort((a, b) => a - b);
  return orderedDeck;
}

```

#### Task 7 - Reverse the deck

<p align="justify">
Elyse wants to change the order of the cards in the deck. After the trick, the card that is currently at the top should end up at the bottom of the deck. The second card should end up second last etc.
</p>

```javascript
const deck = [10, 1, 5, 3, 2];
reorder(deck);
// => [2, 3, 5, 1, 10]
```

##### Solução
```javascript
export function reorder(deck) {
 return deck.reverse();
}

```