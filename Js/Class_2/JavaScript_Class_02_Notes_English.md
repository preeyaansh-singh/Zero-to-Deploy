# JavaScript — Class 02
## Variables, Scope, Naming Conventions and Introduction to Data Types

> Complete English study notes based on the supplied Hindi lecture transcript. Additional technical clarifications and practice examples are explicitly identified. Each error-producing example should be run separately.

## 1. Learning objectives

By the end of this class, you should be able to run JavaScript in a browser and Node.js, declare variables, distinguish declaration from reassignment, compare `var`, `let` and `const`, understand block scope, choose valid identifiers, classify data types, create strings and inspect values using `typeof`.

## 2. Revision of Class 01

JavaScript is a programming language used to add logic and interaction to websites. HTML provides structure, CSS provides presentation, and JavaScript provides behavior. JavaScript was created by Brendan Eich in 1995. Its early names were Mocha and LiveScript before JavaScript. ECMAScript is the standard that defines the language; ES6 (ECMAScript 2015) introduced important features including `let` and `const`.

JavaScript normally executes synchronous statements in sequence on a single main execution thread. Asynchronous operations allow a runtime to arrange work for later without blocking all subsequent statements.

**Technical clarification:** Single-threaded execution does not mean every JavaScript operation is synchronous. An uncaught runtime error stops the current execution path; a syntax error may prevent an entire script from starting. Browsers and Node.js also provide mechanisms for asynchronous work.

## 3. Running JavaScript in the browser

Create the following project structure:

```text
JS-Class/
  index.html
  hello.js
  js/
    index.js
    datatype.js
```

In `index.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>JavaScript Class 02</title>
</head>
<body>
  <script src="js/index.js"></script>
</body>
</html>
```

In `js/index.js`:

```javascript
console.log("Welcome guys, how are you?");
```

Open the HTML page in a browser, optionally using Live Server. Right-click and choose Inspect, then open the Console tab. The message appears in the developer console, not in the visible HTML page.

You can also type JavaScript expressions directly into the console:

```javascript
2 + 2             // 4
100 * 5           // 500
console.log("Skill Campus");
```

**Technical clarification:** Chrome and Edge use the V8 JavaScript engine. Other browsers can use different engines. The developer console is an interface for interacting with the runtime, not the engine itself.

## 4. Running JavaScript with Node.js

Node.js is a JavaScript runtime that allows JavaScript to run outside a browser. It is useful for server-side development, command-line tools and practicing JavaScript without creating HTML files.

Open the integrated terminal in VS Code using Terminal > New Terminal or `Ctrl + backtick`. The backtick key is usually below Escape. The instructor uses PowerShell; other available shells may include Command Prompt and Git Bash.

| Command | Purpose |
|---|---|
| `node -v` | Check installed Node.js version |
| `ls` | List directory contents in PowerShell or Bash |
| `cd js` | Enter the js directory |
| `cd ..` | Move to the parent directory |
| `node hello.js` | Execute hello.js |
| `node` | Start interactive Node.js REPL |
| `.exit` | Leave the Node.js REPL |

From the project root:

```powershell
node hello.js
cd js
node index.js
cd ..
```

Alternatively, run a nested file directly from the root:

```powershell
node js/index.js
```

Press Tab after typing part of a filename to use shell autocomplete where supported. This reduces spelling mistakes. If Node reports `MODULE_NOT_FOUND`, check the current directory and file path. In Windows Command Prompt, `dir` is the usual command for listing files.

## 5. Node.js REPL

REPL stands for **Read–Eval–Print Loop**. It reads your input, evaluates it, prints the result and waits for another input.

```text
> 2 + 2
4
> let age = 10
undefined
> age
10
> console.log(age)
10
undefined
> .exit
```

Start it by entering `node` in the terminal. Unlike running a saved file, the REPL lets you experiment interactively.

**Technical clarification:** The lecture briefly suggests that `console` requires a separate package in Node.js. In fact, `console.log()` is available globally in ordinary Node.js scripts and the REPL. The extra `undefined` shown after logging is the return value of `console.log()`, not an error.

