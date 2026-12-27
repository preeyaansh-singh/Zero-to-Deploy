# JavaScript Class 09 — Advanced Array Methods

## 1. Array iteration

- **Iteration:** visiting the elements of an array one by one to perform an operation.
- JavaScript provides built-in array methods for processing collections without manually writing an index-based loop.
- The four methods covered in this class are `forEach()`, `map()`, `filter()` and `reduce()`.
- Methods are called using dot notation: `array.method()`.

## 2. Callback functions

- A callback is a function passed to another function or method to be executed by it.
- These array methods execute their callback for each existing element of the array, in ascending index order.
- A callback can be a function declaration, function expression or arrow function.
- `forEach()`, `map()` and `filter()` receive the same three callback arguments:

```js
array.method((value, index, array) => {
    // Perform an operation
});
```

| Parameter | Meaning |
|---|---|
| `value` | Current element |
| `index` | Index of the current element, starting at 0 |
| `array` | Original array being processed |

- Parameter names are customizable; their positions determine the values received.
- Declare only the parameters you need.
- **Technical clarification:** the third callback parameter is also available, although the lecture primarily uses the first two. These methods skip empty slots in sparse arrays.

## 3. `forEach()` — iterate through elements

- Executes a callback for each existing array element.
- Useful for displaying data, updating a page, or performing other side effects.
- Returns `undefined`, regardless of what the callback returns.
- Does not automatically modify the original array.

### Syntax

```js
array.forEach((value, index) => {
    // Perform an operation
});
```

### Accessing values and indexes

```js
const myArray = ["BMW", "Honda", "Car", 89, 67, false];

myArray.forEach((value, index) => {
    console.log(index, value);
});
```

Output:

```text
0 BMW
1 Honda
2 Car
3 89
4 67
5 false
```

- The callback receives one element at a time, not the entire collection in its first parameter.
- Execution finishes automatically after all existing elements have been visited.

## 4. Different callback syntaxes with `forEach()`

### Arrow function

```js
const products = ["Laptop", "Mouse", "Keyboard"];
products.forEach((value) => console.log(value));
```

### Function declaration

```js
function displayProduct(value, index) {
    console.log(value);
}

products.forEach(displayProduct);
```

- Pass `displayProduct`, not `displayProduct()`, because the method needs the function itself.

### Function expression

```js
products.forEach(function (value, index) {
    console.log(value);
});
```

All three examples display:

```text
Laptop
Mouse
Keyboard
```

## 5. Return behaviour of `forEach()`

```js
const products = ["Laptop", "Mouse", "Keyboard"];

const result = products.forEach((value) => {
    return value;
});

console.log(result); // undefined
```

- The callback can return a value, but `forEach()` ignores it.
- The variable `result` receives the method's return value, which is `undefined`.
- **Technical clarification:** this does not mean that `forEach()` cannot perform calculations or modify data. It can perform operations inside its callback; it simply does not collect callback results into a new array.

```js
let total = 0;
[10, 20, 30].forEach((value) => {
    total += value;
});
console.log(total); // 60
```

## 6. `map()` — transform array elements

- Executes a callback for each existing element.
- Creates a new array containing the callback's returned values.
- The resulting array has the same length as the original array.
- Useful when every element needs to be transformed, such as calculating discounts or extracting object properties.
- Does not directly mutate the original array.

### Syntax

```js
const result = array.map((value, index) => {
    return transformedValue;
});
```

### Returning elements

```js
const products = ["Laptop", "Mouse", "Keyboard"];
const result = products.map((value) => value);

console.log(result); // ["Laptop", "Mouse", "Keyboard"]
```

- A new array is created even when the values are unchanged.
- `result === products` is `false` because they are different array objects.

## 7. Practical application — product discounts

```js
const prices = [1000, 2000, 3000];

const discountedPrices = prices.map((price) => {
    return price - 100;
});

console.log(discountedPrices); // [900, 1900, 2900]
console.log(prices);           // [1000, 2000, 3000]
```

| Original price | Callback result |
|---:|---:|
| 1000 | 900 |
| 2000 | 1900 |
| 3000 | 2900 |

- The same logic works for three products or thousands of products.
- Each callback result is stored at the corresponding index of the new array.
- Shorter equivalent using implicit return:

```js
const discountedPrices = prices.map(price => price - 100);
```

## 8. `forEach()` vs `map()`

