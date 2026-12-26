# JavaScript Class 05 — Conditional Statements

## 1. Conditional Statements

- Conditional statements allow a program to make decisions based on conditions.
- A condition is an expression evaluated as truthy or falsy.
- Comparison operators (`>`, `<`, `>=`, `<=`, `===`, `!==`) and logical operators (`&&`, `||`, `!`) help construct conditions.
- Conditional execution changes which block of code runs instead of executing every statement sequentially.
- Applications: eligibility checks, grading, login validation and conditional user interfaces.

## 2. `if` Statement

- Executes a block only when its condition is truthy.
- If the condition is falsy, the block is skipped and execution continues after it.

**Syntax:**

```javascript
if (condition) {
    // Code executed when condition is truthy
}
```

**Example — Voting eligibility:**

```javascript
let age = 20;

if (age >= 18) {
    console.log("You can vote");
}
```

**Output:** `You can vote`

| age | Condition `age >= 18` | Output |
|---|---|---|
| 20 | true | You can vote |
| 18 | true | You can vote |
| 17 | false | No output |

- `>=` includes the boundary value, whereas `>` excludes it.
- An `if` statement does not require an `else` block.

## 3. `if...else` Statement

- Used when there are two alternative execution paths.
- `if` executes when the condition is truthy.
- `else` executes when the condition is falsy.
- Exactly one of these two branches executes.
- `else` does not take a separate condition.

**Syntax:**

```javascript
if (condition) {
    // True branch
} else {
    // False branch
}
```

**Example — Voting eligibility:**

```javascript
let age = 17;

if (age >= 18) {
    console.log("Eligible for voting");
} else {
    console.log("Not eligible");
}
```

**Output:** `Not eligible`

### Using Boolean Variables Directly

```javascript
let isRaining = true;

if (isRaining) {
    console.log("Take an umbrella");
} else {
    console.log("Enjoy the weather");
}
```

| isRaining | Output |
|---|---|
| true | Take an umbrella |
| false | Enjoy the weather |

- A Boolean variable can be used directly as a condition; writing `isRaining === true` is unnecessary when the value is already Boolean.

## 4. `if...else if...else` Ladder

- Used to choose between multiple alternatives.
- Conditions are evaluated from top to bottom.
- The first truthy condition executes its corresponding block.
- Remaining branches in the same ladder are skipped.
- The optional final `else` executes only when all preceding conditions are falsy.
- An `if` ladder can contain multiple `else if` branches but only one final `else`.

**Syntax:**

```javascript
if (condition1) {
    // First branch
} else if (condition2) {
    // Second branch
} else if (condition3) {
    // Third branch
} else {
    // Default branch
}
```

### Example — Grading System

```javascript
let marks = 76;

if (marks >= 90) {
    console.log("Grade A+");
} else if (marks >= 80) {
    console.log("Grade A");
} else if (marks >= 70) {
    console.log("Grade B");
} else if (marks >= 60) {
    console.log("Grade C");
} else {
    console.log("Fail");
}
```

| Marks (assuming valid scores from 0–100) | Grade | Example |
|---|---|---|
| 90–100 | A+ | 90 |
| 80 to below 90 | A | 89 |
| 70 to below 80 | B | 76 |
| 60 to below 70 | C | 62 |
| Below 60 | Fail | 33 |

**Dry run for `marks = 76`:**

1. `76 >= 90` → false.
2. `76 >= 80` → false.
3. `76 >= 70` → true; prints `Grade B`.
4. Remaining branches are skipped.

**Important:**

- Check higher thresholds first when using `>=` in this grading system.
- Checking `marks >= 60` first would incorrectly classify a score of 95 as Grade C.
- No upper-bound check is needed in each branch because higher thresholds have already failed.
- The example assumes valid marks; production code should validate the input range.

### Independent `if` vs `else if`

```javascript
let marks = 95;

if (marks >= 90) console.log("A+");
if (marks >= 80) console.log("A");
```

Output: both `A+` and `A`.

- Independent `if` statements are evaluated separately and can execute multiple blocks.
- An `else if` ladder selects at most one branch.

## 5. Nested `if...else`

- A nested conditional is an `if` statement placed inside another conditional block.
- The inner condition is evaluated only when execution reaches its enclosing block.
- Useful when a second decision depends on the result of the first decision.
- Separate `else` blocks allow different failure messages at each level.

**Syntax:**

```javascript
if (condition1) {
    if (condition2) {
        // Both conditions are truthy
    } else {
        // First truthy, second falsy
    }
} else {
    // First condition is falsy
}
```

### Example — Driving Eligibility

```javascript
let age = 20;
let hasLicense = false;

if (age >= 18) {
    if (hasLicense) {
        console.log("You can drive");
    } else {
        console.log("Get a driving license first");
    }
} else {
    console.log("You are underage");
}
```

