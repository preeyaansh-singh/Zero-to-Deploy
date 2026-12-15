# JavaScript — Class 03
## Data Types, Arrays, Objects and Arithmetic Operators

> English study notes reconstructed from the supplied Hindi lecture transcript. Examples follow the lecture wherever possible. Technical clarifications and additional practice are explicitly identified.

## 1. Learning objectives

By the end of this class, you should be able to identify all seven primitive types, create arrays and objects, retrieve their values, perform arithmetic, predict basic type coercion and explain `NaN`.

## 2. Revision of Class 02

A variable is a named binding used to hold a value during program execution. JavaScript is dynamically typed: a variable can hold values of different types over time, provided reassignment is permitted.

| Feature | var | let | const |
|---|---|---|---|
| Redeclaration in same scope | Generally allowed with var | No | No |
| Reassignment | Yes | Yes | No |
| Scope | Function or global | Block | Block |
| Initializer required | No | No | Yes |

```js
let username = "Aman";
console.log(username); // Aman
username = 45;
console.log(typeof username); // number
```

Use `const` when the binding does not need reassignment and `let` when it does. `const` does not make an object immutable.

To run examples, save a JavaScript file such as `datatype.js`, link it to an HTML page with `<script src="datatype.js"></script>` and inspect the browser console, or run `node datatype.js` in a terminal with Node.js installed.

## 3. What is a data type?

A data type describes the kind of value a program is working with. It determines which operations make sense and how JavaScript interprets the value.

```js
console.log(typeof 45); // number
console.log(typeof "45"); // string
```

Although both values look similar when printed, the first represents a number and the second represents text.

### Classification

| Primitive types | Non-primitive values |
|---|---|
| String | Objects |
| Number | Arrays |
| Boolean | Functions |
| Undefined | |
| Null | |
| Symbol | |
| BigInt | |

**Technical clarification:** ECMAScript defines seven primitive types and the Object type. Arrays and functions are specialized objects, not separate fundamental language types. Functions are mentioned in the lecture but not taught in detail.

## 4. String — recap

A string represents textual data, such as a name, city or course. Strings may be written using single quotes, double quotes or backticks.

```js
let username = "Aman";
let city = 'Jaipur';
let course = `JavaScript`;
console.log(typeof username); // string
console.log(typeof city); // string
console.log(typeof course); // string
```

Quotes are delimiters, not part of the stored text. A numeric-looking value enclosed in quotes is still a string.

```js
console.log(typeof "100"); // string
console.log(typeof 100); // number
```

Additional knowledge: backticks create template literals, which also support interpolation such as `Hello ${username}`. Detailed string methods are for later lessons.

## 5. Number

The Number type represents ordinary numeric values, including integers and decimals. Unlike languages such as Java, JavaScript does not require separate `int` and `float` declarations for these values.

```js
let age = 45;
let price = 99.99;
console.log(age); // 45
console.log(price); // 99.99
console.log(typeof age); // number
console.log(typeof price); // number
```

Numbers are written without quotation marks. Console syntax highlighting may help distinguish types, but use `typeof` rather than relying on colors.

**Additional technical knowledge:** Number uses IEEE 754 double-precision floating-point representation. Some decimal calculations are approximate, and integers above `Number.MAX_SAFE_INTEGER` (9007199254740991) may lose precision.

```js
console.log(0.1 + 0.2); // 0.30000000000000004
```

## 6. Boolean

A Boolean represents one of two logical values: `true` or `false`. It is useful for recording whether a condition or state is active.

```js
let isLoggedIn = true;
console.log(isLoggedIn); // true
console.log(typeof isLoggedIn); // boolean
isLoggedIn = false;
console.log(isLoggedIn); // false
```

Real-world uses include whether a user is logged in, a product is available, or a payment is complete.

```js
console.log(typeof false); // boolean
console.log(typeof "false"); // string
```

Do not put Boolean literals inside quotation marks unless you intend to store text. JavaScript is case-sensitive: `True` is not the Boolean literal `true`.

## 7. Undefined

