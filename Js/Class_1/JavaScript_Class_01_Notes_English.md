# JavaScript — Class 01
## Introduction, Execution Fundamentals and Node.js

> Full Stack Web Development with AI | Beginner-friendly English notes

These notes reconstruct the supplied Hindi lecture in English, removing repetition and classroom chatter. Technical clarifications and supplementary practice are explicitly marked. This is a study guide, not a verbatim translation.

## 1. Learning objectives

By the end of this class, you should be able to explain JavaScript, describe its history, distinguish synchronous and asynchronous execution, identify browser engines, connect a JavaScript file to HTML, install Node.js and execute scripts from a terminal.

The instructor expects the JavaScript series to last approximately one month and emphasizes writing code rather than merely watching tutorials.

## 2. What is JavaScript?

**JavaScript (JS)** is a programming language used to add logic, functionality and interactivity to websites. It is often described as a lightweight scripting language. It can execute in browsers on the client side and outside browsers using environments such as Node.js.

| Technology | Responsibility | Example |
|---|---|---|
| HTML | Structure | A button or form |
| CSS | Presentation | Button color and spacing |
| JavaScript | Behavior and logic | What happens when the button is clicked |

Imagine a login form. HTML creates the input fields, CSS makes them visually appealing, and JavaScript can check whether the fields are filled before submission.

### Features discussed in class

- Single-threaded execution of ordinary JavaScript code.
- Synchronous execution by default, with support for asynchronous operations.
- Event-driven programming: code can respond to events such as clicks.
- Prototype-based object-oriented programming.
- Support across modern browsers.
- A large ecosystem of reusable packages and development tools.

**Technical clarification:** JavaScript is a general-purpose programming language, not exclusively a client-side scripting language. Its speed depends on the engine, workload and implementation.

## 3. History of JavaScript

| Event | Detail |
|---|---|
| Creation | 1995 |
| Creator | Brendan Eich |
| Company | Netscape |
| Initial prototype | Created in approximately ten days |
| Original name | Mocha |
| Subsequent name | LiveScript |
| Final name | JavaScript |

The lecture explains that the final name was associated with the popularity of Java at the time. Java and JavaScript are nevertheless separate languages.

```text
Mocha → LiveScript → JavaScript
```

The ten-day story refers to the initial implementation, not the entire modern language.

## 4. ECMAScript and ES6

**ECMAScript (ES)** is the standardized specification on which JavaScript is based. Different editions introduce language improvements.

The instructor mentions ES1, ES2 and particularly ES6, also called ECMAScript 2015. ES6 was a major milestone because it introduced many features that make modern JavaScript easier to write.

| ES6 feature mentioned | Purpose (supplementary preview) |
|---|---|
| `let` | Declares a block-scoped variable |
| `const` | Declares a block-scoped binding that cannot be reassigned |
| Arrow functions | A concise function syntax |
| Promises | Represent eventual completion or failure of an asynchronous operation |
| Destructuring | Extracts values from arrays or properties from objects |

These features were introduced by name, not taught in depth. Do not worry about mastering their syntax in this class.

## 5. Java vs JavaScript

| Java | JavaScript |
|---|---|
| Separate general-purpose language | Separate general-purpose language |
| Class-based object-oriented model | Prototype-based object model |
| Commonly compiled to JVM bytecode | Executed by JavaScript engines, often using just-in-time compilation |
| Supports multithreaded programs | Ordinary execution within one JavaScript agent uses one main execution thread |
| Commonly used in backend and enterprise applications | Commonly used in web interfaces and Node.js applications |

**Technical clarification:** The instructor contrasts compiled Java with scripting JavaScript. Modern JavaScript engines can compile code too, and JavaScript supports object-oriented programming. The languages are not simply different versions of each other.

## 6. Where JavaScript is used