| age | hasLicense | Output |
|---|---|---|
| 20 | true | You can drive |
| 20 | false | Get a driving license first |
| 17 | true | You are underage |
| 17 | false | You are underage |

- If the age check fails, the inner license condition is not evaluated.
- This is a simplified programming example, not a complete legal eligibility check.

## 6. `prompt()` — User Input

- Browser function that displays a dialog box with a message and text input.
- Accepts a message describing what the user should enter.
- Returns a string when the user presses OK, even if the entered text contains only digits.
- Returns `null` when the user cancels.

**Syntax:**

```javascript
let value = prompt("Enter a value");
```

**Example:**

```javascript
let age = prompt("Enter your age");
console.log(age);
console.log(typeof age);
```

If the user enters `12`, the output is:

```text
12
string
```

### Numeric Conversion (Technical Clarification)

```javascript
let input = prompt("Enter your age");

if (input !== null && input.trim() !== "") {
    let age = Number(input);
    if (Number.isFinite(age) && age >= 0) {
        console.log(age >= 18 ? "Adult" : "Minor");
    } else {
        console.log("Invalid age");
    }
} else {
    console.log("No age entered");
}
```

- `Number()` explicitly converts numeric text into a number.
- Invalid numeric text produces `NaN`.
- Check cancellation and empty input before conversion because `Number(null)` and `Number("")` both produce `0`.
- JavaScript may automatically convert strings during numeric comparisons, but explicit conversion and validation are safer.
- The validation methods above are supplemental to the lecture.

## 7. `confirm()` — Boolean Input

- Browser function that displays a dialog with OK and Cancel options.
- Returns `true` when the user selects OK.
- Returns `false` when the user selects Cancel.

```javascript
let hasLicense = confirm("Do you have a driving license?");
console.log(hasLicense);
```

| Function | Return value | Purpose |
|---|---|---|
| `prompt()` | String or null | Text input |
| `confirm()` | Boolean | Yes/no confirmation |

- `prompt()` and `confirm()` are browser APIs, not built-in functions in a standard Node.js terminal.
- A non-empty string such as `"no"` or `"false"` is truthy. Do not use raw yes/no text as a Boolean condition.
- For explicit text matching, use `answer === "yes"` (after appropriate normalization if required).

### Interactive Driving Eligibility

```javascript
let input = prompt("Enter your age");

if (input !== null && input.trim() !== "") {
    let age = Number(input);
    if (!Number.isFinite(age) || age < 0) {
        console.log("Invalid age");
    } else if (age >= 18) {
        let hasLicense = confirm("Do you have a driving license?");
        if (hasLicense) {
            console.log("You can drive");
        } else {
            console.log("Get a driving license first");
        }
    } else {
        console.log("You are underage");
    }
} else {
    console.log("No age entered");
}
```

- This improved version asks about the license only after the age check succeeds and validates the age input.

## 8. Even or Odd Number

- `%` is the remainder operator.
- An integer is even if its remainder after division by 2 is zero.
- Otherwise, the integer is odd.

```javascript
let num = 15;

if (num % 2 === 0) {
    console.log("Even number");
} else {
    console.log("Odd number");
}
```

| num | num % 2 | Output |
|---|---|---|
| 15 | 1 | Odd number |
| 14 | 0 | Even number |
| 0 | 0 | Even number |
| -3 | -1 | Odd number |

- This classification assumes integer input.

## 9. Combining Conditions Using Logical AND (`&&`)

- Used when every required condition must be truthy.
- If any condition is falsy, the combined condition is falsy.
- JavaScript evaluates operands from left to right and stops at the first falsy operand (short-circuit evaluation).
- Technical clarification: `&&` returns an operand, not necessarily a Boolean; when both operands are Boolean, the result is Boolean.

| A | B | A && B |
|---|---|---|
| true | true | true |
| true | false | false |
| false | true | false |
| false | false | false |

### Example — Login Validation

```javascript
let userName = "Manny";
let password = "12345678";

if (userName === "Manny" && password === "12345678") {
    console.log("Login successfully");
} else {
    console.log("Invalid username or password");
}
```

- Both username and password must match.
- Strict equality (`===`) compares values without automatic type conversion.
- String comparisons are case-sensitive.
- Passwords are represented as strings, preserving leading zeros and special characters.
- This is a learning example only. Real authentication requires server-side verification and securely hashed passwords, not hardcoded client-side credentials.

### Example — Rocket Launch Simulation

```javascript
let weatherClear = true;
let fuelFull = true;
let engineReady = true;

if (weatherClear && fuelFull && engineReady) {
    console.log("Rocket launch successfully");
} else {
    console.log("Launch postponed");
}
```

