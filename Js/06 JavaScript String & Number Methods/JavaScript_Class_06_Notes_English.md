# JavaScript Class 06 — String and Number Methods

## 1. Strings

- A string is a primitive data type representing text or a sequence of characters.
- Strings can be declared using single quotes, double quotes or backticks.
- `typeof` returns `"string"` for all three forms.
- Strings are immutable: string methods return new values rather than modifying the original string.
- Method names are case-sensitive. Methods require parentheses; properties do not.

```js
let username = "Manny";
let city = 'Jaipur';
let course = `Full Stack`;
console.log(typeof username); // string
```

## 2. String Length — `length`

- Returns the length of a string, including spaces and punctuation.
- `length` is a property, not a method; do not write `length()`.
- Technical clarification: JavaScript counts UTF-16 code units, so some Unicode characters (such as emojis) occupy more than one unit.

```js
let str = "Kal Ho Na Ho";
console.log(str.length); // 12
```

## 3. String Indexing

- Indexing starts at zero.
- Access a character using `str[index]`.
- The last index is `str.length - 1`.
- An out-of-range bracket index returns `undefined`.

| Character | K | a | l | space | H | o | space | N | a | space | H | o |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |

```js
let str = "Kal Ho Na Ho";
console.log(str[4]); // H
console.log(str[2]); // l
console.log(str[str.length - 1]); // o
console.log(str[12]); // undefined
```

## 4. Case Conversion

### `toUpperCase()`

- Converts letters to uppercase.
- Returns a new string; spaces and digits remain unchanged.

### `toLowerCase()`

- Converts letters to lowercase.
- Useful for normalizing text before case-insensitive comparisons.

```js
let str = "Skill Campus";
console.log(str.toUpperCase()); // SKILL CAMPUS
console.log(str.toLowerCase()); // skill campus
console.log(str);               // Skill Campus
```

## 5. Whitespace Removal — `trim()`

- Removes whitespace from the beginning and end of a string.
- Does not remove spaces between words.
- Useful for cleaning user input such as usernames.

```js
let str = "     Kal Ho Na Ho     ";
let cleaned = str.trim();
console.log(str.length);     // 22
console.log(cleaned);        // Kal Ho Na Ho
console.log(cleaned.length); // 12
```

## 6. String Extraction — `slice()`

- Extracts a portion of a string without changing the original.
- Syntax: `str.slice(start, end)`.
- `start` is inclusive; `end` is exclusive.
- To include the character at index 10, pass 11 as the end index.

```js
let str = "Phir Milenge Raaste Mein";
console.log(str.slice(5, 10)); // Milen
console.log(str.slice(5, 12)); // Milenge
```

Additional useful behavior:

```js
let str = "JavaScript";
console.log(str.slice(0, 4)); // Java
console.log(str.slice(4));    // Script (end omitted)
console.log(str.slice(-6));   // Script (count from end)
```

## 7. String Replacement

### `replace()`

- Syntax: `str.replace(searchValue, replacement)`.
- With a string search value, replaces only the first matching occurrence.
- Matching is case-sensitive.
- If no match exists, returns the original text unchanged.

```js
let str = "I love Python. I hate Python.";
console.log(str.replace("Python", "JavaScript"));
// I love JavaScript. I hate Python.
console.log(str.replace("python", "JavaScript"));
// I love Python. I hate Python.
```

### `replaceAll()`

- Replaces every matching occurrence.
- Syntax: `str.replaceAll(searchValue, replacement)`.

```js
let str = "I love Python. I hate Python.";
console.log(str.replaceAll("Python", "Java"));
// I love Java. I hate Java.
```

| Method | Behavior with string search value |
|---|---|
| `replace()` | First match only |
| `replaceAll()` | All matches |

Technical clarification: `replace()` can also replace multiple matches when used with a global regular expression.

## 8. String Joining — `concat()`

- Joins two or more strings.
- Syntax: `str.concat(value1, value2, ...)`.
- Separators must be supplied explicitly.

```js
let str1 = "Cat";
let str2 = "Dog";
console.log(str1.concat(str2));       // CatDog
console.log(str1.concat(" ", str2));  // Cat Dog
console.log(str1.concat(" | ", str2)); // Cat | Dog
```

