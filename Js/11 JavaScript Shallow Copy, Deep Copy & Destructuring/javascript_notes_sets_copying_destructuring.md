# JavaScript Notes: Sets, Copying (Shallow vs. Deep), & Destructuring

---

## 1. JavaScript Sets (`Set`)

### What is a Set?
* A **Set** is a built-in JavaScript object (collection) that **only stores unique values**.
* **No duplicates allowed:** If you try to add a value that already exists, the Set automatically ignores it.
* **Real-world analogies:**
  * **Instagram followers:** The same user ID cannot follow you twice.
  * **Email accounts:** You cannot register two separate accounts using the exact same email address.
* **Order & Type:** Sets preserve insertion order and can store any data type (numbers, strings, objects, etc.).

### Creating a Set
Use the `new Set()` constructor. You can create an empty set or pass an iterable (like an array) into it.

```javascript
// Empty Set
const emptySet = new Set();

// Set initialized with an array (duplicates are automatically removed)
const nums = new Set([10, 20, 30, 10, 20, 30]);
console.log(nums); // Output: Set(3) { 10, 20, 30 }
```

### Essential Set Methods & Properties

| Method / Property | Description | Example |
| :--- | :--- | :--- |
| **`.add(value)`** | Adds a new unique value to the Set. Returns the Set itself (so you can chain calls). | `nums.add(40);` |
| **`.size`** | **Property** (no parentheses!) that returns the total number of unique elements. | `nums.size` // `3` |
| **`.has(value)`** | Checks if a value exists in the Set. Returns `true` or `false`. | `nums.has(10);` // `true` |
| **`.delete(value)`** | Removes a specific value from the Set. Returns `true` if deleted, `false` if not found. | `nums.delete(20);` |
| **`.clear()`** | Removes **all** elements from the Set, leaving it empty (`size === 0`). | `nums.clear();` |

```javascript
const mySet = new Set();

mySet.add(10);
mySet.add(20);
mySet.add(20); // Ignored (duplicate)

console.log(mySet.size);    // 2
console.log(mySet.has(10)); // true
console.log(mySet.has(99)); // false

mySet.delete(20);           // Removes 20
console.log(mySet);         // Set(1) { 10 }

mySet.clear();              // Empties the set
console.log(mySet.size);    // 0
```

### Most Common Use Case: Removing Duplicates from an Array
Combine `new Set()` with the **spread operator (`...`)** to unpack the Set back into a clean array.

```javascript
const rawNumbers = [1, 2, 3, 4, 5, 1, 2, 3, 4, 5, 6];

// 1. Convert array to Set (removes duplicates)
// 2. Spread (...) the Set back into a new Array
const uniqueArray = [...new Set(rawNumbers)];

console.log(uniqueArray); // Output: [1, 2, 3, 4, 5, 6]
```
*(Alternative: `Array.from(new Set(rawNumbers))` does the exact same thing.)*

---

## 2. Copying Data: Reference vs. Shallow Copy vs. Deep Copy

### Primitive vs. Non-Primitive Data Types
Understanding how JavaScript stores data in memory is essential before copying anything:

* **Primitives** (`number`, `string`, `boolean`, `null`, `undefined`, `bigint`, `symbol`):
  * **Copied by VALUE.** Each variable gets its own completely independent copy stored in **Stack** memory.
  * Changing the copy does **not** affect the original.
* **Non-Primitives / Objects** (`object`, `array`, `function`):
  * **Copied by REFERENCE.** The actual data lives in **Heap** memory, and the variable only stores the memory address (pointer) to that data.

```javascript
// PRIMITIVE (Copied by Value)
let a = 10;
let b = a;   // Copies the value 10
b = 20;      // Only changes b
console.log(a, b); // Output: 10, 20 (a is untouched)

// NON-PRIMITIVE (Reference Assignment - NOT a real copy!)
let user1 = { name: "Dev" };
let user2 = user1; // Both point to the SAME object in memory!
user1.name = "Rahul";

console.log(user1.name); // "Rahul"
console.log(user2.name); // "Rahul" (user2 changed too!)
```
* **Analogy:** Assigning `user2 = user1` is like giving a second person a **key to the same house**. If they paint the house orange, it changes for everyone living there. To make a real copy, you need to build a *new* house.

---

### A. Shallow Copy
A **Shallow Copy** creates a brand-new outer object/array, copying all **top-level** properties.
* **Limitation:** It **fails on nested objects/arrays**. Nested structures are still copied by reference!

#### Method 1: Spread Operator (`...`) *(Modern & Preferred)*
```javascript
const user1 = { name: "Dev", age: 45, userId: 101 };
const user2 = { ...user1 }; // Shallow copy

user1.name = "Aman";
console.log(user1.name); // "Aman"
console.log(user2.name); // "Dev" (Independent!)
```

#### Method 2: `Object.assign()` *(Older Method)*
```javascript
const user1 = { name: "Dev", age: 45, userId: 101 };
const user2 = Object.assign({}, user1); // Copies user1 into a new empty {}

user2.userId = 999;
console.log(user1.userId); // 101
console.log(user2.userId); // 999
```