- **Frontend:** interactive buttons, form validation, animations, dynamic page updates and browser storage.
- **Backend:** servers, APIs, database connections, authentication and authorization through Node.js and related tools.
- **Mobile applications:** React Native.
- **Desktop applications:** Electron; the instructor cites VS Code and Slack as examples.
- **Games and AI-enabled applications:** logic and interfaces.

React, Angular and Vue are frontend technologies mentioned in the lecture. JavaScript fundamentals are important before learning them.

An **API** (Application Programming Interface) allows software components to communicate. For example, a website may request information from a server and display the result. The DOM, APIs, browser storage and JWT-based authentication were mentioned as future topics, not fully demonstrated.

## 7. JavaScript engines

A JavaScript engine is software that parses and executes JavaScript code.

| Browser | JavaScript engine |
|---|---|
| Google Chrome | V8 |
| Mozilla Firefox | SpiderMonkey |
| Safari | JavaScriptCore |
| Microsoft Edge (Chromium) | V8 |

The instructor uses Chrome for the demonstrations.

**Technical clarification:** The developer tools Console is an interface for entering code and viewing messages. It is not itself the V8 engine. V8 executes JavaScript behind the scenes.

## 8. Single-threaded execution

A **thread** is a sequence of execution. Ordinary JavaScript code runs one task at a time on its main execution thread.

### Class example

```js
console.log("Step 1");
console.log("Step 2");
console.log("Step 3");
```

Output:

```text
Step 1
Step 2
Step 3
```

The first statement completes before the second statement executes, followed by the third.

### What happens when an error occurs?

```js
console.log("Step 1");
console.log(hello);
console.log("Step 3");
console.log("Step 4");
```

Expected result, assuming `hello` has not been declared:

```text
Step 1
ReferenceError: hello is not defined
```

The remaining statements in this execution do not run because the error is unhandled.

**Technical clarification:** A runtime error and a syntax error are different. A syntax error may prevent the entire script from executing. An unhandled runtime error stops the current execution path, not necessarily every script or future event in the application. Error handling is a separate topic. Single-threaded does not mean the browser or Node.js has only one operating-system thread.

## 9. Synchronous execution

**Synchronous execution** means an operation completes before the next dependent statement continues.

The instructor uses a morning routine:

```text
Wake up → Brush teeth → Eat breakfast
```

```js
console.log("Wake up");
console.log("Brush your teeth");
console.log("Eat breakfast");
```

Output:

```text
Wake up
Brush your teeth
Eat breakfast
```

Another analogy is a printer processing pages sequentially. A slow synchronous operation can block later work on the same thread.

## 10. Asynchronous execution

**Asynchronous execution** allows a program to initiate an operation and continue with other work without waiting for that operation to finish immediately.

### Coffee-machine analogy from class

1. Wake up.
2. Start the coffee machine.
3. Read the newspaper while the coffee is being prepared.
4. Drink the coffee when it is ready.

The waiting period does not prevent you from reading the newspaper.

### Timer demonstration (reconstructed code)

```js
console.log("Wake up");

setTimeout(() => {
    console.log("Coffee is ready");
}, 3000);

console.log("Read newspaper");
```

Output:

```text
Wake up
Read newspaper
Coffee is ready
```

The final message appears after approximately three seconds, provided the runtime can execute the callback then.

### Understanding the code

- `setTimeout()` schedules a function for later execution.
- `3000` is the delay in milliseconds (three seconds).
- `() => { ... }` is an arrow function used here as a callback.
- A callback is a function supplied to be executed by another operation.
- The newspaper message runs immediately because scheduling the timer does not block the next statement.

### Supplementary conceptual timeline

```text
Main JavaScript thread: Wake up → Schedule timer → Read newspaper
Runtime timer:                     Wait approximately 3 seconds
Main JavaScript thread:                              Coffee is ready
```

The runtime manages the timer. When the delay has elapsed and the execution thread is available, the callback can execute. The detailed event loop mechanism is beyond this lecture.

### Asynchronous error demonstration