## 6. What is a variable?

A variable is a named binding that lets a program store or access a value. The instructor compares it to a container or box: a box labeled documents contains documents, while a variable named `userName` can hold a user's name.

```javascript
let userName = "Dev";
console.log(userName); // Dev
```

Variables allow us to reuse information, give meaningful names to data and update information when needed. Compare:

```javascript
console.log("Welcome, Dev");
console.log("Dev is learning JavaScript");
```

With a variable:

```javascript
let studentName = "Dev";
console.log("Welcome, " + studentName);
console.log(studentName + " is learning JavaScript");
```

Changing the initial name now changes both messages. This avoids repeated hardcoded values.

Variables generally hold data during program execution. A database or file can persist information beyond that execution. **Clarification:** databases are not the only persistent storage option, and values can exist without being assigned to named variables.

## 7. Anatomy of a variable declaration

```javascript
let firstName = "Dev";
```

| Part | Meaning |
|---|---|
| `let` | Declaration keyword |
| `firstName` | Identifier or variable name |
| `=` | Assignment operator |
| `"Dev"` | Initial value (string literal) |
| `;` | Statement terminator |

Declaration introduces a binding. Initialization gives it its initial value. Assignment sets a value; reassignment updates an existing mutable binding.

```javascript
let score;       // declaration without explicit initializer
score = 10;      // assignment
score = 20;      // reassignment
console.log(score); // 20
```

Additional clarification: `let score;` initializes the binding to `undefined` when the declaration executes. A `const` declaration requires an initializer. Semicolons are often inserted automatically by JavaScript, but consistent explicit semicolons are useful for beginners.

## 8. Three declaration keywords

Before ES6, `var` was the ordinary variable declaration keyword. ES6 introduced `let` and `const`, giving developers block-scoped alternatives.

```javascript
var userName = "Manny";
let address = "Jaipur";
const age = 34;

console.log(userName); // Manny
console.log(address);  // Jaipur
console.log(age);      // 34
```

Text values require quotation marks or backticks. Numbers such as `34` do not. Declaring a variable alone does not automatically print it when a script runs. Use `console.log()` to inspect it.

## 9. Redeclaration

Redeclaration means declaring the same identifier again using a declaration keyword in the same scope.

### var — allowed in ordinary same-scope var declarations

```javascript
var userName = "Hello";
var userName = "Manny";
console.log(userName); // Manny
```

The second declaration includes a new initializer, so the existing binding receives the new value. This flexibility can cause accidental overwrites in large programs.

### let — not allowed in the same scope

```javascript
let address = "Jaipur";
let address = "Ajmer";
// SyntaxError: Identifier 'address' has already been declared
```

### const — not allowed in the same scope

```javascript
const age = 23;
const age = 45;
// SyntaxError: Identifier 'age' has already been declared
```

**Clarification:** Separate scopes may contain identifiers with the same name. The restriction is not a ban on using the same name anywhere in a project. A duplicate lexical declaration is a syntax error, so the script may not execute at all.

## 10. Reassignment

Reassignment means updating an existing variable without repeating its declaration keyword.

```javascript
var userName = "Manny";
userName = "Dev";
console.log(userName); // Dev
```

```javascript
let address = "Jaipur";
address = "Kota";
console.log(address); // Kota
```

Both `var` and `let` allow reassignment.

```javascript
const age = 56;
console.log(age); // 56
age = 45; // TypeError: Assignment to constant variable.
```

`const` prevents reassignment of the binding. Choose it when the binding should not be replaced.

**Additional technical clarification:** A constant binding does not make an object or array immutable. For example:

```javascript
const student = { name: "Dev" };
student.name = "Manny"; // allowed: modifies the object
console.log(student.name); // Manny
// student = { name: "Other" }; // TypeError: replaces the binding
```

Objects will be studied in detail later. For now, remember that `const` protects the binding, not necessarily every property of its value.

## 11. Redeclaration versus reassignment

