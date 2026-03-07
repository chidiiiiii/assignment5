# Utility Functions 

## Functions

### `add(a, b)`
Adds two numbers together.
Returns `null` if either input is not a number.

### `min(a, b)`

Returns the smaller of two numbers.

### `max(a, b)`

Returns the larger of two numbers.

### `isEven(n)`

Checks if a number is even and returns `true` or `false`.

### `sumArray(arr)`

Adds all numbers in an array and returns the total.
Returns `null` if the input is not a valid numeric array.

### `toTitleCase(str)`

Converts a string so that each word begins with a capital letter.

---

## Assertions

Each function includes three assertion types:

* **Normal case** – verifies expected output with valid input
* **Invalid input case** – ensures incorrect data types are handled safely
* **Null case** – checks how the function behaves with null values

LLM Interaction

Prompt example:

Explain test-driven-development using my function: add(a, b)

Excerpt from LLM:
The assistant suggested writing assertions first, then building the function to pass the tests, and adding input validation to handle incorrect or null inputs.

My reflection:
I followed the LLM’s guidance by writing assertions before coding the functions. I then created the functions, added input validation, and verified all assertions passed.


## LLM Usage

I used LLM to help understand how to structure assertions, validate inputs, and debug issues during development. The functions were implemented and tested by the student after reviewing the guidance.