- All three Boolean conditions must be true to execute the first branch.
- Any false condition executes the `else` branch.
- This is a simplified Boolean logic simulation.

## 10. Multi-Level Nested Conditions

### Example — Security System Simulation

```javascript
let faceRecognized = true;
let voiceMatched = true;
let fingerprintMatched = false;

if (faceRecognized) {
    if (voiceMatched) {
        if (fingerprintMatched) {
            console.log("Door unlocked");
        } else {
            console.log("Fingerprint mismatch");
        }
    } else {
        console.log("Voice not recognized");
    }
} else {
    console.log("Unknown person detected");
}
```

| Face | Voice | Fingerprint | Output |
|---|---|---|---|
| true | true | true | Door unlocked |
| true | true | false | Fingerprint mismatch |
| true | false | Any | Voice not recognized |
| false | Any | Any | Unknown person detected |

- The checks occur in order: face → voice → fingerprint.
- Later conditions are evaluated only when earlier conditions succeed.
- Each failure has its own message.
- The example demonstrates control flow, not actual biometric recognition.

### Nested Conditions vs Logical AND

| Nested `if` | Logical AND |
|---|---|
| Conditions placed inside other blocks | Conditions combined into one expression |
| Supports distinct actions at each level | Convenient for one combined success/failure decision |
| Useful for dependent checks | Useful when all requirements must hold |
| Can become difficult to read with deep nesting | More compact for simple combined checks |

## 11. Ternary Operator (`? :`)

- Also called the conditional operator.
- Provides a compact expression for choosing between two values or expressions.
- Called ternary because it takes three operands: condition, truthy expression and falsy expression.
- Only the selected expression is evaluated.

**Syntax:**

```javascript
condition ? expressionIfTrue : expressionIfFalse;
```

| Part | Purpose |
|---|---|
| condition | Expression to evaluate |
| `?` | Introduces the truthy expression |
| `:` | Introduces the falsy expression |

### Example — Adult or Minor

```javascript
let age = 20;
age >= 18 ? console.log("Adult") : console.log("Minor");
```

**Output:** `Adult`

### Assigning the Result (Technical Clarification)

```javascript
let age = 16;
let status = age >= 18 ? "Adult" : "Minor";
console.log(status);
```

**Output:** `Minor`

- Unlike `if...else`, a ternary is an expression that produces a value.
- Assigning its result is often cleaner than repeating `console.log()` in both branches.
- Both result expressions are required.
- Use `if...else` for complex blocks containing multiple statements.

## 12. Chained Ternary Operator

- A ternary can contain another ternary expression in its false branch.
- This can represent an `if...else if...else` ladder.
- Conditions are checked in order until a truthy condition selects its result.
- The final expression acts as the fallback.

### Example — Grading System

```javascript
let marks = 75;

marks >= 90 ? console.log("A+") :
marks >= 80 ? console.log("A") :
marks >= 70 ? console.log("B") :
marks >= 60 ? console.log("C") :
console.log("Fail");
```

**Output:** `B`

**Value-based version:**

```javascript
let marks = 75;
let grade = marks >= 90 ? "A+" :
            marks >= 80 ? "A" :
            marks >= 70 ? "B" :
            marks >= 60 ? "C" : "Fail";

console.log(grade);
```

- Ternary expressions associate from right to left, allowing the false branch to contain the next conditional expression.
- Do not insert a semicolon between chained branches; it ends the expression.
- Prefer an `else if` ladder when chaining makes the logic difficult to read.
- Ternary expressions are useful for conditional rendering in React because they produce values that can be used inside JSX expressions.

## 13. Conditional Statement Comparison

| Construct | Best use |
|---|---|
| `if` | Execute code only when a condition holds |
| `if...else` | Choose between two execution paths |
| `else if` | Choose among several alternatives |
| Nested `if` | Dependent decisions and specific failure handling |
| `&&` | Require multiple conditions simultaneously |
| Ternary | Select one of two expressions or values |
| Chained ternary | Compact multi-way selection when readable |

## 14. Important Rules and Common Mistakes

- Use `===` for strict equality; `=` assigns a value rather than comparing it.
- Use `else if`, not `elseif` or `elif` in JavaScript.
- Do not write a condition after `else`; use `else if` instead.
- Avoid a stray semicolon immediately after `if (condition)` because it creates an empty controlled statement.
- Use braces and consistent indentation to make nested branches unambiguous.
- Order overlapping conditions carefully; the first matching branch wins.
- Conditions need not be literal Booleans. Values such as `0`, `""`, `null`, `undefined`, `NaN` and `false` are falsy; non-empty strings such as `"false"` are truthy.
- Convert and validate user input before relying on numeric or Boolean comparisons.
- Run ordinary conditional examples using Node.js (`node condition.js`) or the browser console. Run dialog-based examples in a browser.
