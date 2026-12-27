# JavaScript Class 10 — Date, Math and Sets

> Core lecture: Date and Math. Sets were announced but not taught in the supplied transcript; the Set chapter is supplemental. Sections marked Extension go beyond the lecture. Examples use fixed dates where predictable output is useful.

## 1. The Date object

- `Date` is a built-in constructor for representing an instant in time.
- Internally a Date stores a Number: milliseconds since 1970-01-01T00:00:00Z (the Unix epoch).
- Dates before the epoch have negative timestamps. The supported range is ±8.64 × 10¹⁵ milliseconds.
- Local getters use the runtime's time zone; UTC getters use Coordinated Universal Time. A Date does not store a named time zone.
- The current time comes from the host system clock, which can be incorrect or adjusted.
- A Date instance is a snapshot, not a continuously updating clock.

```js
const today = new Date();
console.log(today); // Current date and time; display depends on environment
console.log(typeof today); // object
console.log(today instanceof Date); // true
```

### Creating dates (Extension)

| Syntax | Meaning |
|---|---|
| `new Date()` | Current instant |
| `new Date(0)` | Unix epoch |
| `new Date(2026, 6, 1)` | July 1, 2026, local midnight |
| `new Date(2026, 6, 1, 20, 35, 50)` | Local date and time |
| `new Date("2026-07-01T12:00:00Z")` | Explicit UTC instant |
| `new Date(existingDate)` | Independent copy |
| `Date()` | Current local date/time as a string, not an object |

- Numeric constructor arguments: year, monthIndex, day (default 1), hours, minutes, seconds, milliseconds (default 0).
- Months are zero-indexed: January = 0, December = 11.
- Numeric years 0–99 are interpreted as 1900–1999 in the multi-argument constructor and `Date.UTC()`.
- ISO date-only strings such as `2026-07-01` are interpreted as UTC; ISO date-time strings without an offset are interpreted as local time.
- Prefer standardized ISO strings with an explicit offset for instants. Avoid ambiguous strings such as `01/07/2026`.

```js
console.log(new Date(0).toISOString()); // 1970-01-01T00:00:00.000Z
console.log(new Date("2026-07-01T18:00:00+05:30").toISOString());
// 2026-07-01T12:30:00.000Z
```

## 2. Date getter methods

```js
const today = new Date(2026, 6, 1, 20, 35, 50, 123);
```

| Method | Meaning | Example result |
|---|---|---:|
| `getFullYear()` | Four-digit year | 2026 |
| `getMonth()` | Month index (0–11) | 6 |
| `getDate()` | Day of month (1–31) | 1 |
| `getDay()` | Weekday index (0–6) | 3 |
| `getHours()` | Hour (0–23) | 20 |
| `getMinutes()` | Minute (0–59) | 35 |
| `getSeconds()` | Second (0–59) | 50 |
| `getMilliseconds()` | Millisecond (0–999) | 123 |
| `getTime()` | Epoch milliseconds | Depends on local zone |
| `getTimezoneOffset()` | UTC minus local time, in minutes | -330 in India |

- `getDate()` and `getDay()` are different: date of month versus weekday.
- `getMonth() + 1` gives the human-readable month number, not the array index.
- Avoid deprecated `getYear()`; use `getFullYear()`.
- Correct method names are `getMinutes()` and `getMonth()`, not `getFullMinutes()` or `getMonths()`.

## 3. Month and weekday names

```js
const months = ["January", "February", "March", "April", "May", "June",
  "July", "August", "September", "October", "November", "December"];
const days = ["Sunday", "Monday", "Tuesday", "Wednesday", "Thursday",
  "Friday", "Saturday"];
const today = new Date(2026, 6, 1);
console.log(months[today.getMonth()]); // July
console.log(days[today.getDay()]); // Wednesday
```

- Do not add 1 when using `getMonth()` as an array index.
- Sunday is index 0; Wednesday is index 3.

## 4. Formatting dates and times

```js
const d = new Date(2026, 6, 1, 8, 5, 9);
const pad = n => String(n).padStart(2, "0");
console.log(`${pad(d.getDate())}-${pad(d.getMonth() + 1)}-${d.getFullYear()}`);
// 01-07-2026
console.log(`${pad(d.getHours())}:${pad(d.getMinutes())}:${pad(d.getSeconds())}`);
// 08:05:09
```

