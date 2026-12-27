# JavaScript Class 07 — Arrays and Objects

## 1. Arrays

- An array is an ordered collection of values stored in a single variable.
- Each value is called an element, item or entry.
- Arrays can contain strings, numbers, booleans, objects and other arrays.
- Indexing starts at `0`.
- Arrays are mutable: their elements can be changed after creation.

```js
const cars = ["BMW", "Honda", "Hyundai", "MG"];
console.log(cars[1]); // Honda
console.log(cars[9]); // undefined
cars[2] = "Creta";
console.log(cars); // ["BMW", "Honda", "Creta", "MG"]
```

| Element (original array) | Index |
|---|---:|
| BMW | 0 |
| Honda | 1 |
| Hyundai | 2 |
| MG | 3 |

### Creating arrays

```js
const fruits = ["Apple", "Mango", "Banana"];
const fruits2 = new Array("Apple", "Mango", "Banana");
const empty = [];
console.log(fruits2[1]); // Mango
```

- Array literal syntax `[]` is generally preferred.
- Technical clarification: `Array` is a built-in constructor, not a reserved keyword introduced in ES6. `new Array(3)` creates an array with three empty slots, not `[3]`.
- `const` prevents reassignment of the variable, but does not prevent modification of its array elements.

## 2. Array length

- `length` is a property, not a method; do not use parentheses.
- For a normal array without empty slots, it gives the total number of elements.
- Last index of a non-empty array = `length - 1`.

```js
const courses = ["Java", "JavaScript", "Python", "PHP"];
console.log(courses.length); // 4
console.log(courses[courses.length - 1]); // PHP
```

## 3. push() — Add at the end

- Appends one or more elements to the original array.
- Returns the updated array length.

```js
const courses = ["Java", "JavaScript", "Python", "PHP"];
const size = courses.push("JS");
console.log(courses); // ["Java", "JavaScript", "Python", "PHP", "JS"]
console.log(size); // 5
```

## 4. pop() — Remove from the end

- Removes the last element and returns that element.
- Returns `undefined` if the array is empty.

```js
const courses = ["Java", "JavaScript", "Python", "PHP"];
const removed = courses.pop();
console.log(removed); // PHP
console.log(courses); // ["Java", "JavaScript", "Python"]
```

## 5. unshift() — Add at the beginning

- Inserts one or more elements at index `0`.
- Existing elements shift towards higher indices.
- Returns the updated length.

```js
const courses = ["Java", "JavaScript", "Python"];
console.log(courses.unshift("React")); // 4
console.log(courses); // ["React", "Java", "JavaScript", "Python"]
```

## 6. shift() — Remove from the beginning

- Removes and returns the first element.
- Remaining elements shift towards index `0`.
- Returns `undefined` for an empty array.

```js
const courses = ["Java", "JavaScript", "Python"];
console.log(courses.shift()); // Java
console.log(courses); // ["JavaScript", "Python"]
```

| Method | Operation | Position | Return value |
|---|---|---|---|
| `push()` | Add | End | New length |
| `pop()` | Remove | End | Removed element |
| `unshift()` | Add | Beginning | New length |
| `shift()` | Remove | Beginning | Removed element |

All four modify the original array.

## 7. includes() — Check existence

- Checks whether an element exists in an array.
- Returns a Boolean (`true` or `false`).
- String comparisons are case-sensitive.
- Unlike string `includes()`, array `includes()` checks whole elements, not substrings.

```js
const courses = ["Java", "JavaScript", "Python"];
console.log(courses.includes("Java")); // true
console.log(courses.includes("java")); // false
console.log(courses.includes("Script")); // false
```

## 8. indexOf() — Find an index

- Returns the index of the first matching element.
- Returns `-1` if no match exists.
- Does not modify the array.

```js
const courses = ["Java", "JavaScript", "Python", "Python"];
console.log(courses.indexOf("Python")); // 2
console.log(courses.indexOf("React")); // -1
```

## 9. reverse() — Reverse order

- Reverses the original array in place.
- Returns the same modified array, not a separate copy.

```js
const courses = ["Java", "JavaScript", "Python", "PHP"];
courses.reverse();
console.log(courses); // ["PHP", "Python", "JavaScript", "Java"]
```

- Technical clarification: browser developer tools may display an array's later state when an earlier console entry is expanded. Use a snapshot such as `console.log(courses.slice())` before modification to compare states for arrays of primitive values.

## 10. sort() — Arrange elements

- Sorts the original array in place and returns that array.
- By default, elements are compared as strings in UTF-16 code unit order, not numerical order.

```js
const courses = ["Ruby", "Java", "Bootstrap", "Python"];
courses.sort();
console.log(courses); // ["Bootstrap", "Java", "Python", "Ruby"]
```

### Numeric sorting

```js
const nums = [100, 20, 5];
nums.sort();
console.log(nums); // [100, 20, 5]
nums.sort((a, b) => a - b);
console.log(nums); // [5, 20, 100]
```

- `(a, b) => a - b` is a comparison function for ascending numeric order.
- A negative result places `a` before `b`; a positive result places `b` before `a`; zero indicates equal ordering.
- The lecture introduced this syntax; detailed functions are reserved for a later class.

## 11. slice() — Extract a portion

**Syntax:** `array.slice(start, end)`

- `start`: inclusive starting index.
- `end`: exclusive ending index.
- Returns a new array containing the selected elements.
- Does not modify the original array.

