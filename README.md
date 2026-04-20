# goit-js-hw-03

## Topic 3: Arrays and Array Methods

This section covers array manipulation, string-to-array transformations, and iteration using loops.

---

### Task 1: Slug Generator
**File:** `task-1.js`

Create a function `slugify(title)` that converts a string into a URL-friendly "slug". This is a common task for creating readable and SEO-friendly links.
- **Key Features:**
  - Converts the entire string to lowercase.
  - Replaces all spaces with hyphens (`-`).
- **Methods used:** `.toLowerCase()`, `.split()`, `.join()`.

---

### Task 2: Array Composition
**File:** `task-2.js`

Develop a function `makeArray(firstArray, secondArray, maxLength)` that merges two arrays and ensures the result does not exceed a specified length.
- **Logic:**
  - Combines `firstArray` and `secondArray` into a single new array.
  - If the new array's length is greater than `maxLength`, it is truncated to that length.
- **Methods used:** `.concat()`, `.slice()`.

---

### Task 3: Array Filtering
**File:** `task-3.js`

Write a function `filterArray(numbers, value)` that filters an array of numbers, returning only those that are greater than the provided value.
- **Technical Requirements:**
  - Uses a `for...of` loop to iterate through the array.
  - Uses a conditional `if` statement to check each number.
  - Collects matching numbers into a new array.
- **Methods used:** `for...of`, `.push()`.