- The `+` operator can also concatenate strings: `str1 + " " + str2`.

## 9. String Searching — `includes()`

- Checks whether a substring exists anywhere in a string.
- Returns a Boolean: `true` or `false`.
- Matching is case-sensitive.

```js
let str = "Kal Ho Na Ho";
console.log(str.includes("Kal")); // true
console.log(str.includes("kal")); // false
console.log(str.includes("Java")); // false
```

## 10. Prefix and Suffix Checking

### `startsWith()`

- Checks whether a string begins with the supplied text.

### `endsWith()`

- Checks whether a string ends with the supplied text.
- Both return Boolean values and are case-sensitive.

```js
let name = "Sushant Singh Rajput";
console.log(name.startsWith("Sushant")); // true
console.log(name.startsWith("Singh"));   // false
console.log(name.endsWith("Rajput"));    // true
console.log(name.endsWith("Rajputs"));   // false
```

Practical use: checking file extensions or URL prefixes.

```js
console.log("photo.png".endsWith(".png")); // true
```

## 11. Finding an Index — `indexOf()`

- Returns the starting index of the first matching character or substring.
- Returns `-1` when no match exists.
- Matching is case-sensitive.

```js
let str = "JavaScript";
console.log(str.indexOf("S"));      // 4
console.log(str.indexOf("J"));      // 0
console.log(str.indexOf("Script")); // 4
console.log(str.indexOf("z"));      // -1
```

## 12. Accessing a Character — `charAt()`

- Returns the character (UTF-16 code unit) at the specified index.
- Returns an empty string when the index is out of range.

```js
let str = "JavaScript";
console.log(str.charAt(4));  // S
console.log(str.charAt(9));  // t
console.log(str.charAt(20)); // ""
```

| Expression | Input | Output |
|---|---|---|
| `indexOf("S")` | Character | Index: `4` |
| `charAt(4)` | Index | Character: `"S"` |
| `str[4]` | Index | Character: `"S"` |

## 13. String to Array — `split()`

- Splits a string into an array of substrings using a separator.
- Syntax: `str.split(separator)`.
- The separator is removed from the resulting pieces.

```js
let subjects = "HTML,CSS,JavaScript";
console.log(subjects.split(","));
// ["HTML", "CSS", "JavaScript"]
```

Additional examples:

```js
console.log("Hello World".split(" ")); // ["Hello", "World"]
console.log("ABC".split(""));          // ["A", "B", "C"]
console.log("ABC".split());            // ["ABC"]
```

## 14. String Repetition — `repeat()`

- Returns a new string containing the original string repeated a specified number of times.
- Does not automatically insert spaces.

```js
console.log("Hello".repeat(3));  // HelloHelloHello
console.log("Hello ".repeat(3)); // "Hello Hello Hello "
console.log("-".repeat(5));      // -----
console.log("Hi".repeat(0));     // ""
```

- A negative count throws a `RangeError`.

## 15. Template Literals

- Strings enclosed in backticks are template literals.
- Introduced in ES6 (2015).
- `${expression}` inserts a variable or expression directly into the string; this is called interpolation.
- Supports multiline strings without manually inserting newline characters.

### Concatenation vs interpolation

```js
let name = "Dev";
let age = 27;

let user = "My name is " + name + " and age is " + age;
let tempUser = `My name is ${name} and age is ${age}`;

console.log(user);     // My name is Dev and age is 27
console.log(tempUser); // My name is Dev and age is 27
```

```js
console.log(`Total: ${10 + 20}`); // Total: 30
console.log(`Type: ${typeof age}`); // Type: number
```

- Template literals are often easier to read when combining several values. Concatenation remains valid JavaScript.

## 16. Number Data Type

- Represents numeric values, including integers and decimals.
- Both integers and floating-point values use the `number` type.
- Numeric literals are written without quotes.

```js
let age = 25;
let price = 99.99;
console.log(typeof age);   // number
console.log(typeof price); // number
console.log(typeof "25"); // string
```

## 17. Type Conversion

- Explicit type conversion changes a value from one data type to another.

### `Number()` — Convert to Number