```js
console.log("Wake up");
setTimeout(() => {
    console.log(hello);
}, 3000);
console.log("Read newspaper");
```

Assuming `hello` is undefined as an identifier, the first and third messages appear before the delayed callback produces a ReferenceError.

**Important technical clarification:** Asynchronous programming does not automatically skip errors or make JavaScript multithreaded. It allows work to be scheduled without blocking the current execution. The delayed error occurs when its callback executes. In Node.js an uncaught exception can terminate the process.

## 11. Synchronous vs asynchronous — revision table

| Synchronous | Asynchronous |
|---|---|
| Completes the current operation before proceeding | Can schedule an operation and proceed without waiting |
| Slow work can block the execution thread | Waiting for a timer or network response need not block the thread |
| Example: consecutive console statements | Example: timer callback |
| Analogy: brush before breakfast | Analogy: read while coffee is brewing |

Single-threaded describes how execution is organized; synchronous describes the ordering and waiting behavior. They are related concepts but not synonyms.

## 12. Why learn JavaScript?

The instructor highlights browser compatibility, accessible syntax, a large developer community, reusable packages and the ability to develop many types of applications. JavaScript is especially useful because it can be used for both browser interfaces and server-side development.

A **package** is reusable code distributed for installation into a project. The lecture mentions npm, Yarn and pnpm as package-management tools; detailed package usage comes later.

**Supplementary clarification:** JavaScript often permits omitted semicolons through automatic semicolon insertion, but omission is not always harmless. Use a consistent style while learning. The lecture's package count is not included as a current statistic because it changes over time.

## 13. Running JavaScript in a browser

### Step 1 — Create the project

```text
JS-Class/
├── index.html
└── js/
    └── index.js
```

Open the project folder in VS Code.

### Step 2 — Write JavaScript

In `js/index.js`:

```js
console.log("Welcome guys. How are you?");
```

`console.log()` prints a message or value to the console. It is useful for checking program behavior and debugging.

### Step 3 — Connect JavaScript to HTML

In `index.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My First JavaScript Page</title>
</head>
<body>
    <h1>JavaScript Class 01</h1>
    <script src="js/index.js"></script>
</body>
</html>
```

The `<script>` element loads JavaScript. Its `src` attribute specifies the path to the external file. Here, the file is inside the `js` folder relative to `index.html`.

### Step 4 — View the output

1. Save both files.
2. Open `index.html` in Chrome (Live Server is also suitable).
3. Right-click the page and select Inspect.
4. Open the Console tab.
5. Find the message `Welcome guys. How are you?`.

The message appears in the developer console, not as visible text on the webpage.

### Why place the script near the closing body tag?

The lecture places the script immediately before `</body>` so that the browser can parse the preceding HTML first. A normal external script without special attributes can block HTML parsing while it loads and executes.

**Modern best practice (supplementary):** Placing scripts in the head is not inherently wrong. An external classic script can use `defer`:

```html
<script src="js/index.js" defer></script>
```

This allows HTML parsing to continue while the script downloads and executes it after parsing. Script size depends on the actual code, not simply on JavaScript being a high-level language.

## 14. Running code directly in the browser console

Open Chrome DevTools, select Console, type the following and press Enter:

```js
console.log("Hello guys");
```

Expected message:

```text
Hello guys
```

The Console may additionally show `undefined`, the return value of `console.log()`. This is not an error.

The browser console is convenient for small experiments. Use saved `.js` files for reusable programs. Opening a raw `.js` file as a browser document does not normally execute it as a webpage script.

## 15. What is Node.js?

**Node.js** is an open-source JavaScript runtime environment that allows JavaScript to run outside a web browser. It uses the V8 engine and provides additional capabilities for working with files, networks, processes and servers.

It is used to build servers, APIs, command-line tools, scripts and web applications.

| Term | Meaning |
|---|---|
| Engine | Executes JavaScript code |
| Runtime | Engine plus the surrounding facilities required to run programs |
| Node.js | JavaScript runtime outside the browser |
| npm | Package manager commonly distributed with Node.js |
| LTS | Long-Term Support |