| Feature | `forEach()` | `map()` |
|---|---|---|
| Main purpose | Perform an action | Transform elements |
| Return value | `undefined` | New array |
| Callback return | Ignored | Collected in new array |
| Directly mutates original | No | No |
| Chain another array method on result | No | Yes |
| Typical use | Logging, side effects | Calculations, data transformation |

- Use `forEach()` when the result of each callback does not need to be collected.
- Use `map()` when a transformed array is needed.
- **Technical clarification:** callbacks in either method can explicitly mutate the original array or its objects. Neither method automatically mutates it.

## 9. `filter()` — select matching elements

- Creates a new array containing only elements that satisfy a condition.
- The callback acts as a **predicate**: its return value determines whether an element is retained.
- A truthy callback result retains the original element; a falsy result excludes it.
- The original order of retained elements is preserved.
- The resulting array may contain fewer elements, the same number of elements, or no elements.

### Syntax

```js
const result = array.filter((value, index) => {
    return condition;
});
```

## 10. Practical application — filter product prices

```js
const prices = [1000, 6789, 999, 879, 567, 800, 789, 2000];

const filteredPrices = prices.filter(price => price > 1000);

console.log(filteredPrices); // [6789, 2000]
```

| Price | `price > 1000` | Retained? |
|---:|---|---|
| 1000 | false | No |
| 6789 | true | Yes |
| 999 | false | No |
| 879 | false | No |
| 567 | false | No |
| 800 | false | No |
| 789 | false | No |
| 2000 | true | Yes |

- `>` excludes the boundary value.
- `>=` includes the boundary value.

```js
console.log(prices.filter(price => price >= 1000));
// [1000, 6789, 2000]
```

- `filter()` returns the matching elements, not the Boolean results of the condition.
- If no elements match, it returns `[]`, not `undefined`.

## 11. Arrays of objects

- An array can contain objects as its elements.
- Each object occupies an array index and can contain multiple properties.
- Access an object using its index and then access its property using dot notation.

```js
const users = [
    { name: "Dev", age: 15 },
    { name: "Manny", age: 20 },
    { name: "Daisy", age: 25 },
    { name: "Rahul", age: 18 }
];

console.log(users[0]);     // { name: "Dev", age: 15 }
console.log(users[0].age); // 15
```

- Such collections are common in websites, databases and API responses.

## 12. Practical application — filter students by age

```js
const filteredStudents = users.filter((student) => {
    return student.age > 18;
});

console.log(filteredStudents);
```

Output:

```js
[
    { name: "Manny", age: 20 },
    { name: "Daisy", age: 25 }
]
```

- Each callback receives one complete student object.
- `student.age` extracts the age used for comparison.
- The entire matching object is retained, not just its age.

```js
const eligibleStudents = users.filter(student => student.age >= 18);
```

- This includes Manny, Daisy and Rahul.
- Dev is excluded because his age is below 18.

## 13. `reduce()` — combine elements into one result

- Processes array elements to produce one accumulated result.
- Common uses include totals, sums, shopping cart calculations and aggregating data.
- Unlike `map()` and `filter()`, its result does not have to be an array.
- **Technical clarification:** the final result may be a number, string, object, array or any other JavaScript value.

### Syntax

```js
const result = array.reduce((accumulator, currentValue) => {
    return updatedAccumulator;
}, initialValue);
```

| Parameter | Meaning |
|---|---|
| `accumulator` | Result accumulated so far |
| `currentValue` | Current array element |
| `currentIndex` | Optional third callback parameter: current index |
| `array` | Optional fourth callback parameter: original array |
| `initialValue` | Optional second argument to `reduce()`, outside the callback |

- The callback's returned value becomes the accumulator for the next iteration.
- The final accumulator becomes the method's return value.

## 14. `reduce()` without an initial value

```js
const numbers = [10, 20, 30];

const total = numbers.reduce((accumulator, currentValue) => {
    return accumulator + currentValue;
});

console.log(total); // 60
```

- For a nonempty, dense array, the first element becomes the initial accumulator.
- The callback starts with the second element.

### Dry run

| Iteration | Accumulator | Current value | Returned value |
|---:|---:|---:|---:|
| 1 | 10 | 20 | 30 |
| 2 | 30 | 30 | 60 |

Final result: `60`.

Another example:

```js
const numbers = [1, 2, 3, 4];
const total = numbers.reduce((acc, current) => acc + current);
console.log(total); // 10
```