`undefined` is a primitive value commonly indicating that a value has not been assigned or is absent.

```js
let username;
console.log(username); // undefined
console.log(typeof username); // undefined
username = "Aman";
console.log(username); // Aman
console.log(typeof username); // string
```

The declaration creates a binding. Once the declaration executes, its initial value is undefined. Assigning a string later changes the value and its type.

Another example from the lecture is reading an array index that does not exist.

```js
let fruits = ["Apple", "Mango"];
console.log(fruits[5]); // undefined
```

**Technical clarification:** An undeclared identifier is different from a declared variable with an undefined value. Reading an undeclared identifier normally throws a ReferenceError. Developers can explicitly assign `undefined`, although it is often produced automatically. Undefined is not itself an error.

## 8. Null

`null` is a primitive value representing an intentional absence of a value. Imagine an empty box reserved for an item that may be placed in it later.

```js
let user = null;
console.log(user); // null
user = "Aman";
console.log(user); // Aman
```

A practical use is storing the currently selected user before anyone has been selected.

### The unusual typeof result

```js
console.log(typeof null); // object
```

This is a historical JavaScript quirk retained for backward compatibility. Early implementations used type tags, and null was incorrectly classified by the typeof mechanism. It does not mean null is actually an object or that every modern engine stores null and objects using identical binary representations.

To check for null explicitly:

```js
let user = null;
console.log(user === null); // true
```

The strict equality operator is previewed here; its detailed rules come later.

## 9. Undefined vs Null

| Feature | undefined | null |
|---|---|---|
| Meaning | Value absent or not assigned | Intentional absence |
| Typical origin | JavaScript supplies it automatically | Developer explicitly assigns it |
| typeof result | "undefined" | "object" (historical quirk) |
| Primitive? | Yes | Yes |
| Can be replaced later in let binding? | Yes | Yes |

```js
let first;
let second = null;
console.log(first); // undefined
console.log(second); // null
console.log(first === second); // false
```

Neither is the same as zero, false or an empty string. Null is not required before assigning a future value; use it when intentional absence is meaningful.

## 10. Symbol

A Symbol is a primitive value commonly used to create unique identifiers, especially unique object property keys.

```js
let id1 = Symbol("Hello");
let id2 = Symbol("Hello");
console.log(id1 === id2); // false
console.log(typeof id1); // symbol
```

Each ordinary call to `Symbol()` creates a new symbol. The text inside the parentheses is an optional description, not the symbol's identity. Two symbols with the same description are still distinct.

```js
let id3 = id1;
console.log(id3 === id1); // true
```

Additional clarification: copying an existing symbol preserves its identity. `Symbol.for()` can retrieve a shared symbol from a registry; the lecture's uniqueness rule concerns ordinary `Symbol()` calls.

## 11. BigInt

BigInt represents integers of arbitrary precision, subject to available memory. It is useful when exact integers exceed the safe integer range of Number.

Append a lowercase `n` to an integer literal:

```js
let num = 123456789012345678901234567890n;
console.log(num); // 123456789012345678901234567890n
console.log(typeof num); // bigint
```

The official type name is BigInt and the typeof result is lowercase `bigint`, not `big integer`.

Additional knowledge:

```js
console.log(9007199254740992n + 1n); // 9007199254740993n
console.log(5n / 2n); // 2n
```

BigInt cannot represent fractional values. Arithmetic generally cannot mix Number and BigInt directly (`5n + 2` throws TypeError). Use BigInt when exact large integers are required, not simply for any large decimal value.

## 12. Primitive copying and object references

The instructor introduces the idea that copying a primitive does not affect its original value. Detailed memory behavior is reserved for later.

```js
let original = 10;
let copy = original;
copy = 20;
console.log(original); // 10
console.log(copy); // 20
```

Additional clarification: primitives are immutable values. Object assignment copies a reference value, allowing two bindings to refer to the same object.

```js
let first = [10, 20];
let second = first;
second[0] = 99;
console.log(first[0]); // 99
```