```js
const courses = ["Java", "JavaScript", "Python", "PHP"];
console.log(courses.slice(1, 2)); // ["JavaScript"]
console.log(courses.slice(1, 3)); // ["JavaScript", "Python"]
console.log(courses); // ["Java", "JavaScript", "Python", "PHP"]
```

- Technical clarification: `slice()` makes a shallow copy. Nested objects remain shared references.

## 12. splice() — Remove, insert or replace elements

**Syntax:** `array.splice(start, deleteCount, item1, item2, ...)`

| Argument | Meaning |
|---|---|
| `start` | Index where modification begins |
| `deleteCount` | Number of elements to remove, including the starting element |
| `item1, item2, ...` | Optional new elements to insert |

- Modifies the original array.
- Returns a separate array containing only the removed elements.
- The second argument is a count, not an ending index.

### Removing elements

```js
const courses = ["Java", "JavaScript", "Python", "PHP"];
const removed = courses.splice(1, 2);
console.log(removed); // ["JavaScript", "Python"]
console.log(courses); // ["Java", "PHP"]
```

### Replacing elements

```js
const courses = ["Java", "JavaScript", "Python", "PHP"];
const removed = courses.splice(1, 1, "React", "Node.js");
console.log(removed); // ["JavaScript"]
console.log(courses); // ["Java", "React", "Node.js", "Python", "PHP"]
```

### Inserting without removing

```js
const courses = ["Java", "Python"];
courses.splice(1, 0, "JavaScript");
console.log(courses); // ["Java", "JavaScript", "Python"]
```

**Important:** Logging `courses.splice(...)` displays the removed elements. Log `courses` separately to see the updated array. This was the source of confusion during the lecture demonstration.

### slice() vs splice()

| Feature | `slice()` | `splice()` |
|---|---|---|
| Purpose | Extract | Remove, insert, replace |
| Second argument | Exclusive end index | Number to delete |
| Original array changes | No | Yes |
| Returns | Extracted portion | Removed elements |

## 13. concat() — Merge arrays

- Joins arrays into a new array.
- Does not modify the original arrays.

```js
const numbers = [1, 2, 3, 4, 5];
const names = ["Manny", "Aman", "Dev"];
const combined = numbers.concat(names);
console.log(combined); // [1, 2, 3, 4, 5, "Manny", "Aman", "Dev"]
```

## 14. Mutable vs non-mutating array operations

- Mutating operations change the original array.
- Non-mutating operations leave the original array unchanged.

| Mutating | Non-mutating |
|---|---|
| `push()`, `pop()` | `includes()`, `indexOf()` |
| `shift()`, `unshift()` | `slice()` |
| `reverse()`, `sort()` | `concat()` |
| `splice()` | Reading `length` |

## 15. Objects

- An object stores related data as key-value pairs (properties).
- Object literals use curly braces `{}`.
- A colon separates each key from its value; commas separate properties.
- Values can be strings, numbers, booleans, arrays or nested objects.

```js
const student = {
    studentName: "Aman",
    studentAge: 34,
    courses: ["HTML", "CSS", "JS"],
    address: {
        city: "Jaipur",
        pinCode: "302001"
    },
    hasId: false
};
```

*Illustrative name and PIN code used because the transcript does not clearly specify them.*

## 16. Accessing object properties

### Dot notation

```js
console.log(student.studentName); // Aman
console.log(student.studentAge); // 34
```

### Bracket notation

```js
console.log(student["studentAge"]); // 34
const key = "studentName";
console.log(student[key]); // Aman
```

- Dot notation is convenient for fixed, valid identifier names.
- Bracket notation accepts a string key or an expression that evaluates to a key.
- `student[user]` looks for a variable named `user`; if undeclared, it causes a `ReferenceError`.
- A missing property on an existing object normally returns `undefined`.

## 17. Accessing nested arrays and objects

```js
console.log(student.courses); // ["HTML", "CSS", "JS"]
console.log(student.courses[2]); // JS
console.log(student.address.city); // Jaipur
console.log(student.address.pinCode); // 302001
```

- Follow the data structure step by step: object property → array index or nested property.

## 18. Adding and updating object properties

```js
student["user"] = "web"; // Add a property
student.studentAge = 35; // Update a property
console.log(student.user); // web
console.log(student.studentAge); // 35
```

- Both dot and bracket notation can add or update properties.
- Objects are mutable, even when declared using `const`.

## 19. Object.keys() — Get property names

- Returns an array of the object's own enumerable string-keyed property names.
- Call it on the built-in `Object`, passing the object as an argument.

```js
const person = { name: "Aman", age: 34, city: "Jaipur" };
console.log(Object.keys(person)); // ["name", "age", "city"]
```

## 20. Object.values() — Get property values

- Returns an array of the corresponding property values.
- Does not recursively extract nested properties.

```js
const person = { name: "Aman", age: 34, city: "Jaipur" };
console.log(Object.values(person)); // ["Aman", 34, "Jaipur"]
```

- Technical clarification: `Object.keys()` and `Object.values()` are static methods of `Object`, not methods called directly on `person`. They are not the only available object methods.

## 21. Arrays vs objects

| Feature | Array | Object |
|---|---|---|
| Main purpose | Ordered collection | Named properties |
| Literal syntax | `[]` | `{}` |
| Typical access | `array[0]` | `object.key` or `object["key"]` |
| Mutable | Yes | Yes |

- Technical clarification: arrays are specialized JavaScript objects, not a separate primitive type.
- Advanced array methods (`forEach()`, `map()`, `reduce()`, `filter()`, `find()`, `some()`) were only introduced by name and will be covered after functions.