| Iteration | Accumulator | Current | Updated accumulator |
|---:|---:|---:|---:|
| 1 | 1 | 2 | 3 |
| 2 | 3 | 3 | 6 |
| 3 | 6 | 4 | 10 |

## 15. `reduce()` with an initial value

```js
const numbers = [1, 2, 3, 4];

const result = numbers.reduce((accumulator, currentValue) => {
    return accumulator + currentValue;
}, 5);

console.log(result); // 15
```

- The accumulator starts at `5` instead of the first array element.
- The callback starts at index `0`.

| Iteration | Accumulator | Current value | Updated accumulator |
|---:|---:|---:|---:|
| 1 | 5 | 1 | 6 |
| 2 | 6 | 2 | 8 |
| 3 | 8 | 3 | 11 |
| 4 | 11 | 4 | 15 |

### Initial value comparison

| Feature | Without initial value | With initial value |
|---|---|---|
| Starting accumulator | First element | Supplied value |
| First current element | Second element | First element |
| Empty array | Throws `TypeError` | Returns initial value |
| `[1, 2, 3, 4]` sum | 10 | 15 with initial value 5 |

- These starting positions assume a dense array; sparse arrays use the first existing elements.
- For summation, explicitly providing `0` is generally preferable.

```js
const total = [10, 20, 30].reduce((acc, value) => acc + value, 0);
console.log(total); // 60
```

## 16. Practical application — shopping cart total

- An e-commerce cart can store each product as an object inside an array.
- Use `reduce()` to add the price of every product.
- The accumulator should start at `0`, since the desired result is a numeric total rather than a product object.

```js
const cart = [
    { product: "Laptop", price: 50000 },
    { product: "Mouse", price: 1000 },
    { product: "Keyboard", price: 2000 }
];

const total = cart.reduce((accumulator, current) => {
    return accumulator + current.price;
}, 0);

console.log(total); // 53000
```

| Product | Accumulator before | Price | Accumulator after |
|---|---:|---:|---:|
| Laptop | 0 | 50000 | 50000 |
| Mouse | 50000 | 1000 | 51000 |
| Keyboard | 51000 | 2000 | 53000 |

- `current` contains the complete product object.
- `current.price` extracts the numeric price.
- The final accumulator represents the total cart price.
- **Transcript clarification:** the lecture's cart prices and total are transcribed inconsistently. The example above uses a consistent reconstructed set of prices and a verified total.

## 17. Important mistakes and technical rules

### Missing `return` in `map()`

```js
console.log([1, 2, 3].map(n => { n * 2; }));
// [undefined, undefined, undefined]

console.log([1, 2, 3].map(n => n * 2));
// [2, 4, 6]
```

- An arrow function with curly braces needs an explicit `return` to return a calculated value.
- The same rule applies to `filter()` and `reduce()` callbacks.

### Missing `return` in `filter()`

```js
console.log([1, 2, 3].filter(n => { n > 1; })); // []
console.log([1, 2, 3].filter(n => n > 1));      // [2, 3]
```

### Missing `return` in `reduce()`

```js
console.log([1, 2, 3].reduce((acc, n) => { acc + n; }, 0));
// undefined
```

- Without a return, the next accumulator receives `undefined`.

### Empty arrays

```js
console.log([].map(n => n * 2));           // []
console.log([].filter(n => n > 0));        // []
console.log([].forEach(n => console.log(n))); // undefined
console.log([].reduce((acc, n) => acc + n, 0)); // 0
```

- `[].reduce((acc, n) => acc + n)` throws a `TypeError`.

### Original array and object references

- None of the four methods directly mutates the original array.
- A callback can still explicitly change its elements or their properties.
- `map()` and `filter()` create new arrays, but objects inside them may still reference the original objects.
- A new array is not necessarily a deep copy.

## 18. Advanced array methods comparison

| Method | Purpose | Callback return | Method return |
|---|---|---|---|
| `forEach()` | Perform an action on each element | Ignored | `undefined` |
| `map()` | Transform every element | Transformed value | New array of same length |
| `filter()` | Select matching elements | Truthy/falsy condition | New array of matching elements |
| `reduce()` | Accumulate a result | Updated accumulator | Final accumulated value |

- Display each product: `forEach()`.
- Calculate a new price for every product: `map()`.
- Select products above a certain price: `filter()`.
- Calculate the total price of all products: `reduce()`.
