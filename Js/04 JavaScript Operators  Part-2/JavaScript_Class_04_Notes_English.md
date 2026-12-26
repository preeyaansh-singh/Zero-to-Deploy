# JavaScript Class 04 — Operators

## 1. Arithmetic Operators (Recap)

- Perform mathematical operations on values.

| Operator | Meaning | Example | Result |
|---|---|---|---|
| `+` | Addition | `10 + 5` | `15` |
| `-` | Subtraction | `10 - 5` | `5` |
| `*` | Multiplication | `10 * 5` | `50` |
| `/` | Division | `10 / 5` | `2` |
| `%` | Remainder | `10 % 3` | `1` |
| `**` | Exponentiation | `10 ** 2` | `100` |

- `+` joins values into a string when one operand is a string (in these examples).
- Other arithmetic operators can convert numeric strings into numbers.
- A non-numeric string in a subtraction, multiplication or division operation produces `NaN` (Not a Number).

```js
console.log(10 + "5");     // "105"
console.log("10" - 5);     // 5
console.log("10" * 5);     // 50
console.log("hello" - 5);  // NaN
```

## 2. Assignment Operators

- Used to assign or update a variable's value.
- Compound assignment operators perform an operation and store the result in the same variable.

| Operator | Example | Equivalent | Result (initial x = 10) |
|---|---|---|---|
| `=` | `x = 5` | Assign 5 | `5` |
| `+=` | `x += 5` | `x = x + 5` | `15` |
| `-=` | `x -= 5` | `x = x - 5` | `5` |
| `*=` | `x *= 5` | `x = x * 5` | `50` |
| `/=` | `x /= 5` | `x = x / 5` | `2` |
| `%=` | `x %= 3` | `x = x % 3` | `1` |
| `**=` | `x **= 2` | `x = x ** 2` | `100` |

- Each table example starts with `x = 10` independently.

```js
let x = 10;
x += 5;
console.log(x); // 15
x -= 5;
console.log(x); // 10
```

- Compound assignment changes the stored value; subsequent operations use the updated value.

## 3. Comparison Operators

- Compare two values.
- Return a Boolean: `true` or `false`.

| Operator | Meaning | Example | Result |
|---|---|---|---|
| `>` | Greater than | `10 > 5` | `true` |
| `<` | Less than | `10 < 5` | `false` |
| `>=` | Greater than or equal to | `10 >= 10` | `true` |
| `<=` | Less than or equal to | `10 <= 5` | `false` |
| `==` | Loose equality | `10 == "10"` | `true` |
| `===` | Strict equality | `10 === "10"` | `false` |

```js
let x = 10;
let y = 5;
console.log(x > y);  // true
console.log(x < y);  // false
console.log(x >= y); // true
console.log(x <= y); // false
```

### Loose Equality (`==`) vs Strict Equality (`===`)

- `==` allows implicit type conversion before comparison when required.
- `===` does not perform type conversion; different data types are not strictly equal.
- For the primitive values demonstrated in class, strict equality requires matching values and types.

```js
let a = "67";
let b = 67;
console.log(a == b);  // true
console.log(a === b); // false
```

| Expression | Result | Reason |
|---|---|---|
| `67 == 67` | `true` | Same numeric value |
| `"67" == 67` | `true` | Type conversion allows comparison |
| `"67" === 67` | `false` | Different types |
| `"67" === "67"` | `true` | Same type and value |
| `67 === 68` | `false` | Different values |

- `=` assigns a value; `==` and `===` compare values.

## 4. Logical Operators

- Used to combine or negate conditions.

| Operator | Name | Rule for Boolean operands |
|---|---|---|
| `&&` | AND | True only when both operands are true |
| `\|\|` | OR | True when at least one operand is true |
| `!` | NOT | Reverses the Boolean result |

### AND and OR Truth Table

| A | B | A && B | A OR B |
|---|---|---|---|
| true | true | true | true |
| true | false | false | true |
| false | true | false | true |
| false | false | false | false |

### Logical AND (`&&`)

```js
console.log(true && true);   // true
console.log(true && false);  // false
console.log(false && true);  // false
console.log(false && false); // false
```

### Logical OR (`||`)

```js
console.log(true || true);   // true
console.log(true || false);  // true
console.log(false || true);  // true
console.log(false || false); // false
```

### Logical NOT (`!`)

```js
console.log(!true);  // false
console.log(!false); // true
```

- NOT operates on one operand.
- Technical clarification: `&&` and `||` can return operand values rather than Booleans when used with non-Boolean operands. The truth table above applies to Boolean operands.

## 5. Increment and Decrement Operators

- Increment (`++`): increases a numeric variable by 1.
- Decrement (`--`): decreases a numeric variable by 1.

```js
let value = 5;
value++;
console.log(value); // 6
value--;
console.log(value); // 5
```

### Prefix and Postfix

| Syntax | Name | Expression result | Updated value (initial x = 5) |
|---|---|---|---|
| `++x` | Prefix increment | 6 | 6 |
| `x++` | Postfix increment | 5 | 6 |
| `--x` | Prefix decrement | 4 | 4 |
| `x--` | Postfix decrement | 5 | 4 |

- Prefix: updates the variable and evaluates to the new value.
- Postfix: updates the variable but evaluates to its original value.
- Both forms change the stored value immediately during expression evaluation.

**Postfix increment**

```js
let a = 18;
console.log(a++); // 18 (original value)
console.log(a);   // 19 (updated value)
```

**Prefix increment**

```js
let a = 18;
console.log(++a); // 19 (updated value)
console.log(a);   // 19
```

**Postfix decrement**

```js
let a = 5;
console.log(a--); // 5
console.log(a);   // 4
```

**Prefix decrement**

```js
let a = 5;
console.log(--a); // 4
console.log(a);   // 4
```

- Each example is independent.
- When used as standalone statements, `x++` and `++x` produce the same final stored value. The difference matters when their expression result is used.

## 6. Nullish Coalescing Operator (`??`)

- Provides a fallback value when the left operand is `null` or `undefined`.
- If the left operand is neither, it returns the left operand.

**Syntax:**

```js
value ?? fallbackValue
```

**Example: Default username**

```js
let username = null;
console.log(username ?? "Guest"); // Guest

username = undefined;
console.log(username ?? "Guest"); // Guest

username = "Sita";
console.log(username ?? "Guest"); // Sita
```

- Useful when displaying a default name for a user whose name is missing.
- Does not automatically change the original variable.
- Technical clarification: `0`, `false` and an empty string are valid non-nullish values and do not trigger the fallback.

```js
console.log(0 ?? 100);       // 0
console.log(false ?? true);  // false
console.log("" ?? "Guest"); // ""
```

## 7. Typeof Operator (`typeof`)

- Returns a string describing the type of a value.
- Syntax: `typeof value`.

```js
let name = "Hello";
console.log(typeof name);      // "string"
console.log(typeof 10);        // "number"
console.log(typeof true);      // "boolean"
console.log(typeof undefined); // "undefined"
```

- Technical clarification: `typeof null` and `typeof []` both return `"object"`; `typeof` alone cannot distinguish arrays, null and ordinary objects.