- Template literals combine date components into custom strings.
- `padStart(2, "0")` adds a leading zero when necessary.

### Built-in formatting (Extension)

| Method | Purpose |
|---|---|
| `toString()` | Local date/time representation |
| `toDateString()` | Local date portion |
| `toTimeString()` | Local time portion |
| `toISOString()` | Standard UTC ISO representation |
| `toUTCString()` | UTC human-readable representation |
| `toLocaleString()` | Locale-sensitive date and time |
| `toLocaleDateString()` | Locale-sensitive date |
| `toLocaleTimeString()` | Locale-sensitive time |
| `toJSON()` | ISO string, or null for invalid date |

```js
const instant = new Date("2026-07-01T12:30:00Z");
const formatter = new Intl.DateTimeFormat("en-IN", {
  timeZone: "Asia/Kolkata", weekday: "long", day: "numeric",
  month: "long", year: "numeric", hour: "numeric", minute: "2-digit",
  hour12: true
});
console.log(formatter.format(instant));
// July 1, 2026, Wednesday, 6:00 pm (ordering/punctuation may vary)
```

- Use `Intl.DateTimeFormat` for localization rather than manually translating month names.
- IANA zone identifiers such as `Asia/Kolkata` express a time zone, not merely a fixed offset.
- Reuse a formatter when formatting many dates.
- `formatToParts()` returns labeled components; `formatRange()` formats a range.

## 5. UTC, timestamps and validation (Extension)

```js
const d = new Date("2026-07-01T23:30:00Z");
console.log(d.getUTCDate()); // 1
console.log(d.getUTCHours()); // 23
console.log(Date.UTC(1970, 0, 1)); // 0
console.log(Date.parse("1970-01-01T00:00:00Z")); // 0
console.log(Date.now()); // Current epoch milliseconds
```

- UTC getter counterparts: `getUTCFullYear`, `getUTCMonth`, `getUTCDate`, `getUTCDay`, `getUTCHours`, `getUTCMinutes`, `getUTCSeconds`, `getUTCMilliseconds`.
- `Date.now()` and `Date.parse()` return numbers, not Date objects.
- Unix timestamps from some APIs use seconds: multiply by 1000 before passing to Date.
- `valueOf()` returns the same timestamp as `getTime()`.

```js
const invalid = new Date("not a date");
console.log(Number.isNaN(invalid.getTime())); // true
console.log(invalid.toString()); // Invalid Date
// invalid.toISOString() throws RangeError
```

- Invalid dates are still Date objects. Check their timestamps.
- Numeric constructors normalize overflow rather than always rejecting invalid calendar input.

```js
console.log(new Date(2026, 1, 30).getMonth()); // 2 (March)
```

- For strict input validation, check year/month/day against the resulting components, or use a calendar-aware library.

## 6. Date setters and calendar arithmetic (Extension)

| Setter | Changes |
|---|---|
| `setFullYear(year, month?, day?)` | Year and optional month/day |
| `setMonth(month, day?)` | Month and optional day |
| `setDate(day)` | Day of month |
| `setHours(h, m?, s?, ms?)` | Time components |
| `setMinutes(m, s?, ms?)` | Minutes |
| `setSeconds(s, ms?)` | Seconds |
| `setMilliseconds(ms)` | Milliseconds |
| `setTime(timestamp)` | Entire instant |

- Setters mutate the Date and return the updated timestamp.
- UTC variants exist for all component setters (`setUTCFullYear()`, `setUTCMonth()`, etc.). There is no `setDay()`.
- `const` prevents reassignment, not object mutation.

```js
const original = new Date(2026, 6, 1);
const next = new Date(original);
next.setDate(next.getDate() + 7);
console.log(next.getDate()); // 8
console.log(original.getDate()); // 1
```

### Month-end and leap years

```js
const daysInMonth = (year, monthIndex) =>
  new Date(year, monthIndex + 1, 0).getDate();
console.log(daysInMonth(2024, 1)); // 29
console.log(daysInMonth(2026, 1)); // 28
```

