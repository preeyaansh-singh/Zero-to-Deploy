# JavaScript Notes: Loops & Iteration

---

## 1. What is a Loop?
* A **loop** executes a block of code **repeatedly** as long as a specific condition remains `true`.
* Once the condition becomes `false`, the loop stops (terminates).
* **Why do we need loops?**
  * Printing numbers from 1 to 1,000 without writing 1,000 `console.log()` statements.
  * Processing thousands of products, student records, or dynamic data coming from an **API** (where you don't even know the exact length in advance).
* **Real-world analogy:** You have ₹2 to buy ₹1 chocolates one at a time.
  * Trip 1: Buy 1 chocolate (₹1 left -> continue).
  * Trip 2: Buy 1 chocolate (₹0 left -> stop!).
  * Trip 3: Condition is `false` (no money left), so you stop.

### Types of Loops in JavaScript
1. `for` loop
2. `while` loop
3. `do...while` loop
4. `for...of` loop *(for Arrays & Iterables)*
5. `for...in` loop *(for Objects)*

---

## 2. The `for` Loop
Best when you **know in advance** how many times you want the loop to run.

### Syntax
```javascript
for (initialization; condition; increment / decrement) {
  // Block of code to execute
}
```
* **Initialization:** Runs **once** at the very start (e.g., `let i = 1`).
* **Condition:** Checked **before** every iteration (e.g., `i <= 10`). If `false`, the loop ends.
* **Increment / Decrement:** Runs **after** each iteration finishes (e.g., `i++`, `i--`, `i += 2`).

### Step-by-Step Execution (Increment Example)
```javascript
for (let i = 1; i <= 2; i++) {
  console.log(i + " chocolate");
}
// Output:
// 1 chocolate
// 2 chocolate
```
1. `i = 1` -> Check `1 <= 2` (`true`) -> Print `"1 chocolate"` -> `i++` (now `i = 2`).
2. `i = 2` -> Check `2 <= 2` (`true`) -> Print `"2 chocolate"` -> `i++` (now `i = 3`).
3. `i = 3` -> Check `3 <= 2` (`false`) -> **Loop breaks!**

### Reverse Loop (Decrement Example)
```javascript
for (let i = 3; i >= 1; i--) {
  console.log(i);
}
// Output: 3, 2, 1
```

### Common `for` Loop Examples

* **Even numbers (2 to 20):**
  ```javascript
  for (let i = 2; i <= 20; i += 2) {
    console.log(i); // 2, 4, 6, ... 20
  }
  ```
* **Odd numbers (1 to 19):**
  ```javascript
  for (let i = 1; i <= 20; i += 2) {
    console.log(i); // 1, 3, 5, ... 19
  }
  ```
* **Multiplication Table:**
  ```javascript
  let n = 5;
  for (let i = 1; i <= 10; i++) {
    console.log(`${n} x ${i} = ${n * i}`);
  }
  ```

---

## 3. The `while` Loop
Best when you **don't know** the exact number of iterations beforehand and just want to keep looping while a condition holds `true`.

### Syntax
```javascript
let i = 1; // Initialization outside

while (i <= 10) { // Condition
  console.log(i);
  i++; // Increment/decrement inside (forgetting this causes an INFINITE LOOP!)
}
```
* **Warning:** Always update the counter inside the `while` block. If the condition never becomes `false`, your browser/program will freeze in an **infinite loop**.

---

## 4. The `do...while` Loop
Works like a `while` loop, except it checks the condition **at the end**.

### Syntax
```javascript
let i = 1;

do {
  console.log(i);
  i++;
} while (i <= 5);
```
* **Key difference:** A `do...while` loop is **guaranteed to run at least once**, even if the condition is `false` from the very beginning.

---

## 5. Loop Control: `break` vs. `continue`

| Statement | Purpose | Behavior |
| :--- | :--- | :--- |
| **`break`** | **Stop** the loop | Immediately exits the entire loop midway, even if the condition is still `true`. |
| **`continue`** | **Skip** an iteration | Skips the remaining code for the *current* turn and jumps straight to the next iteration. |

```javascript
// BREAK: Stops completely when i reaches 5
for (let i = 1; i <= 10; i++) {
  if (i === 5) break;
  console.log(i);
}
// Output: 1, 2, 3, 4

// CONTINUE: Skips ONLY 5, keeps running the rest
for (let i = 1; i <= 10; i++) {
  if (i === 5) continue;
  console.log(i);
}
// Output: 1, 2, 3, 4, 6, 7, 8, 9, 10
```

---

## 6. Looping Through Arrays & Objects

### A. Classic `for` Loop with Arrays
Use `array.length` as the boundary. Because array indexing starts at `0`, use `<` (strictly less than), **not** `<=`.
```javascript
const names = ["Aman", "Ankit", "Priya", "Mani"];

for (let i = 0; i < names.length; i++) {
  console.log(i, names[i]);
}
// Output:
// 0 Aman
// 1 Ankit
// 2 Priya
// 3 Mani
```
*(Using `i <= names.length` would try to read `names[4]`, which returns `undefined`.)*

### B. `for...of` Loop (For Arrays & Iterables)
Gives you the **values** directly without needing an index counter.
* Works on: **Arrays, Strings, Sets, Maps** *(does NOT work on plain Objects)*.
```javascript
const names = ["Aman", "Ankit", "Priya", "Mani"];

for (let value of names) {
  console.log(value);
}
// Output: Aman, Ankit, Priya, Mani
```

### C. `for...in` Loop (For Objects)
Gives you the **keys** (property names) of an object. You can then access each value using bracket notation `object[key]`.
```javascript
const student = {
  name: "Dev",
  age: 34,
  city: "Jaipur"
};

for (let key in student) {
  console.log(`${key}: ${student[key]}`);
}
// Output:
// name: Dev
// age: 34
// city: Jaipur
```

---

## 7. Quick Comparison Guide

| Loop | Best Used For | Gives You |
| :--- | :--- | :--- |
| **`for`** | Known iteration counts, index control, reverse loops | Index / Counter (`i`) |
| **`while`** | Running until a condition changes | Condition-based control |
| **`do...while`** | Must execute **at least once** before checking condition | Condition-based control |
| **`for...of`** | Arrays, strings, Sets, Maps | **Values** directly |
| **`for...in`** | Plain Objects | **Keys** (use `obj[key]` for values) |

---

## 8. Practical Logic & Pattern Examples

### Example 1: Pass / Fail Checker on Student Marks
```javascript
const marks = [80, 75, 67, 96, 60, 50, 23, 41, 21];

for (let i = 0; i < marks.length; i++) {
  if (marks[i] >= 33) {
    console.log(`${marks[i]} -> Pass`);
  } else {
    console.log(`${marks[i]} -> Fail`);
  }
}
```

### Example 2: Growing Star Triangle
```javascript
let str = "";

for (let i = 1; i <= 5; i++) {
  str += "* ";
  console.log(str);
}
// Output:
// *
// * *
// * * *
// * * * *
// * * * * *
```

### Example 3: Nested Loop — 5x5 Star Square
A **nested loop** is a loop inside another loop.
* The **outer loop (`i`)** controls the **rows**.
* The **inner loop (`j`)** controls the **columns (stars per row)**.
```javascript
let pattern = "";

for (let i = 1; i <= 5; i++) {      // Rows
  for (let j = 1; j <= 5; j++) {    // Columns
    pattern += "* ";
  }
  pattern += "\n"; // Line break after each row finishes
}

console.log(pattern);
// Output:
// * * * * *
// * * * * *
// * * * * *
// * * * * *
// * * * * *
```

---

## 9. Common Beginner Pitfalls
* **Off-by-one error:** Using `i <= arr.length` instead of `i < arr.length` causes an extra `undefined` output at the end.
* **Infinite loops:** Forgetting `i++` in a `while` loop or writing a condition that is always `true` (e.g., `for (let i = 1; i > 0; i++)`).
* **Mixing up `for...of` and `for...in`:** Remember **`of` = values (Arrays)** and **`in` = keys (Objects)**.