JavaScript's language specification does not guarantee that every primitive lives on a stack or every object lives on a heap. Treat stack/heap diagrams as simplified implementation models.

## 13. Arrays

An array is an ordered collection of values stored together. Instead of creating a separate variable for every fruit, use one array.

```js
let fruits = ["Apple", "Mango", "Banana"];
console.log(fruits); // ["Apple", "Mango", "Banana"]
```

Syntax: square brackets enclose elements, and commas separate them. JavaScript arrays can contain mixed types.

```js
let fruits = ["Apple", "Mango", "Banana", 67, 56, true];
```

### Zero-based indexing

An index is the numerical position of an element. The first element is at index 0, not 1.

| Index | Value |
|---:|---|
| 0 | Apple |
| 1 | Mango |
| 2 | Banana |
| 3 | 67 |
| 4 | 56 |
| 5 | true |

```js
console.log(fruits[0]); // Apple
console.log(fruits[1]); // Mango
console.log(fruits[4]); // 56
console.log(fruits[5]); // true
console.log(fruits[6]); // undefined
```

For an ordinary dense array of 100 elements, the first index is 0 and the last index is 99.

Additional knowledge: `.length` gives the array length, and `Array.isArray()` identifies arrays reliably.

```js
console.log(fruits.length); // 6
console.log(fruits[fruits.length - 1]); // true
console.log(typeof fruits); // object
console.log(Array.isArray(fruits)); // true
```

Array methods will be discussed in future classes.

## 14. Objects

An object groups related information using named properties. Each property associates a key with a value. For example, a student has a name, age and city.

```js
let student = {
    studentName: "Aman",
    age: 34,
    city: "Jaipur"
};
console.log(student);
```

Curly braces enclose properties. A colon separates each key from its value, and commas separate properties. Values can have different types.

### Accessing properties with dot notation

```js
console.log(student.studentName); // Aman
console.log(student.age); // 34
console.log(student.city); // Jaipur
```

Additional knowledge: bracket notation is also available, especially for dynamic keys or keys containing spaces.

```js
console.log(student["city"]); // Jaipur
let key = "age";
console.log(student[key]); // 34
console.log(student.rollNumber); // undefined
```

Objects are useful for representing users, products, cars and other entities. An object is not the same as a JSON string, even though their syntax can look similar.

## 15. Arrays vs Objects

| Feature | Array | Ordinary object |
|---|---|---|
| Literal syntax | `[]` | `{}` |
| Typical use | Ordered collection | Related named properties |
| Access | `fruits[0]` | `student.city` |
| Organization | Numeric indices | Property keys |
| typeof | object | object |

Use an array for a list of products and an object for the details of one product. In Python, lists and dictionaries provide roughly analogous structures, but their syntax and behavior are not identical.

## 16. Operators and operands

An operator is a symbol or keyword that performs an operation on one or more operands. An operand is a value or expression on which an operator acts.

```js
let a = 20;
let b = 10;
let result = a - b;
```

Here `a` and `b` are operands, `-` is the subtraction operator, and `=` assigns the result to a binding.

The lecture previews arithmetic, assignment, comparison, equality, logical, increment/decrement, string, conditional, nullish coalescing, optional chaining, type-related, bitwise and spread/rest syntax. Only arithmetic is developed in detail today. Spread/rest are syntactic constructs rather than ordinary operators.

## 17. Arithmetic operators

| Operator | Name | Example | Result |
|---|---|---|---|
| `+` | Addition | `10 + 30` | 40 |
| `-` | Subtraction | `20 - 10` | 10 |
| `*` | Multiplication | `20 * 10` | 200 |
| `/` | Division | `20 / 10` | 2 |
| `%` | Remainder (often called modulus) | `13 % 2` | 1 |
| `**` | Exponentiation | `2 ** 10` | 1024 |

### 17.1 Addition

Adds numeric operands. The result can be printed directly or stored for later use.

```js
let a = 10;
let b = 30;
let c = a + b;
console.log(c); // 40
```

### 17.2 Addition with strings: concatenation

Concatenation means joining text. When one operand of `+` is a string and the other is an ordinary number, JavaScript converts the number to text and joins them.