**Technical clarification:** Node.js is not just V8 packaged as an installer; it includes additional runtime components. Open source means source code is available under an open-source license, not merely that the software is free of charge.

## 16. Installing Node.js on Windows

The instructor demonstrates a Windows installation.

1. Visit the official Node.js website: https://nodejs.org/.
2. Choose an appropriate LTS release for your operating system.
3. Select the Windows installer (`.msi`) and architecture suitable for your computer (often x64).
4. Run the installer and follow the setup wizard. Default settings are generally suitable for this beginner exercise.
5. Finish installation and open a new Command Prompt or VS Code terminal.
6. Verify installation:

```bash
node --version
```

Example output from the instructor's machine:

```text
v22.19.0
```

Your version may differ. The lecture's download version is unclear in the transcript, so it is not presented as a required version. Choose a supported LTS release rather than copying an old version number.

Supplementary check:

```bash
npm --version
```

If the command is not recognized, restart the terminal, check that Node.js is installed and ensure its executable is available on PATH. Docker is not required for the Windows installer workflow.

## 17. Using the VS Code terminal

Open **Terminal → New Terminal** in VS Code. Depending on the system, the terminal may use PowerShell, Command Prompt or Git Bash.

A terminal lets you type commands to interact with your computer. The current working directory determines where relative paths are resolved.

| Command | Purpose |
|---|---|
| `node --version` | Check Node.js version |
| `cd js` | Enter the js subfolder |
| `cd ..` | Move to the parent directory |
| `node index.js` | Execute index.js in the current directory |
| `dir` | List files in Windows Command Prompt (supplementary) |
| `ls` | List files in Git Bash or PowerShell (supplementary) |

`cd` stands for change directory. A directory is another word for a folder.

## 18. Running a JavaScript file using Node.js

Use this project structure:

```text
JS-Class/
├── index.html
├── hello.js
└── js/
    └── index.js
```

From the project root, enter the `js` folder:

```bash
cd js
node index.js
```

Output:

```text
Welcome guys. How are you?
```

No HTML file or browser is required for this console program when running it with Node.js.

### Running a file in the parent folder

Create `hello.js` in `JS-Class`:

```js
console.log("Hello guys");
```

If the terminal is currently inside `JS-Class/js`, running `node hello.js` will fail because that file is not in the current directory.

Move up one directory and run it:

```bash
cd ..
node hello.js
```

Output:

```text
Hello guys
```

**Supplementary shortcut:** You can also run `node ../hello.js` from the `js` directory, or `node js/index.js` from the project root. You do not have to enter the exact folder if you supply the correct path.

## 19. Browser vs Node.js

| Browser | Node.js |
|---|---|
| Runs JavaScript in a web environment | Runs JavaScript outside the browser |
| Output can be viewed in DevTools Console | Output can be viewed in terminal |
| External scripts commonly connected through HTML | Run a file directly using `node filename.js` |
| Provides browser APIs such as DOM | Provides server and system APIs |

Both can run the simple `console.log()` examples in this lecture. Supplementary clarification: browser-specific APIs such as `document` are not available by default in Node.js, and Node-specific file-system APIs are not ordinary browser APIs.

## 20. Common mistakes and debugging (supplementary)

| Problem | Likely cause | Solution |
|---|---|---|
| `ReferenceError: hello is not defined` | Identifier has not been declared | Use a quoted string if you mean text: `console.log("hello")` |
| `MODULE_NOT_FOUND` when running a file | Wrong path or filename | Check current directory and file location |
| `node` not recognized | Installation or PATH issue | Verify installation and reopen terminal |
| Browser console is empty | Incorrect script path or unsaved file | Save files and check `src` |
| Output not visible on page | `console.log()` writes to console | Open DevTools Console |
| Timer output appears last | Callback is scheduled for later | Trace execution order |
| `Console.log()` fails | JavaScript is case-sensitive | Use lowercase `console.log()` |