```js
let num = "567";
let converted = Number(num);
console.log(converted);        // 567
console.log(typeof converted); // number
```

- Converts valid numeric strings, including decimal strings.
- Invalid numeric strings produce `NaN`.

```js
console.log(Number("99.98")); // 99.98
console.log(Number("hello")); // NaN
console.log(Number("12px"));  // NaN
console.log(Number(""));      // 0
```

### `String()` — Convert to String

```js
let num = 678;
let converted = String(num);
console.log(converted);        // "678"
console.log(typeof converted); // string
```

## 18. Number Parsing — `parseInt()`

- Parses an integer from the beginning of a string.
- Syntax: `parseInt(value, radix)`.
- Use radix `10` for ordinary decimal integers.
- Stops at the first invalid character for the specified radix.
- Does not round decimal values.

```js
console.log(parseInt("99", 10));    // 99
console.log(parseInt("99.98", 10)); // 99
console.log(parseInt("12px", 10));  // 12
console.log(parseInt("hello", 10)); // NaN
```

## 19. Number Parsing — `parseFloat()`

- Parses a floating-point number from the beginning of a string.
- Preserves the decimal portion when valid.
- Returns `NaN` if no valid numeric prefix exists.

```js
console.log(parseFloat("99.98"));  // 99.98
console.log(parseFloat("12.5kg")); // 12.5
console.log(parseFloat("hello"));  // NaN
```

| Input | `Number()` | `parseInt(..., 10)` | `parseFloat()` |
|---|---:|---:|---:|
| `"99.98"` | 99.98 | 99 | 99.98 |
| `"12.5px"` | NaN | 12 | 12.5 |
| `"hello"` | NaN | NaN | NaN |
| `""` | 0 | NaN | NaN |

- `Number()` checks the entire numeric string; parsing functions accept a valid numeric prefix.
- All three return values of type `number`, including `NaN`.

## 20. Checking NaN — `isNaN()`

- `NaN` means Not-a-Number; it represents an invalid numeric result.
- Global `isNaN()` first converts its argument to a number, then checks whether the result is `NaN`.
- Returns a Boolean, not the converted number.

```js
console.log(isNaN("Hello")); // true
console.log(isNaN(123));     // false
console.log(isNaN("123"));   // false
console.log(isNaN(""));      // false
console.log(typeof NaN);     // number
```

Technical clarification — `Number.isNaN()`:

- Checks whether the supplied value is actually `NaN`, without implicit conversion.

```js
console.log(Number.isNaN("Hello"));         // false
console.log(Number.isNaN(Number("Hello"))); // true
```

## 21. Decimal Formatting — `toFixed()`

- Formats a number with a specified number of decimal places.
- Syntax: `number.toFixed(digits)`.
- Rounds the value and adds trailing zeros when necessary.
- Returns a **string**, not a number.
- Useful for displaying prices and monetary amounts.

```js
let price = 112.609878;
console.log(price.toFixed(2)); // "112.61"
console.log(price.toFixed(0)); // "113"
console.log((25).toFixed(2));  // "25.00"
console.log(typeof price.toFixed(2)); // string
```

- Calling `toFixed()` on a string throws a `TypeError`; convert it first.

```js
let price = "112.609878";
console.log(Number(price).toFixed(2)); // "112.61"
```

- Technical clarification: binary floating-point representation can affect rounding in some cases. Formatting is not a guarantee of exact decimal arithmetic.

## 22. Properties, Methods and Functions

| Type | Examples | Usage |
|---|---|---|
| String property | `length` | `str.length` |
| String methods | `trim()`, `slice()`, `includes()` | `str.trim()` |
| Number instance method | `toFixed()` | `price.toFixed(2)` |
| Conversion functions | `Number()`, `String()` | `Number(value)` |
| Global parsing/validation functions | `parseInt()`, `parseFloat()`, `isNaN()` | `parseInt(value, 10)` |

- Primitive strings and numbers can access methods through JavaScript's automatic temporary wrapping behavior; they are not themselves objects.
- String methods do not mutate the original string. Store the returned value when needed.
- Search methods such as `includes()`, `startsWith()` and `endsWith()` return Booleans; `indexOf()` returns a number; `split()` returns an array.