```js
console.log("10" + 30); // "1030"
console.log(10 + "30"); // "1030"
console.log("10" + "30"); // "1030"
console.log("Aman" + 30); // "Aman30"
```

The quotation marks in output comments indicate a string; consoles may display the text without quotes.

Additional example:

```js
console.log(10 + 20 + "30"); // "3030"
console.log("10" + 20 + 30); // "102030"
```

The expressions are evaluated left to right because these addition operations have equal precedence. The first expression adds 10 and 20 before concatenating; the second begins with a string and concatenates both numbers.

### 17.3 Subtraction

Subtracts the right operand from the left operand.

```js
console.log(20 - 10); // 10
console.log("20" - 10); // 10
console.log("Aman" - 10); // NaN
```

Unlike `+`, subtraction attempts numeric conversion. A numeric string can be converted successfully, while ordinary nonnumeric text cannot.

### 17.4 Multiplication

```js
console.log(20 * 10); // 200
console.log("20" * 10); // 200
console.log("Aman" * 10); // NaN
```

Useful for calculating total cost from quantity and unit price.

### 17.5 Division

```js
console.log(20 / 10); // 2
console.log("20" / "10"); // 2
console.log("Aman" / 10); // NaN
```

Additional knowledge: Number division can return decimals and special values.

```js
console.log(5 / 2); // 2.5
console.log(10 / 0); // Infinity
console.log(0 / 0); // NaN
```

### 17.6 Remainder (%)

Returns the remainder after division. For positive integers, it is the amount left after taking out as many whole multiples of the divisor as possible.

For 13 divided by 2, the whole-number quotient is 6. Since 2 × 6 = 12, the remainder is 13 − 12 = 1.

```js
console.log(3 % 2); // 1
console.log(13 % 2); // 1
console.log(139 % 15); // 4
console.log(12 % 3); // 0
```

Practical use: checking whether an integer is divisible by another integer.

```js
console.log(18 % 2 === 0); // true
console.log(19 % 2 === 0); // false
```

Technical clarification: `%` is JavaScript's remainder operator, not mathematical modulo in every case. For example, `-13 % 2` returns `-1`. It is not a percentage calculation.

### 17.7 Exponentiation (**)

Raises a base to a power. For example, 2 to the power of 3 means 2 × 2 × 2.

```js
console.log(2 ** 2); // 4
console.log(2 ** 10); // 1024
console.log(3 ** 3); // 27
```

Additional knowledge: `^` is bitwise XOR, not exponentiation. Use `**` for powers.

## 18. Implicit type conversion (coercion)

Coercion occurs when JavaScript automatically converts a value to another type during an operation. The lecture demonstrates this with numeric strings.

| Expression | Result | Type |
|---|---|---|
| `"20" + 10` | "2010" | string |
| `"20" - 10` | 10 | number |
| `"20" * 10` | 200 | number |
| `"20" / 10` | 2 | number |
| `"20" % 3` | 2 | number |
| `"2" ** 3` | 8 | number |
| `"Aman" - 10` | NaN | number |

Do not assume that every string can be converted to a number. The operation determines the conversion rules.

Additional best practice: convert numeric text explicitly when you intend arithmetic addition.

```js
let input = "20";
console.log(Number(input) + 10); // 30
```

## 19. NaN — Not a Number

NaN is a special Number value representing an invalid or unrepresentable numeric result, often caused by unsuccessful numeric conversion.

```js
let result = "Aman" - 10;
console.log(result); // NaN
console.log(typeof result); // number
```

Technical clarification: NaN is a value, not a thrown exception. JavaScript can continue executing after producing it. It does not necessarily mean an operand was originally a string: `0 / 0` also produces NaN.

Additional knowledge:

```js
console.log(Number.isNaN(result)); // true
console.log(NaN === NaN); // false
```

Use `Number.isNaN()` to check specifically for NaN.

## 20. Semicolons

The instructor explains that many JavaScript statements work without semicolons.

```js
let username = "Aman"
console.log(username)
```