```javascript
let city = "Jaipur";
city = "Kota";       // reassignment: valid
// let city = "Ajmer"; // redeclaration: invalid in this scope
```

A declaration creates a named binding. Redeclaration attempts to declare that name again. Reassignment changes what an existing mutable binding holds. These are different operations and should not be confused in interviews.

## 12. Scope and block scope

Scope determines where a variable can be accessed. A block is a group of statements enclosed by curly braces `{ }`. Blocks are used in constructs such as conditions and loops.

### var is not block-scoped

```javascript
{
  var userName = "Hello guys";
}
console.log(userName); // Hello guys
```

### let is block-scoped

```javascript
{
  let address = "Jaipur";
  console.log(address); // Jaipur
}
// console.log(address); // ReferenceError: address is not defined
```

### const is block-scoped

```javascript
{
  const age = 67;
  console.log(age); // 67
}
// console.log(age); // ReferenceError: age is not defined
```

**Additional clarification:** `var` is function-scoped when declared inside a function, not universally accessible. At the top level, its behavior depends on whether the code is a classic script, module or Node.js file. `let` and `const` can be accessed inside their declaring block and its nested scopes, subject to shadowing and initialization rules.

```javascript
let city = "Jaipur";
{
  let city = "Kota";
  console.log(city); // Kota
}
console.log(city); // Jaipur
```

This is called shadowing: the inner binding temporarily hides the outer binding. It is not an illegal same-scope redeclaration.

## 13. Comparison table — var vs let vs const

| Feature | var | let | const |
|---|---|---|---|
| Available before ES6 | Yes | No | No |
| Same-scope redeclaration | Yes, with var | No | No |
| Reassignment | Yes | Yes | No |
| Block-scoped | No | Yes | Yes |
| Initializer required | No | No | Yes |
| Typical modern use | Legacy code | Changing bindings | Bindings that do not change |

Modern practice: prefer `const` by default, use `let` when reassignment is necessary, and avoid `var` in new code unless there is a specific reason. Hoisting and the temporal dead zone are not taught in detail in this lecture; the instructor plans to revisit hoisting later.

```javascript
const courseName = "JavaScript";
let completedLessons = 1;
completedLessons = 2;
console.log(courseName, completedLessons);
```

## 14. Comments

Comments document code or temporarily disable statements. They are not executed as JavaScript statements.

```javascript
// This is a single-line comment.
let score = 10;
// console.log(score);
```

Additional syntax:

```javascript
/* This is a
   multi-line comment. */
```

VS Code commonly uses `Ctrl + /` to toggle line comments. The instructor comments out previous examples to isolate each experiment. The `clg` shortcut mentioned in the lecture may depend on installed snippets or editor configuration; the actual JavaScript syntax is `console.log()`.

## 15. Variable naming conventions

Identifiers are names used for variables and other program entities. Choose meaningful names that explain the purpose of a value.

### camelCase

The first word begins with a lowercase letter, and each following word begins with an uppercase letter.

```javascript
let userName = "Dev";
let lastName = "Sharma";
let productData = "Sportswear";
```

### snake_case

Words are separated using underscores. This is valid JavaScript, although camelCase is conventional for ordinary JavaScript variables.

```javascript
let first_name = "Dev";
let last_name = "Sharma";
```

### Naming rules

- Names cannot begin with a digit, but digits can appear later.
- Spaces and hyphens are not allowed inside an ordinary identifier.
- Reserved keywords such as `let` and `const` cannot be used as variable names.
- JavaScript is case-sensitive.
- Letters, underscores and dollar signs can begin identifiers; JavaScript also supports many Unicode letters.

| Identifier | Valid? | Reason |
|---|---|---|
| `userName` | Yes | camelCase |
| `first_name` | Yes | underscore allowed |
| `name78` | Yes | digit after first character |
| `78name` | No | starts with digit |
| `first name` | No | contains space |
| `first-name` | No | hyphen is an operator |
| `$user` | Yes | dollar sign allowed |
| `_user` | Yes | underscore allowed |
| `const` | No | reserved keyword |

