# JavaScript Class 08 — Functions

## 1. Function Fundamentals

- A **function** is a reusable block of code designed to perform a specific task.
- Define the logic once and execute it whenever required by calling the function.
- Functions can accept inputs (parameters), process them and return an output.
- Inputs and explicit return values are optional.
- Benefits: reduced repetition, improved readability, easier maintenance and reusable logic.

## 2. Function Declaration and Invocation

### Syntax

```js
function functionName(parameters) {
    // Block of code
}

functionName(arguments);
```

- `function`: keyword used to declare a function.
- `functionName`: identifier used to refer to the function.
- `()`: contains parameters during declaration and arguments during invocation.
- `{}`: contains the function body.
- Invocation (calling): executing the function using its name followed by parentheses.
- Declaring a function does not execute its body.

```js
function welcome() {
    console.log("Welcome to JS class");
}

welcome();
welcome();
```

Output:

```text
Welcome to JS class
Welcome to JS class
```

## 3. Code Reusability

Without a function:

```js
console.log("Hello Dev");
console.log("Welcome");
console.log("Hello Aman");
console.log("Welcome");
```

With a function:

```js
function greeting(name) {
    console.log(`Hello ${name}`);
    console.log("Welcome");
}

greeting("Dev");
greeting("Aman");
greeting("Manny");
```

- The same function body executes for every call.
- Different arguments allow the same logic to produce different results.
- Changes to the greeting logic need to be made only once.

## 4. Parameters and Arguments

| Parameter | Argument |
|---|---|
| Variable declared in the function definition | Value supplied when calling the function |
| Receives input | Provides input |
| `name` in `function greet(name)` | `"Aman"` in `greet("Aman")` |

```js
function greet(name) {
    console.log(`Hello ${name}`);
}

greet("Aman"); // Hello Aman
greet("Rahul"); // Hello Rahul
greet();        // Hello undefined
```

- Each invocation receives its own parameter values.
- Arguments may be strings, numbers, booleans, arrays, objects or other JavaScript values.
- Parameters are local to the function.
- A missing argument normally gives its corresponding parameter the value `undefined`.

## 5. Multiple Parameters

- Separate parameters and arguments using commas.
- Arguments are assigned to parameters according to their position.

```js
function greet(name, age) {
    console.log(`Hello ${name}, Age: ${age}`);
}

greet("Aman", 56);  // Hello Aman, Age: 56
greet("Rahul", 34); // Hello Rahul, Age: 34
greet("Rahul");     // Hello Rahul, Age: undefined
```

**Technical clarification:** JavaScript does not require the number of arguments to match the number of parameters. Missing arguments become `undefined` unless a default applies; extra arguments do not create additional named parameters.

## 6. Default Parameters

- A default parameter supplies a fallback value when an argument is omitted or explicitly `undefined`.
- Use the assignment operator `=` in the parameter list.

```js
function greet(name = "Guest", age = 18) {
    console.log(`Hello ${name}, Age: ${age}`);
}

greet();           // Hello Guest, Age: 18
greet("Aman");     // Hello Aman, Age: 18
greet("Aman", 67); // Hello Aman, Age: 67
```

**Technical clarification:** Defaults do not replace `null`, `0`, `false` or an empty string.

```js
greet(undefined, 25); // Hello Guest, Age: 25
greet("Aman", 0);    // Hello Aman, Age: 0
```

## 7. Arithmetic Functions

```js
function add(a, b) {
    console.log(a + b);
}

add(10, 20); // 30
```

- `a` receives `10`; `b` receives `20`.
- The function calculates and displays `30`.
- The same pattern can be used for subtraction, multiplication and division.

## 8. The `return` Statement

- `return` sends a value back to the caller.
- The returned value becomes the result of the function call expression.
- It can be stored in a variable, printed directly or used in another expression.
- A function without an executed `return` containing a value returns `undefined`.

```js
function multiply(x, y) {
    return x * y;
}

const result = multiply(8, 9);
console.log(result); // 72
console.log(multiply(3, 4)); // 12
```

### Execution flow

1. Call `multiply(8, 9)`.
2. Assign `8` to `x` and `9` to `y`.
3. Calculate `x * y`, giving `72`.
4. Return `72` to the caller.
5. Store `72` in `result` and display it.

- Calling `multiply(8, 9);` alone calculates and returns the value but does not print it in a script.
- Storing a returned value is optional.

## 9. `return` vs `console.log()`

```js
function multiply(x, y) {
    console.log(x * y);
}

const result = multiply(3, 4);
console.log(result);
```

Output:

```text
12
undefined
```

- `12` is printed by the function body.
- `result` receives `undefined` because the function does not explicitly return a value.

| `console.log()` | `return` |
|---|---|
| Displays a value in the console | Sends a value to the caller |
| Does not terminate the function | Terminates the current function call |
| Does not make the enclosing function return the displayed value | Makes the value available for further calculations |

## 10. Return Terminates Execution

```js
function demo() {
    console.log("One");
    return;
    console.log("Two");
}

demo(); // One
```

- A bare `return;` exits the function and returns `undefined`.
- Statements after an unconditional return in the same block are unreachable.

```js
function demo() {
    return 10;
    return 20;
}

console.log(demo()); // 10
```