- Day 0 means the final day of the previous month.
- Adding a month to January 31 can overflow into March. Decide whether to clamp to the last day of the target month.
- Adding 24 hours is not always equivalent to advancing one local calendar day in zones with daylight saving time.
- Gregorian leap year: divisible by 4, except centuries unless divisible by 400.

## 7. Comparing dates and calculating durations

```js
const a = new Date("2026-07-01T00:00:00Z");
const b = new Date("2026-07-02T00:00:00Z");
console.log(b > a); // true
console.log(b - a); // 86400000
console.log(a === new Date(a)); // false (different objects)
console.log(a.getTime() === new Date(a).getTime()); // true
```

| Unit | Milliseconds |
|---|---:|
| Second | 1000 |
| Minute | 60000 |
| Hour | 3600000 |
| 24-hour duration | 86400000 |

- Subtraction returns elapsed milliseconds. Addition with a Date can produce string concatenation; add to its timestamp instead.
- Validate dates before comparison: invalid timestamps are NaN.

## 8. Age calculator

Lecture approach (approximate age):

```js
const birthYear = 2000;
console.log(2026 - birthYear); // 26
```

- Year subtraction can overestimate age by one before the birthday.
- Browser `prompt()` returns a string or null; validate before conversion.

Exact completed years (Extension):

```js
function ageInYears(birth, today = new Date()) {
  if (!Number.isFinite(birth.getTime()) || !Number.isFinite(today.getTime()) || birth > today) {
    throw new RangeError("Invalid birth date or reference date");
  }
  let age = today.getFullYear() - birth.getFullYear();
  if (today.getMonth() < birth.getMonth() ||
      (today.getMonth() === birth.getMonth() && today.getDate() < birth.getDate())) {
    age--;
  }
  return age;
}
console.log(ageInYears(new Date(2000, 11, 10), new Date(2026, 6, 1))); // 25
```

- This uses local calendar dates and treats a February 29 birthday as reached on March 1 in non-leap years. Legal rules can differ.

## 9. Offer expiration and countdowns

```js
const expiry = new Date("2026-07-10T00:00:00+05:30");
const now = new Date("2026-07-01T12:00:00+05:30");
console.log(now >= expiry ? "Offer expired" : "Offer active"); // Offer active
```

- `>=` makes the offer expire at the exact deadline.
- Midnight at July 10 means the offer is no longer active during July 10. Use July 11 midnight if July 10 is included.
- Real payment, OTP and offer deadlines must be enforced by the server, not the user's clock.

### Countdown calculation (Extension)

```js
function remainingTime(deadline, now = Date.now()) {
  const total = Math.max(0, Math.floor((deadline.getTime() - now) / 1000));
  return {
    days: Math.floor(total / 86400),
    hours: Math.floor(total / 3600) % 24,
    minutes: Math.floor(total / 60) % 60,
    seconds: total % 60
  };
}
const newYear = new Date(2027, 0, 1);
console.log(remainingTime(newYear)); // Depends on current time
```

- Days here mean 24-hour durations, not calendar-day differences.
- Use `Math.ceil()` instead of floor if displaying remaining whole seconds rounded upward.

## 10. Live clock and timers

```js
function showClock() {
  console.log(new Date().toLocaleTimeString("en-IN"));
}
showClock();
const timerId = setInterval(showClock, 1000);
// Later: clearInterval(timerId);
```

- `setInterval(callback, delay)` schedules repeated execution; `clearInterval(id)` cancels it.
- `setTimeout(callback, delay)` schedules one execution; `clearTimeout(id)` cancels it.
- Timers are host APIs, not Date methods. Delays are minimum scheduling delays, not guarantees.
- Create a new Date inside each callback. Updating a previously created Date is not automatic.
- Browser DOM preview: replace the console line with `document.getElementById("clock").textContent = new Date().toLocaleTimeString();` and include `<p id="clock"></p>` before the script.
- Do not decrement a countdown blindly each tick: recompute from the deadline to avoid drift.
- `performance.now()` is a monotonic high-resolution clock for elapsed-time measurement, unlike the adjustable wall clock `Date.now()`.

## 11. Modern date handling (Extension)

