# Short Responses

For this short response assignment, aim to write a response with the following qualities (your instructor will give you feedback on these areas):

- [] Addresses all parts of the prompt
- [] Accurately uses relevant technical terminology
- [] Is free of grammar and spelling mistakes (double check with grammarly!)
- [] Uses markdown to enhance readability (preview in VS Code with Command/Control + Shift + V)
- [] Is easy to comprehend

For each prompt below, write your response in the space provided. Aim to answer each prompt in 2-5 concise sentences. Make sure to preview your markdown to check how it is rendered before submitting.

## Prompt 1

Read the following code:

```js
const playlist1 = { name: "My Favorites", songCount: 10 };
const playlist2 = playlist1;
playlist2.songCount = 15;
console.log(playlist1.songCount);
```

Part A: What will be logged to the console? Why?

Part B: How would you modify the code so that reassigning `playlist2.songCount` does NOT affect `playlist1`.songCount? Write the corrected code below your response (we've provided the broken code again for you to fix).

### Response 1

- Part A :
  The console will log **15**.
  This happens because **playlist1 and playlist2 both point to the same object in memory**. When you write:

```js
const playlist2 = playlist1;
```

you are not creating a new copy. You are creating a second reference to the **same object**.
So when you update:

```js
playlist2.songCount = 15;
```

you are modifying the object that both variables reference. Therefore, `playlist1.songCount` also becomes 15.

- Part B:
  To prevent changes to `playlist2` from affecting `playlist1`, you must create a **copy** of the original object instead of referencing it directly.
  You can do this using the **spread operator** (`{ ...object }`).

---

### Corrected Code

```js
const playlist1 = { name: "My Favorites", songCount: 10 };

// make a copy instead of referencing the same object
const playlist2 = { ...playlist1 };

playlist2.songCount = 15;

console.log(playlist1.songCount); // still 10
```

---

## Prompt 2

```js
const students = [
  { name: "Maya", grade: 92, passed: true },
  { name: "Jamal", grade: 78, passed: true },
  { name: "Destiny", grade: 88, passed: true },
  { name: "Marcus", grade: 95, passed: true },
];
```

For each task below, identify which array method (forEach, filter, map, find, or reduce) you would use.

1. You need to get an array containing only students who scored above 85.
2. You need to find the student named "Destiny" and update their grade to 90.
3. You need to calculate the average grade of all students.
4. You need to create an array of strings in the format: "Maya: 92"

### Response 2

1. **filter**
   I would use `filter` because I’m trying to pull out only the students who scored above 85.

2. **find**
   I would use `find` since I just need to locate one student, Destiny, and then update her grade.

3. **reduce**
   `reduce` is the right choice because I need to take all the grades, add them up, and use that to get the average.

4. **map**
   I would use `map` because I’m turning each student object into a new string like `"Maya: 92"`.

---

## Prompt 3

We should expect that the code below prints the array `[ 'A', 'B', 'C', 'D' ]` but an error is thrown when the third line of code is executed.

Explain why this error occurs, how to fix it, and provide a suggestion for how to avoid this error in the future.

```js
const letters = ["a", "b", "c", "d"];
const capitalize = (str) => str.toUpperCase();

const upperCaseLetters = letters.map(capitalize());
// Uncaught TypeError: Cannot read properties of undefined (reading 'toUpperCase')

console.log(upperCaseLetters);
```

### Response 3

The error happens because `capitalize()` is being **called immediately** on that line.
Since you wrote:

```js
letters.map(capitalize());
```

JavaScript runs `capitalize()` first, with **no argument**, so `str` becomes `undefined`.
Then inside `capitalize`, the code tries to run:

```js
undefined.toUpperCase();
```

That’s why you get the TypeError.

### How to Fix It

You need to pass the **function itself** to `map`, not call it.

```js
const upperCaseLetters = letters.map(capitalize);
```

This way, `map` will call `capitalize` for you and will pass each letter as the argument.

### How to Avoid This in the Future

Whenever you use higher-order methods like `map`, `filter`, or `find`, remember:

If you want the method to run your function **for each item**, you pass the **function reference**, not a function call.

If you include parentheses `()`, you are calling the function right away.
If you leave them off, you are giving `map` the function to use.

---

## Prompt 4

Given this code:

```js
const orders = [
  { id: 1, total: 45 },
  { id: 2, total: 23 },
  { id: 3, total: 67 },
];

const grandTotal = orders.reduce((sum, order) => {
  return sum + order.total;
}, 0);
```

- Part A: What will `grandTotal` equal after this code runs?
- Part B: Explain what the `0` at the end of the reduce method does. Why is it important?
- Part C: Walk through what happens in the FIRST iteration of reduce:
  - What is the value of sum?
  - What is the value of order?
  - What gets returned?

### Response 4

### Part A

`grandTotal` will equal **135**.
That’s because 45 + 23 + 67 = 135.

---

### Part B

The `0` is the **initial value** for `sum`.
It tells `reduce` what to start with before it begins adding the totals.

Why it matters:
If you don’t provide an initial value, `reduce` will try to use the first element of the array as the starting point. That can cause bugs, especially when you’re doing math or working with empty arrays.
Setting it to `0` makes the behavior predictable and makes sure we’re actually adding numbers the way we expect.

---

### Part C — First Iteration Breakdown

- **sum:** starts at **0** (because we set the initial value)
- **order:** the first object in the array → `{ id: 1, total: 45 }`
- **returned value:** `0 + 45 = 45`

That returned value becomes the new `sum` for the next iteration.