Technical clarification: JavaScript has Automatic Semicolon Insertion (ASI), a grammar mechanism that inserts semicolons in certain situations. It is not because JavaScript is lightweight. Omitting semicolons can change parsing in some situations, so beginners may prefer consistent explicit semicolons.

## 21. Additional knowledge: operator precedence

Precedence determines which operations are evaluated first. Exponentiation has higher precedence than multiplication, division and remainder, which have higher precedence than addition and subtraction. Parentheses can override the normal order.

```js
console.log(10 + 2 * 3); // 16
console.log((10 + 2) * 3); // 36
console.log(2 ** 3 ** 2); // 512 (right-associative)
```

This is supplemental material, not a detailed topic taught in this lecture.

## 22. Complete practice program

Save as `class03.js` and run with `node class03.js` or link it to an HTML page.

```js
const studentName = "Aman";
const age = 45;
const price = 99.99;
const isLoggedIn = true;
let username;
let selectedUser = null;
const id1 = Symbol("Hello");
const id2 = Symbol("Hello");
const bigNumber = 12345678901234567890n;
console.log(typeof studentName, typeof age, typeof price);
console.log(typeof isLoggedIn, typeof username, typeof selectedUser);
console.log(id1 === id2, typeof bigNumber);

const fruits = ["Apple", "Mango", "Banana", 67, 56, true];
console.log(fruits[1], fruits[4], fruits[6]);
const student = { studentName: "Aman", age: 34, city: "Jaipur" };
console.log(student.studentName, student.age, student.city);

const a = 20;
const b = 10;
console.log(a + b, a - b, a * b, a / b, a % b);
console.log(2 ** 10);
console.log("20" + 10, "20" - 10, "Aman" - 10);
```

Expected values in order (console formatting may differ):

```text
string number number
boolean undefined object
false bigint
Mango 56 undefined
Aman 34 Jaipur
30 10 200 2 0
1024
2010 10 NaN
```

## 23. Common mistakes and debugging

| Mistake | Explanation / fix |
|---|---|
| `typeof null` expected to be null | Historical result is object; null is primitive |
| `"true"` treated as Boolean | It is a string; use `true` |
| `fruits[1]` expected to be first | Indexing begins at 0 |
| `student[city]` without a city variable | Use `student.city` or `student["city"]` |
| `"10" + 20` expected to be 30 | Convert text with Number first |
| `2 ^ 3` expected to be 8 | Use `2 ** 3` |
| `10 % 3` expected to be division | It returns remainder 1 |
| `typeof NaN` expected to be undefined | NaN belongs to Number |
| `5n + 2` | Do not mix BigInt and Number arithmetic directly |
| `let x` confused with an undeclared x | Declared undefined and ReferenceError are different |

## 24. Practical exercises (additional, not assigned by instructor)

1. Create one variable for each of the seven primitive types and print its value and typeof result.
2. Declare a variable without a value, print it, assign a name and print it again.
3. Create a null variable representing a selected product, then assign a product name.
4. Create two symbols with the same description and compare them.
5. Add two BigInt values beyond the safe integer range.
6. Create an array of five subjects. Print the first, third and last elements.
7. Create a mixed array containing a string, number, Boolean and null. Print each element's type.
8. Access a missing array index and explain the output.
9. Create a student object with name, age, course, city and roll number. Print each property.
10. Create a product object with price and quantity. Calculate the total using multiplication.
11. Given two numbers, print all six arithmetic operations (choose a nonzero divisor).
12. Calculate the remainder when 139 is divided by 15.
13. Calculate 5 raised to the power of 4.
14. Compare `"50" + 10` and `"50" - 10`. Explain the different outputs.
15. Convert `"250"` to a number and add 50.
16. Produce NaN deliberately using a nonnumeric string and verify it with Number.isNaN.

## 25. Output prediction challenge

Predict before running.