- Store instants as UTC timestamps or ISO strings; format in the user's zone when displaying.
- A birthday or booking date without a time is a calendar date, not necessarily an instant.
- Temporal is a modern date/time API with distinct types such as `Temporal.Instant`, `Temporal.PlainDate`, `Temporal.ZonedDateTime` and `Temporal.Duration`. Check runtime support or use a compatible polyfill.
- Libraries such as date-fns and Luxon can simplify calendar arithmetic and formatting.
- Relative labels such as “2 minutes ago” can be generated with `Intl.RelativeTimeFormat` after calculating the difference and choosing a unit.

```js
const rtf = new Intl.RelativeTimeFormat("en", { numeric: "auto" });
console.log(rtf.format(-2, "minute")); // 2 minutes ago
console.log(rtf.format(-1, "day")); // yesterday
```

---

# Part II — Math

## 12. The Math object

- `Math` is a built-in namespace object containing static mathematical constants and functions.
- It is not a constructor: `new Math()` throws TypeError.
- `Math` is case-sensitive and is not a reserved keyword.
- Math methods work with Number values, not BigInt. Many coerce arguments to numbers.

| Constant | Meaning | Approximate value |
|---|---|---:|
| `Math.PI` | π | 3.14159 |
| `Math.E` | Euler's number | 2.71828 |
| `Math.LN2` | Natural logarithm of 2 | 0.69315 |
| `Math.LN10` | Natural logarithm of 10 | 2.30259 |
| `Math.LOG2E` | Base-2 logarithm of e | 1.44270 |
| `Math.LOG10E` | Base-10 logarithm of e | 0.43429 |
| `Math.SQRT2` | Square root of 2 | 1.41421 |
| `Math.SQRT1_2` | Square root of 1/2 | 0.70711 |

- Constants are properties, not methods: `Math.PI`, not `Math.PI()`.

```js
const radius = 5;
console.log(Math.PI * radius ** 2); // 78.53981633974483
```

## 13. Rounding methods

| Method | Rule | 9.1 | 9.9 | -9.1 | -9.5 |
|---|---|---:|---:|---:|---:|
| `Math.round(x)` | Nearest integer; ties toward +Infinity | 9 | 10 | -9 | -9 |
| `Math.floor(x)` | Greatest integer ≤ x | 9 | 9 | -10 | -10 |
| `Math.ceil(x)` | Smallest integer ≥ x | 10 | 10 | -9 | -9 |
| `Math.trunc(x)` | Remove fractional part | 9 | 9 | -9 | -9 |

- `floor` is not simply removing decimals for negative numbers.
- `ceil` and `floor` leave exact integers unchanged.
- `round(-0.5)` returns negative zero; `Object.is(Math.round(-0.5), -0)` is true.
- `Math.round(110)` returns 110, not 100. To round to a multiple, scale first.

```js
console.log(Math.round(199 / 100) * 100); // 200
console.log(Math.floor(110 / 100) * 100); // 100
console.log(Math.ceil(110 / 100) * 100); // 200
console.log(Math.ceil(101 / 10)); // 11 pages for 101 items, 10 per page
```

### Decimal precision (Extension)

```js
console.log((12.345).toFixed(2)); // "12.35" (string)
console.log(Math.round(12.345 * 100) / 100); // 12.35 (number)
console.log(0.1 + 0.2); // 0.30000000000000004
```

- Number uses IEEE 754 binary floating point; decimal rounding can be surprising (e.g. 1.005).
- Scaling and rounding are useful for approximate calculations, not guaranteed exact decimal arithmetic.
- For money, use integer minor units (paise/cents) where appropriate or a decimal arithmetic library. Define the rounding policy explicitly.
- `Number.EPSILON` is the gap between 1 and the next representable number; it is not a universal error tolerance.

## 14. Absolute value, sign, powers and roots

```js
console.log(Math.abs(-7.8)); // 7.8
console.log(Math.abs(7.8)); // 7.8
console.log(Math.sign(-7)); // -1
console.log(Math.sign(0)); // 0
console.log(Math.sign(7)); // 1
console.log(Math.pow(2, 5)); // 32
console.log(2 ** 5); // 32
console.log(Math.sqrt(64)); // 8
console.log(Math.sqrt(-1)); // NaN
console.log(Math.cbrt(-27)); // -3
console.log(Math.hypot(3, 4)); // 5
```

