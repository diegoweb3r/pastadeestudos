
# Fruit Picker

### Instructions

<p align="justify">

Callback functions are functions passed as arguments. This programming pattern creates a sequence of function calls in both synchronous and asynchronous programming. Writing a callback function is no different from writing a function; however, the callback function must match the signature defined by the calling function.

```javascript
const squareLength = 5;

// Caller function takes a callback function
function applyToSquare(callback) {
  return callback(squareLength);
}

// Callback must expect the possible argument from the calling function
function areaOfSquare(number) {
  return number * number;
}

applyToSquare(areaOfSquare); // => 25
```

You may also write callbacks as a function expression, anonymous function expression, or arrow function expression:

```javascript
applyToSquare(function squarePerimeter(side) {
  return side * 4;
});

applyToSquare(function (side) {
  return side * 4;
});

applyToSquare((side) => {
  return side * 4;
});
```

You are creating a new online portal for your patrons to order their fruit fresh from the grocer. The grocer has an API that you can use to see if they have the inventory desired by your customers. You need to create a small library of functions for interacting with the grocer's API.

</p>

#### Task 1 - Define the onSuccess callback function

<p align="justify">

The portal should notify your customer if their order was successful. Define the `onSuccess` callback function that will be called if the order was successful due to the grocer having enough fruit in stock. This function should invoke the imported `notify` function, passing `{ message: 'SUCCESS' }` to let your customer know that their order was successful.

```javascript
onSuccess();
// => `notify` called with `{ message: 'SUCCESS' }`
```

</p>

### 💡 Solution

```javascript
export function onSuccess() {
    notify({ message: 'SUCCESS' });
  
}
```

#### Task 2 - Define the onError callback function

<p align="justify">

The portal should notify your customer if their order was unsuccessful. Define the `onError` callback function that will be called if the order was unsuccessful because the grocer does not have the fruit in stock or there was an error. This function should invoke the imported `notify` function, passing `{ message: 'ERROR' }` to let your customer know that their order was unsuccessful.

```javascript
onError();
// => `notify` called with `{ message: 'ERROR' }`
```

</p>

### 💡 Solution

```javascript
export function onError() {
  notify({ message: 'ERROR' });

}
```

#### Task 3 - Implement the orderFromGrocer function

<p align="justify">

Fruit orders are placed through the grocer's API via the provided `order` function. This function receives three arguments: a query, containing the variety and quantity of fruit requested, a callback function to be invoked when the order is successful, and a callback function to be invoked when the order encounters an error.

You want to insulate your codebase from potential external changes and decide to wrap the call to the `order` function inside a new function named `orderFromGrocer`. Implement the `orderFromGrocer` function that attempts to place an order via a call to the grocer's API `order` function, making sure to forward the arguments passed into `orderFromGrocer` to the API call.

The query takes the form of an object:

```javascript
const query = {
  variety: string,
  quantity: number,
};

orderFromGrocer(
  { variety: 'pear', quantity: 12 },
  exampleSuccessCallback,
  exampleErrorCallback,
);
// => `order` was called with the query and the callbacks
```

</p>

### 💡 Solution

```javascript
export function orderFromGrocer(query, onSuccessCallback, onErrorCallback) {
    order(query, onSuccess, onError);
}
```

#### Task 4 - Define the postOrder helper function

<p align="justify">

Your customers are now able to place fruit orders via your portal, however, you notice that you are invoking the `orderFromGrocer` function in many different places across your codebase, each time having to pass in a query and the two callback functions as arguments. Seeing an opportunity to refactor your code, you think it would be simpler if you could place an order by just passing the variety and quantity of fruit required. Define the `postOrder` helper function that takes variety and quantity as arguments and attempts to place an order with the grocer.

```javascript
postOrder('peach', 100);
// => order placed for 100 peaches
```

</p>

### 💡 Solution

```javascript
export function postOrder(variety, quantity) {
 const query = {
    variety,
    quantity,
  };

  orderFromGrocer(query, onSuccess, onError);
}
```