#### Where Shallow Copy Fails (Nested Objects)
```javascript
const user1 = {
  name: "Dev",
  address: { city: "Jaipur", pincode: 9999 } // Nested object
};

const user2 = { ...user1 };
user2.address.city = "Kota"; // Mutates the nested reference!

console.log(user1.address.city); // "Kota" (BUG: user1 also changed!)
console.log(user2.address.city); // "Kota"
```

---

### B. Deep Copy
A **Deep Copy** recursively duplicates the entire object, including **all nested objects and arrays**. No references are shared anywhere.

#### Method 1: `structuredClone()` *(Modern Built-in Standard)*
The cleanest, safest modern way to deep copy objects and arrays.
```javascript
const user1 = {
  name: "Dev",
  address: { city: "Jaipur", pincode: 9999 }
};

const user2 = structuredClone(user1);
user2.address.city = "Ajmer";

console.log(user1.address.city); // "Jaipur" (Safe!)
console.log(user2.address.city); // "Ajmer"
```
*(Note: `structuredClone()` handles nested objects, arrays, Dates, Maps, and Sets, though it cannot clone functions.)*

#### Method 2: `JSON.parse(JSON.stringify())` *(Classic Method)*
Converts the object into a JSON string, then parses that string back into a brand-new object.
```javascript
const user1 = {
  name: "Dev",
  address: { city: "Jaipur", pincode: 9999 }
};

const user2 = JSON.parse(JSON.stringify(user1));
user1.address.pincode = 1234;

console.log(user1.address.pincode); // 1234
console.log(user2.address.pincode); // 9999 (Safe!)
```
* **Limitations of the JSON trick:** It silently drops functions, `undefined` values, and Symbols, and converts `Date` objects into plain strings.

---

### Quick Summary: Copying Comparison

| Approach | Top-level Properties | Nested Objects / Arrays | Syntax |
| :--- | :--- | :--- | :--- |
| **Reference (`=`)** | Shared | Shared | `const copy = original` |
| **Shallow Copy** | Independent | **Shared** | `{ ...obj }` or `Object.assign({}, obj)` |
| **Deep Copy** | Independent | **Independent** | `structuredClone(obj)` or `JSON.parse(JSON.stringify(obj))` |

*(Note: The exact same rules apply to **Arrays**: `[...arr]` creates a shallow copy; `structuredClone(arr)` creates a deep copy.)*

---

## 3. Destructuring (ES6)

### What is Destructuring?
Introduced in **ES6**, destructuring is a clean shorthand syntax that lets you **"unpack"** values from objects or arrays directly into separate variables.

### A. Object Destructuring
Instead of repeatedly writing `user.name` and `user.age`, extract them in one line using `{ }`.

```javascript
const user = {
  name: "Dev",
  age: 56,
  address: {
    city: "Jaipur",
    pincode: 302001
  }
};

// Old way
const oldName = user.name;
const oldAge = user.age;

// Modern way (Destructuring)
const { name, age } = user;
console.log(name, age); // "Dev", 56
```

#### Renaming Variables While Destructuring
Use a colon `:` to assign a property to a different variable name.
```javascript
const { name: fullName } = user;
console.log(fullName); // "Dev"
// Note: `name` is NOT defined here; only `fullName` is.
```

#### Nested Object Destructuring
You can unpack nested objects directly using the same `{ }` pattern.
```javascript
const { address: { city, pincode } } = user;
console.log(city, pincode); // "Jaipur", 302001
```

#### Default Values (Bonus)
Provide a fallback value in case the property is `undefined`.
```javascript
const { role = "Student" } = user;
console.log(role); // "Student"
```

---

### B. Array Destructuring
Extract values from an array by position (index) using `[ ]`. Unlike object destructuring, **you can choose any variable names**.

```javascript
const colors = ["red", "green", "orange"];

// Old way
const c1 = colors[0];
const c2 = colors[1];

// Modern way (Array Destructuring)
const [red, green, orange] = colors;
console.log(red, green, orange); // "red", "green", "orange"
```

#### Skipping Elements (Bonus)
Leave a blank space between commas to skip items you don't need.
```javascript
const [firstColor, , thirdColor] = colors;
console.log(firstColor, thirdColor); // "red", "orange"
```

#### Swapping Two Variables (Classic Interview Question)
Array destructuring lets you swap two variables cleanly without a temporary third variable.

```javascript
let a = 10;
let b = 20; // Always include a semicolon before a line starting with `[`!

[a, b] = [b, a];

console.log(a, b); // Output: 20, 10
```

> **Important Semicolon Trap:** In JavaScript, if a line ends without a semicolon and the *very next* line starts with `[` (like `[a, b] = [b, a]`), JavaScript misreads them as a single statement (array indexing) and throws an error. Always terminate the previous statement with `;` before starting a destructuring swap!