- `abs` gives magnitude (distance from zero), not a sign toggle.
- `pow(base, exponent)` is exponentiation; negative exponents represent reciprocals.
- `sqrt` gives the nonnegative square root for nonnegative inputs.
- `cbrt` gives the real cube root, including negative inputs.
- `hypot` computes the square root of the sum of squares, useful for distances.

## 15. Minimum and maximum

```js
console.log(Math.max(10, 20, 36, 89)); // 89
console.log(Math.min(10, 20, 36, 89)); // 10
const prices = [1000, 6789, 999, 879];
console.log(Math.max(...prices)); // 6789
console.log(Math.min(...prices)); // 879
```

- Spread syntax `...` expands array elements into individual arguments.
- `Math.max([1, 2])` is NaN, not 2.
- `Math.max()` returns -Infinity; `Math.min()` returns Infinity.
- A NaN argument makes either result NaN.
- For huge arrays avoid spreading into function arguments; use a loop or reduce.

```js
const maximum = prices.reduce((best, value) => Math.max(best, value), -Infinity);
console.log(maximum); // 6789
const clamp = (value, min, max) => Math.min(max, Math.max(min, value));
console.log(clamp(120, 0, 100)); // 100
```

## 16. Random numbers

- `Math.random()` returns a pseudorandom Number in [0, 1): 0 is possible, 1 is excluded.
- Repeated calls can produce the same result; randomness does not guarantee uniqueness.
- Multiplying by 10 gives a value in [0, 10), not up to 10.9.

```js
console.log(Math.floor(Math.random() * 10)); // integer 0–9
console.log(Math.floor(Math.random() * 10) + 1); // integer 1–10
```

### General inclusive integer formula

```js
function randomInt(min, max) {
  return Math.floor(Math.random() * (max - min + 1)) + min;
}
console.log(randomInt(5, 15)); // integer 5–15
console.log(randomInt(1, 6)); // dice roll
```

- Formula assumes ordered integer bounds and a reasonably sized range. Floating-point precision limits very large ranges.
- For ordinary random decimal ranges use `Math.random() * (max - min) + min`.
- Do not use `Math.round()` for uniform integer selection: endpoint buckets have different widths.

### Random selection and shuffle (Extension)

```js
const colors = ["red", "blue", "green"];
console.log(colors[Math.floor(Math.random() * colors.length)]);
function shuffle(array) {
  const copy = [...array];
  for (let i = copy.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [copy[i], copy[j]] = [copy[j], copy[i]];
  }
  return copy;
}
```

- Fisher–Yates shuffle selects from the remaining elements at each step.
- Avoid `array.sort(() => Math.random() - 0.5)`; it is biased and violates comparator consistency.
- An empty array has no selectable element.

## 17. OTP demonstration and secure randomness

Lecture demonstration only:

```js
const demoCode = Math.floor(Math.random() * 9000) + 1000;
console.log(demoCode); // 1000–9999
```

- There are 9000 four-digit integers from 1000 to 9999.
- A code string can include leading zeros: `String(randomInt(0, 9999)).padStart(4, "0")`.
- **Never use Math.random for real OTPs, passwords, session tokens or cryptographic keys.**
- Use a cryptographically secure random generator. In Node.js, `crypto.randomInt` avoids modulo bias.

```js
// Node.js ES module
import { randomInt } from "node:crypto";
const code = String(randomInt(0, 1000000)).padStart(6, "0");
```

- Upper bound of Node's `randomInt` is exclusive.
- Browsers provide `crypto.getRandomValues()` and `crypto.randomUUID()` in supported environments; use rejection sampling for unbiased bounded integers.
- Real authentication also requires server-side verification, expiration, rate limits, single-use enforcement and protection against logging or exposing codes.

## 18. Additional Math methods (Extension)