**Technical correction:** The instructor says dollar-prefixed identifiers are invalid. JavaScript actually permits `$` in identifiers, including at the beginning. They may be avoided as a style preference, but they are legal.

## 16. Case sensitivity

```javascript
let name = "Dev";
let Name = "Manny";
console.log(name); // Dev
console.log(Name); // Manny
```

`name` and `Name` are distinct identifiers. Similarly, `console.log()` works, but `Console.log()` is not the same identifier. Keep capitalization consistent to avoid reference errors.

## 17. Introduction to data types

A data type describes the kind of value being represented. For example, a name is a string, an age is a number and a login status can be a boolean.

JavaScript is dynamically typed: values have types, and a mutable variable can hold values of different types over time. This is additional context for the lecture's explanation.

```javascript
let value = 25;
console.log(typeof value); // number
value = "Twenty-five";
console.log(typeof value); // string
```

The lecture groups values into primitive and non-primitive categories.

## 18. Primitive data types

Primitive values are the basic, immutable values of JavaScript. There are seven primitive types. The following table introduces them for orientation; only strings are explored in detail in this lecture.

| Type | Example | Meaning |
|---|---|---|
| String | `"Hello"` | Text |
| Number | `42`, `3.14` | Numeric values |
| Boolean | `true`, `false` | Logical values |
| Undefined | `undefined` | Absence of an assigned meaningful value |
| Null | `null` | Intentional absence of a value |
| Symbol | `Symbol("id")` | Unique symbol value |
| BigInt | `123n` | Arbitrary-precision integer |

The instructor describes primitives as storing the actual value directly. This is a useful beginner model, not a guarantee about physical memory layout. JavaScript specifies value behavior, while engines decide how to represent values internally.

## 19. Non-primitive data types

Objects are non-primitive values. Arrays, functions, Date objects, Map and Set are also object-based values. The instructor introduces objects and arrays as the main examples, leaving their detailed study for later.

```javascript
const student = { name: "Dev", age: 18 };
const subjects = ["HTML", "CSS", "JavaScript"];
```

Objects represent collections of properties; arrays represent ordered collections. The lecture describes non-primitives as reference data types. Additional illustration:

```javascript
let a = 10;
let b = a;
b = 20;
console.log(a); // 10

const first = { score: 10 };
const second = first;
second.score = 20;
console.log(first.score); // 20
```

The primitive assignment copies a value. The object assignment copies a reference to the same object, so mutation through either binding is visible through the other. This is not a claim that JavaScript exposes raw memory addresses.

## 20. Strings in detail

A string is a sequence of text characters. It can contain letters, digits, spaces, punctuation or even no characters at all. JavaScript has no separate character primitive type; a single character is also a string.

Create a file called `datatype.js` and update the HTML script source to `js/datatype.js`, or run it with `node js/datatype.js` from the project root.

### Three ways to write strings

```javascript
let userName = "Manny";      // double quotes
let city = 'Jaipur';         // single quotes
let course = `JavaScript`;   // backticks

console.log(userName); // Manny
console.log(city);     // Jaipur
console.log(course);   // JavaScript
```

All three produce string values. Opening and closing delimiters must match. Backticks are typically located below Escape on a keyboard.

```javascript
let text = "34";
let number = 34;
console.log(typeof text);   // string
console.log(typeof number); // number
```

Quotation marks determine whether a literal such as 34 is text or a number.

```javascript
// let city = Jaipur; // ReferenceError if Jaipur is not declared
let city = "Jaipur";
```

Without quotes, JavaScript treats `Jaipur` as an identifier rather than literal text.

### Additional string knowledge

Use the other quotation style or escape a quote when text contains quotation marks:

```javascript
const message = "I'm learning JavaScript";
const quote = 'He said "Hello"';
const escaped = 'I\'m learning JavaScript';
```

Backtick strings are called template literals and support interpolation and multiline text:

```javascript
const studentName = "Dev";
console.log(`Welcome, ${studentName}!`); // Welcome, Dev!
```

Template interpolation is an extension beyond the instructor's basic demonstration. String methods and advanced string manipulation are not covered in this class.

## 21. The typeof operator

`typeof` returns a string describing the type of its operand. It is an operator, not a required function call.

```javascript
let userName = "Manny";
let city = 'Jaipur';
let course = `JavaScript`;
console.log(typeof userName); // string
console.log(typeof city);     // string
console.log(typeof course);   // string
```

Both `typeof value` and `typeof(value)` work; parentheses simply group the expression.

### Reference table (additional preview)

| Expression | Result |
|---|---|
| `typeof "Hello"` | `"string"` |
| `typeof 42` | `"number"` |
| `typeof true` | `"boolean"` |
| `typeof undefined` | `"undefined"` |
| `typeof null` | `"object"` |
| `typeof Symbol("id")` | `"symbol"` |
| `typeof 123n` | `"bigint"` |
| `typeof {}` | `"object"` |
| `typeof []` | `"object"` |
| `typeof function () {}` | `"function"` |

Important: `null` is primitive despite the historical `typeof null` result. Arrays are objects; use `Array.isArray(value)` to distinguish them from other objects. Functions are callable objects, although `typeof` reports `"function"`.

## 22. String concatenation using +

Concatenation means joining text values together. The instructor combines each variable with its type using `+`.

```javascript
let userName = "Manny";
console.log(userName + typeof userName); // Mannystring
console.log(userName + " " + typeof userName); // Manny string
console.log(userName + " | Type: " + typeof userName);
// Manny | Type: string
```

Spaces are not automatically inserted by concatenation. Add them explicitly inside a string literal.

```javascript
let city = "Jaipur";
let course = "JavaScript";
console.log(city + " | Type: " + typeof city);
console.log(course + " | Type: " + typeof course);
```

Additional alternatives:

```javascript
console.log(city, "Type:", typeof city);
console.log(`${city} | Type: ${typeof city}`);
```

The `+` operator also performs numeric addition when both operands are numbers. If one operand is a string in ordinary examples, it can perform string concatenation instead.

```javascript
console.log(10 + 20);   // 30
console.log("10" + 20); // 1020
```

## 23. Common errors and debugging

| Error | Example | Solution |
|---|---|---|
| SyntaxError | `let x = 1; let x = 2;` | Declare once, then reassign |
| SyntaxError | `const x;` | Supply an initializer |
| TypeError | `const x = 1; x = 2;` | Use let if reassignment is needed |
| ReferenceError | Accessing a block-scoped name outside its block | Move the access into the appropriate scope |
| ReferenceError | `let city = Jaipur;` | Quote text literals |
| MODULE_NOT_FOUND | Running a nonexistent file path | Check filename and working directory |
| No output | Declaring a variable without logging | Add console.log |

A syntax error means the code violates language grammar or an early-error rule. It does not mean a learner is incapable of programming. Read the error message, locate the line, identify the rule and correct one issue at a time. Error wording may vary across engines.

## 24. Complete class practice program

Save as `class02.js` and run `node class02.js`.

```javascript
const courseName = "JavaScript Fundamentals";
let studentName = "Dev";
let city = 'Jaipur';
let completedLessons = 1;
const batchName = `Web Development`;

studentName = "Manny";
completedLessons = 2;

console.log("Course: " + courseName);
console.log("Student: " + studentName);
console.log("City: " + city);
console.log("Batch: " + batchName);
console.log("Completed lessons: " + completedLessons);
console.log("Name type: " + typeof studentName);
console.log("Lessons type: " + typeof completedLessons);

{
  let localMessage = "Inside the block";
  console.log(localMessage);
}
```

Expected output:

```text
Course: JavaScript Fundamentals
Student: Manny
City: Jaipur
Batch: Web Development
Completed lessons: 2
Name type: string
Lessons type: number
Inside the block
```

## 25. Practical exercises