### Compiler terminology

The instructor describes a compiler as reading and executing code. More precisely, a compiler translates code into another representation, whereas execution is performed by a runtime or processor. Modern JavaScript engines use a combination of parsing, interpretation and compilation. HTML is parsed by the browser, rather than executed as JavaScript.

## 21. Practical lab (supplementary)

Create the project structure from Section 18. Run the same JavaScript file through HTML and Node.js. Then replace its contents with:

```js
console.log("Starting the program");
setTimeout(() => {
    console.log("Timer finished");
}, 3000);
console.log("Continuing the program");
```

Predict the output before running it. The expected order is Starting the program, Continuing the program, Timer finished.

### Practice exercises

1. Print your name, course and learning goal on three separate lines.
2. Recreate the morning routine example.
3. Introduce an undeclared identifier in the second statement and observe the error.
4. Fix the error and verify all messages appear.
5. Create a timer that prints a message after two seconds.
6. Place one log before and one after the timer. Predict the order.
7. Link an external script from a nested folder to HTML.
8. Run a message directly in the browser console.
9. Verify Node.js installation in VS Code.
10. Execute a file from its own folder and from the parent folder using a relative path.
11. Intentionally use an incorrect filename and fix the resulting error.
12. Explain the difference between V8, the browser console and Node.js in your own words.

## 22. Quick revision sheet

| Question | Short answer |
|---|---|
| What is JS? | A programming language for logic and interactivity |
| Who created it? | Brendan Eich |
| When? | 1995 |
| Original names? | Mocha, then LiveScript |
| ES6 year? | 2015 |
| Chrome engine? | V8 |
| Firefox engine? | SpiderMonkey |
| Safari engine? | JavaScriptCore |
| Single-threaded? | One execution thread for ordinary code within an agent |
| Synchronous? | Complete current work before continuing |
| Asynchronous? | Schedule or initiate work without blocking while waiting |
| Print a message? | `console.log()` |
| Link external JS? | `<script src="path.js"></script>` |
| Node.js? | JavaScript runtime outside the browser |
| LTS? | Long-Term Support |
| Check Node version? | `node --version` |
| Run a JS file? | `node filename.js` |
| Enter folder? | `cd foldername` |
| Move up? | `cd ..` |

## 23. Self-test questions (supplementary)

1. Define JavaScript and explain its role alongside HTML and CSS.
2. Who created JavaScript, where and when?
3. What were its previous names?
4. What is ECMAScript?
5. Why was ES6 significant?
6. Name three ES6 features mentioned in class.
7. Why are Java and JavaScript different?
8. Name four application areas of JavaScript.
9. Define a JavaScript engine.
10. Match Chrome, Firefox and Safari to their engines.
11. Explain single-threaded execution.
12. Distinguish synchronous and asynchronous execution using the coffee analogy.
13. Predict the order of messages in the timer demonstration.
14. Does asynchronous execution automatically ignore errors? Explain.
15. What does `console.log()` do?
16. How do you connect an external JavaScript file to HTML?
17. What is Node.js and how does it differ from V8?
18. What does LTS stand for?
19. Which commands check Node.js and run a script?
20. Why might `node hello.js` produce MODULE_NOT_FOUND?

## 24. Class logistics and next lesson

Attendance points announced by the instructor:

- Point 1: **JavaScript**
- Point 2: **1995**

The instructor says doubt classes take place on Fridays and attendance is required for the course certificate. These are course-specific announcements from the transcript, not independently verified policies.

The next class will cover variables, data types and REPL. Supplementary clarification: REPL stands for Read–Eval–Print Loop. These topics were announced, not taught in detail in this lecture.

The instructor recommends watching the lesson, practicing independently and revisiting difficult portions rather than repeatedly watching tutorials without writing code.

---
End of Class 01 notes.
Thank You