| Method | Meaning | Example |
|---|---|---|
| `exp(x)` | e raised to x | `Math.exp(0)` → 1 |
| `expm1(x)` | eˣ − 1, accurate near zero | `Math.expm1(0)` → 0 |
| `log(x)` | Natural logarithm | `Math.log(1)` → 0 |
| `log2(x)` | Base-2 logarithm | `Math.log2(8)` → 3 |
| `log10(x)` | Base-10 logarithm | `Math.log10(1000)` → 3 |
| `log1p(x)` | ln(1+x), accurate near zero | `Math.log1p(0)` → 0 |
| `sin(x)`, `cos(x)`, `tan(x)` | Trigonometry in radians | `Math.sin(Math.PI/2)` → 1 |
| `asin(x)`, `acos(x)`, `atan(x)` | Inverse trigonometry | `Math.atan(1)` → π/4 |
| `atan2(y,x)` | Direction angle with quadrant | `Math.atan2(1,0)` → π/2 |
| `sinh(x)`, `cosh(x)`, `tanh(x)` | Hyperbolic functions | `Math.cosh(0)` → 1 |
| `asinh(x)`, `acosh(x)`, `atanh(x)` | Inverse hyperbolic functions | `Math.acosh(1)` → 0 |
| `fround(x)` | Round to 32-bit float precision | `Math.fround(1.5)` → 1.5 |
| `imul(a,b)` | Signed 32-bit integer multiplication | `Math.imul(3,4)` → 12 |
| `clz32(x)` | Leading zero bits in unsigned 32-bit representation | `Math.clz32(1)` → 31 |

- `Math.f16round()` rounds to half-precision floating point in supporting runtimes.
- Convert degrees to radians: `degrees * Math.PI / 180`; radians to degrees: `radians * 180 / Math.PI`.
- Logarithm of zero is -Infinity; logarithm of a negative real number is NaN.
- Inverse sine and cosine accept real inputs between -1 and 1.
- `Math.sqrt("64")` returns 8 through coercion, but explicit validation is preferable.

---

# Part III — Sets (Supplemental chapter)

## 19. Set fundamentals

- A Set is an ES2015 collection of unique values, in insertion order.
- Values can be primitives or object references.
- Sets are iterable but have no numeric indexing or `length` property.
- Use `size` for the number of elements.

```js
const values = new Set([1, 2, 2, 3]);
console.log([...values]); // [1, 2, 3]
console.log(values.size); // 3
```

| Operation | Return value |
|---|---|
| `new Set(iterable)` | New Set |
| `add(value)` | Same Set (chainable) |
| `has(value)` | Boolean |
| `delete(value)` | Boolean indicating removal |
| `clear()` | undefined |
| `size` | Number of unique values |

```js
const skills = new Set();
skills.add("HTML").add("CSS").add("JavaScript");
skills.add("HTML");
console.log(skills.has("CSS")); // true
console.log(skills.delete("CSS")); // true
console.log(skills.size); // 2
skills.clear();
console.log(skills.size); // 0
```

## 20. Equality and uniqueness

- Set uses SameValueZero equality: NaN equals NaN, +0 and -0 are treated as the same, other primitive values compare without coercion.
- `1` and `"1"` are distinct. Strings are case-sensitive.
- Objects compare by identity, not by their properties.

```js
console.log(new Set([NaN, NaN, 0, -0, 1, "1"]).size); // 4
const a = { id: 1 };
console.log(new Set([a, a, { id: 1 }]).size); // 2
```

- To deduplicate objects by a property, track that property separately.

```js
const users = [{id: 1, name: "Dev"}, {id: 1, name: "Dev"}, {id: 2, name: "Rahul"}];
const seen = new Set();
const unique = users.filter(user => {
  if (seen.has(user.id)) return false;
  seen.add(user.id);
  return true;
});
console.log(unique.length); // 2
```

## 21. Iteration and conversion

```js
const set = new Set(["HTML", "CSS"]);
for (const value of set) console.log(value);
set.forEach((value, sameValue, originalSet) => console.log(value));
console.log([...set]); // ["HTML", "CSS"]
console.log(Array.from(set)); // ["HTML", "CSS"]
console.log([...set.entries()]); // [["HTML", "HTML"], ["CSS", "CSS"]]
```

- `values()` and `keys()` both return value iterators.
- `entries()` yields `[value, value]` pairs for compatibility with Map.
- `forEach` receives value, the same value again, and the Set; it does not receive an array index.
- Set has no built-in `map`, `filter` or `reduce`. Convert to an array first.