1. Create three variables using `var`, `let` and `const`, and print their values.
2. Store a first name, last name and age; print a readable introduction.
3. Redeclare a `var` variable with a different initializer. Predict the output.
4. Try redeclaring a `let` variable in a separate test file. Identify the error.
5. Create a `let` variable named `score` and update it twice.
6. Create a `const` variable and attempt to reassign it. Explain the error.
7. Declare `var`, `let` and `const` inside separate blocks and test access outside each block.
8. Create `name` and `Name` with different values and print both.
9. Create three strings using the three delimiter styles and check their types.
10. Compare `typeof 100` and `typeof "100"`.
11. Print a product name and its type on one line using concatenation.
12. Build a student profile using meaningful camelCase identifiers and choose `const` or `let` appropriately.

## 26. Output prediction practice

Run each example independently after predicting its result.

```javascript
// A
var x = 5;
var x = 10;
console.log(x);
```

```javascript
// B
let x = 5;
x = 10;
console.log(x);
```

```javascript
// C
const x = 5;
x = 10;
console.log(x);
```

```javascript
// D
{
  let x = 5;
}
console.log(x);
```

```javascript
// E
console.log(typeof "false");
console.log(typeof false);
```

```javascript
// F
let name = "Dev";
let Name = "Manny";
console.log(name + " " + Name);
```

Answers: A: `10`; B: `10`; C: TypeError before the log; D: ReferenceError; E: `string`, then `boolean`; F: `Dev Manny`.

## 27. Interview and self-test questions

1. What is a variable? — A named binding used to access a value.
2. Why use variables? — To reuse, name and manage data.
3. What are the three declaration keywords? — `var`, `let`, `const`.
4. When were let and const introduced? — ES6, 2015.
5. What is declaration? — Introducing a binding.
6. What is initialization? — Giving a binding its initial value.
7. What is redeclaration? — Declaring the same name again in a scope.
8. What is reassignment? — Updating an existing binding.
9. Can var be redeclared? — Yes, in ordinary same-scope var declarations.
10. Can let be reassigned? — Yes.
11. Can const be reassigned? — No.
12. What is scope? — The region where a binding is accessible.
13. Which declarations are block-scoped? — `let` and `const`.
14. Why prefer const? — It prevents accidental binding reassignment.
15. What is camelCase? — Lowercase first word, capitalized subsequent words.
16. Is JavaScript case-sensitive? — Yes.
17. Can a variable name begin with a digit? — No.
18. How many primitive types exist? — Seven.
19. What are the three ways to write strings? — Single quotes, double quotes, backticks.
20. What does typeof return? — A string describing the operand's type.
21. What is concatenation? — Joining strings together.
22. What is REPL? — Read–Eval–Print Loop.
23. What does cd .. do? — Moves to the parent directory.
24. Why is typeof null unusual? — It returns `"object"` for historical reasons, although null is primitive.

## 28. Quick revision cheat sheet

```javascript
var oldStyle = "Legacy";
let changeable = 10;
const fixed = "JavaScript";
changeable = 20;

const doubleQuoted = "Hello";
const singleQuoted = 'Hello';
const backtickQuoted = `Hello`;

console.log(typeof fixed); // string
console.log(typeof changeable); // number
console.log(fixed + " | Type: " + typeof fixed);
```

Remember: `var` allows redeclaration and reassignment; `let` allows reassignment but not same-scope redeclaration; `const` allows neither. Both `let` and `const` are block-scoped. Use meaningful camelCase names, quote text, and log values to inspect them.

## 29. Attendance and next class

According to the instructor:

- Attendance point 1: **JS Variables**
- Attendance point 2: **Data Type**
- Students joining from the JavaScript portion should inform the course organizers regarding certificate eligibility; the instructor mentions attendance above 80% for that arrangement.

Next class: remaining primitive and non-primitive data types and operators. Hoisting, functions, objects and other advanced concepts will receive separate treatment later. These notes omit unrelated classroom discussion and retain the programming instruction, with supplemental clarifications labeled above.