**Technical clarification:** A function can contain multiple return statements in different conditional branches. Only one is executed per invocation. A single return can also return an array or object containing multiple values.

## 11. Function Naming Conventions

- Use meaningful names describing the task performed.
- Prefer camelCase for ordinary function names.
- Use valid JavaScript identifiers and avoid reserved keywords.
- Examples: `calculateDiscount`, `changeColor`, `enableDarkMode`, `greetUser`.
- Avoid vague names when they do not communicate the purpose of the function.

## 12. Common Function Forms

The lecture introduces three common ways to define functions: function declarations, function expressions and arrow functions.

### Function declaration

```js
function greeting(name = "Guest") {
    console.log(name);
}

greeting("Dev"); // Dev
greeting();      // Guest
```

- Uses the `function` keyword followed by a function name.
- Called using the declared name.

### Function expression

```js
const greet = function(name = "Guest") {
    console.log(`Hello Expression Function ${name}`);
};

greet();        // Hello Expression Function Guest
greet("Manny"); // Hello Expression Function Manny
```

- A function expression creates a function value.
- The example assigns an anonymous function to a variable.
- Invoke it using the variable name.
- Function expressions can also be named (technical clarification).

### Arrow function

- Introduced in ES6 (ECMAScript 2015).
- Uses the arrow token `=>` instead of the `function` keyword.

```js
const greet = (name) => {
    console.log(`Hello Arrow Function ${name}`);
};

greet("Manny"); // Hello Arrow Function Manny
greet("Dev");   // Hello Arrow Function Dev
```

## 13. Arrow Functions — Explicit Return

```js
const add = (a, b) => {
    return a + b;
};

const result = add(9, 8);
console.log(result); // 17
console.log(add()); // NaN
```

- When the arrow function uses a block body `{}`, an explicit `return` is required to return the calculated value.
- With no arguments, `a` and `b` are `undefined`; their addition produces `NaN`.

## 14. Arrow Functions — Implicit Return

```js
const multiply = (a, b) => a * b;

console.log(multiply(7, 8)); // 56
const result = multiply(7, 8);
console.log(result); // 56
```

- An expression body without curly braces automatically returns the expression's value.
- The `return` keyword is not needed.
- Useful for short calculations and simple transformations.

```js
const multiply = (a, b) => { a * b; };
console.log(multiply(7, 8)); // undefined
```

- Adding curly braces creates a block body; the implicit return no longer applies.

## 15. Function Forms — Comparison

| Feature | Declaration | Expression | Arrow |
|---|---|---|---|
| Basic syntax | `function add(a,b) {}` | `const add = function(a,b) {};` | `const add = (a,b) => {};` |
| `function` keyword | Yes | Yes | No |
| Parameters and defaults | Supported | Supported | Supported |
| Explicit return | Supported | Supported | Supported |
| Implicit expression return | No | No | Yes |

**Technical clarification:** These are three common forms, not an exhaustive list of JavaScript function types. Arrow functions also differ from ordinary functions in their handling of `this`; that topic was not covered in this lecture.

## 16. Practical Application — Discount Calculator

- Input: original price and discount percentage.
- Discount amount = original price × discount percentage / 100.
- Final price = original price − discount amount.

```js
function calculateDiscount(price, discountPercent) {
    const discount = price * discountPercent / 100;
    const finalPrice = price - discount;
    return finalPrice;
}

console.log(calculateDiscount(1000, 10)); // 900
console.log(calculateDiscount(799, 20));  // 639.2
```

| Original price | Discount % | Discount amount | Final price |
|---:|---:|---:|---:|
| 1000 | 10 | 100 | 900 |
| 799 | 20 | 159.8 | 639.2 |

- The same function can calculate discounts for multiple products without repeating the formula.
- The returned value is the final payable price, not the discount amount.

## 17. Date Object and `getHours()`

```js
const hour = new Date().getHours();
console.log(hour);
```

- `new Date()` creates a Date object representing the current date and time.
- `getHours()` returns the local hour as an integer from `0` to `23`.
- Uses the 24-hour clock.
- Output depends on the current local time of the execution environment.

| Time | Hour value |
|---|---:|
| Midnight | 0 |
| 9 AM | 9 |
| Noon | 12 |
| 6 PM | 18 |
| 9:30 PM | 21 |

## 18. Practical Application — Time-Based Greeting

```js
function greetUser(name) {
    const hour = new Date().getHours();

    if (hour < 12) {
        return `Good Morning ${name}`;
    } else if (hour < 18) {
        return `Good Afternoon ${name}`;
    } else {
        return `Good Evening ${name}`;
    }
}

const result = greetUser("Manny");
console.log(result);
```

| Hour range | Greeting |
|---|---|
| 0–11 | Good Morning |
| 12–17 | Good Afternoon |
| 18–23 | Good Evening |

- The function obtains the current hour and evaluates conditions in order.
- The first matching branch returns the greeting and ends the invocation.
- Example output at 9 PM: `Good Evening Manny`.
- The greeting is recalculated whenever the function is called.
- **Technical clarification:** The lecture's spoken comparison and time boundaries were inconsistent. The example uses `hour < 18` for afternoon, with evening beginning at 18:00, matching its intended 24-hour ranges.