```js
console.log(typeof "45");
console.log(typeof null);
console.log(typeof undefined);
console.log(Symbol("id") === Symbol("id"));
console.log(typeof 123n);
console.log([10, 20, 30][3]);
console.log("10" + 20 + 30);
console.log(10 + 20 + "30");
console.log("20" - "5");
console.log("hello" * 2);
console.log(13 % 2);
console.log(2 ** 5);
console.log(typeof NaN);
console.log(5 / 2);
```

| Question | Answer | Reason |
|---|---|---|
| 1 | string | Quotes create text |
| 2 | object | Historical typeof quirk |
| 3 | undefined | Undefined type |
| 4 | false | Distinct symbols |
| 5 | bigint | Integer with n suffix |
| 6 | undefined | Index 3 absent |
| 7 | "102030" | Concatenation from left |
| 8 | "3030" | Addition first |
| 9 | 15 | Numeric coercion |
| 10 | NaN | Invalid numeric conversion |
| 11 | 1 | Remainder |
| 12 | 32 | Power |
| 13 | number | Special Number value |
| 14 | 2.5 | Number division permits decimals |

## 26. Interview and self-test questions

1. **What is a data type?** A classification of a value that determines its interpretation and supported operations.
2. **Name the seven primitive types.** String, Number, Boolean, Undefined, Null, Symbol and BigInt.
3. **Are arrays primitive?** No, they are specialized objects.
4. **How do you inspect a value's type?** Use typeof, with special checks for null and arrays.
5. **What is dynamic typing?** Values have types, and reassignable variables may hold different types over time.
6. **Are integers and decimals different ordinary JavaScript types?** No, both are Number values.
7. **What are Boolean literals?** true and false.
8. **What does undefined represent?** An absent or unassigned value.
9. **What does null represent?** Intentional absence of a value.
10. **Why does typeof null return object?** A historical compatibility quirk.
11. **Why are two Symbol("id") calls unequal?** Each creates a distinct symbol.
12. **When is BigInt useful?** When exact large integer arithmetic is needed.
13. **How is an array created?** With square brackets and comma-separated elements.
14. **What is the first array index?** Zero.
15. **What is the last index of a dense array with 100 elements?** 99.
16. **How do you access an object property?** Dot notation or bracket notation.
17. **What is an operand?** A value or expression used by an operator.
18. **What is concatenation?** Joining strings.
19. **Why does "10" + 20 produce "1020"?** The plus operator performs string concatenation.
20. **Why does "10" - 2 produce 8?** Subtraction converts numeric text to a number.
21. **What does NaN stand for?** Not a Number.
22. **Is NaN a thrown error?** No, it is a special Number value.
23. **What does % return?** The remainder after division.
24. **Which operator calculates powers?** ** (double asterisk).
25. **Why can semicolons sometimes be omitted?** Automatic Semicolon Insertion.

## 27. Quick revision cheat sheet

| Concept | Example | Key rule |
|---|---|---|
| String | `"Aman"` | Text |
| Number | `99.99` | Integer or decimal |
| Boolean | `true` | Logical value |
| Undefined | `let x;` | No assigned value |
| Null | `let x = null;` | Intentional absence |
| Symbol | `Symbol("id")` | Unique identity per ordinary call |
| BigInt | `123n` | Exact integer |
| Array | `[10, 20]` | Ordered collection |
| Object | `{age: 20}` | Named properties |
| typeof | `typeof 20` | Returns "number" |
| Addition | `10 + 20` | 30 |
| Concatenation | `"10" + 20` | "1020" |
| Remainder | `13 % 2` | 1 |
| Exponentiation | `2 ** 10` | 1024 |
| NaN | `"abc" - 1` | Invalid numeric result |

## 28. Attendance and next class

| Attendance point | Answer |
|---|---|
| Point 01 | JavaScript |
| Point 02 | Operators |

The instructor specifically requests the plural spelling **Operators**, including the final s. The next class continues with additional operators. Detailed methods for individual data types are planned for later lessons.

The instructor recommends writing every example yourself, predicting outputs, running the code and correcting mistakes. For a one-hour lecture, aim to spend roughly two hours including practice. No formal programming assignment was specified in this transcript; the exercises above are supplementary.