```js
const doubled = new Set([...new Set([1, 2, 3])].map(n => n * 2));
console.log([...doubled]); // [2, 4, 6]
```

## 22. Set mathematics

```js
const a = new Set([1, 2, 3]);
const b = new Set([3, 4, 5]);
```

| Operation | Modern method | Result |
|---|---|---|
| Union | `a.union(b)` | 1,2,3,4,5 |
| Intersection | `a.intersection(b)` | 3 |
| Difference | `a.difference(b)` | 1,2 |
| Symmetric difference | `a.symmetricDifference(b)` | 1,2,4,5 |
| Subset test | `a.isSubsetOf(b)` | false |
| Superset test | `a.isSupersetOf(b)` | false |
| Disjoint test | `a.isDisjointFrom(b)` | false |

- These modern methods do not mutate the original sets. Check runtime compatibility.
- They accept set-like arguments with `size`, `has()` and `keys()`; arrays are not set-like for these methods.

### Compatible implementations

```js
const union = new Set([...a, ...b]);
const intersection = new Set([...a].filter(x => b.has(x)));
const difference = new Set([...a].filter(x => !b.has(x)));
const symmetric = new Set([...a].filter(x => !b.has(x))
  .concat([...b].filter(x => !a.has(x))));
const subset = [...a].every(x => b.has(x));
const superset = [...b].every(x => a.has(x));
const disjoint = ![...a].some(x => b.has(x));
```

## 23. Array vs Set vs Map vs WeakSet

| Feature | Array | Set | Map | WeakSet |
|---|---|---|---|---|
| Stores | Ordered elements | Unique values | Key-value pairs | Weakly held objects / eligible symbols |
| Duplicates | Allowed | No | Unique keys | No |
| Access | Index | Membership | Key | Membership |
| Count | length | size | size | Not available |
| Iterable | Yes | Yes | Yes | No |

- Set membership is typically faster than repeatedly scanning a large array. The specification requires average sublinear access, not guaranteed constant time.
- Creating a Set costs time and memory; arrays remain suitable for ordered data, duplicates and index access.
- WeakSet supports objects and, in modern runtimes, non-registered symbols. It does not prevent garbage collection of its members. It has `add`, `has`, `delete`, but no iteration or `clear`.
- Map is useful when each unique key must be associated with a value, e.g. product ID to product data.
- JSON does not directly serialize Set contents: use `JSON.stringify([...set])` and reconstruct with `new Set(JSON.parse(json))` for JSON-compatible values.

## 24. Practical integration

### Unique visitors and analytics

```js
const visitorIds = [101, 102, 101, 103];
console.log(new Set(visitorIds).size); // 3
```

### Unique sale categories and discounted prices

```js
const products = [
  {category: "Tech", price: 1000},
  {category: "Tech", price: 2000},
  {category: "Books", price: 300}
];
const categories = [...new Set(products.map(p => p.category))];
const discounted = products.map(p => Math.round(p.price * 0.9));
console.log(categories); // ["Tech", "Books"]
console.log(discounted); // [900, 1800, 270]
```

## 25. Key technical distinctions

| Concept | Important distinction |
|---|---|
| Date vs timestamp | Object vs numeric instant |
| `getDay()` vs `getDate()` | Weekday vs day of month |
| Local vs UTC | Calendar representation differs; instant remains the same |
| Date equality | Compare timestamps, not object identity |
| Timer vs Date | Scheduling vs representing time |
| `floor` vs `trunc` | Toward negative infinity vs toward zero |
| `round` vs `toFixed` | Integer Number vs formatted decimal string |
| Random vs secure random | Simulation/UI vs security-sensitive generation |
| Set vs array | Unique membership vs indexed sequence |
| Set vs object equality | Reference identity, not structural comparison |

## Further technical references (Extension)

- [MDN: Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)
- [MDN: Math](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math)
- [MDN: Set](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)
- [MDN: Intl.DateTimeFormat](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat)
- [MDN: Temporal](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Temporal)
- [Node.js: Crypto](https://nodejs.org/api/crypto.html)

