# failures.md — What Broke & What I Learned

A log of real errors, bugs, and confusion I ran into while building this project. Keeping this honest because debugging is half the job.

---

## 1. `marked` Import Syntax Error

**What broke:**
```js
import marked from "marked";
```
Threw a `SyntaxError` — the server crashed on startup.

**What I thought it was:**
Figured it was a basic import like express or body-parser.

**What it actually was:**
`marked` uses named exports, not a default export. The correct import is:
```js
import { marked } from "marked";
```

**What I learned:**
Default exports vs named exports are not the same thing. No curly braces = grabbing the whole default package. Curly braces = grabbing a specific named export out of the package. You have to know which one the package uses.

---

## 2. Posts Disappearing on Server Restart

**What broke:**
Every time the server restarted, all blog posts were gone.

**What I thought it was:**
Thought it might be a bug in the code.

**What it actually was:**
Posts were stored in a JavaScript array in memory (`let blogPosts = []`). Arrays live in RAM — the moment the server stops, the data is gone. There's no persistence without a database or file system.

**What I learned:**
In-memory storage is fine for development and demos but not for production. Real apps need a database (MongoDB, PostgreSQL, etc.) to persist data. This is the next step in my learning path.

---

## 3. Markdown Rendering as Raw Text

**What broke:**
Post content was showing `##`, `**`, and other markdown symbols as plain text instead of formatted output.

**What I thought it was:**
Thought EJS would handle formatting automatically.

**What it actually was:**
EJS just outputs raw strings. It has no idea what markdown is. You need a parser like `marked` to convert markdown syntax into actual HTML, then use `<%- %>` (unescaped) instead of `<%= %>` (escaped) to render it.

**What I learned:**
`<%= %>` escapes HTML for security. `<%- %>` renders raw HTML. When you're intentionally rendering HTML from a trusted source like your own markdown parser, you use `<%-  %>`.

---

## 4. `req.params.id` Type Mismatch

**What broke:**
Deleting and editing posts wasn't working — posts weren't being found even when the ID looked correct.

**What I thought it was:**
Thought the route or the filter logic was wrong.

**What it actually was:**
`req.params.id` returns a **string**, but `Date.now()` generates a **number**. So comparing them with `!==` always returned true and nothing ever matched.

**What I learned:**
JavaScript is loosely typed but strict equality (`===` and `!==`) checks both value AND type. Always convert when comparing IDs from URL params:
```js
Number(req.params.id)
```

---

## 5. npm Cache Permissions Error

**What broke:**
Running `npm install marked` threw an `EACCES` permissions error and failed.

**What I thought it was:**
Thought the package didn't exist or there was a network issue.

**What it actually was:**
npm didn't have write permissions to its own cache directory on my machine.

**What I learned:**
Running `sudo npm install marked` fixes permission issues on Mac. The `sudo` command runs the operation as a system administrator.

---

## General Takeaways

- Read error messages carefully — they almost always tell you exactly what's wrong
- Type mismatches are silent killers in JavaScript
- Default vs named exports matter and vary by package
- In-memory data is temporary by nature — always plan for persistence early
