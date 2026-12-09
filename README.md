# Calculator

A simple calculator for whole numbers. It does addition, subtraction, multiplication and division.

Live site: https://inongoy.github.io/Calculator/

## Why I built it
I wanted to practise handling button clicks and keeping state in JavaScript, like the running total and the number being typed.

## Features
- Number buttons 0 to 9.
- Add, subtract, multiply and divide.
- `C` clears everything.
- The back arrow button deletes the last digit.
- `=` shows the result.

## Built with
HTML, CSS and JavaScript. No libraries.

## Running it
```bash
git clone https://github.com/Inongoy/Calculator.git
cd Calculator
```

Open `index.html` in your browser.

## Usage
Click a number, click an operator, click another number, then click `=`. For example, 7, then `+`, then 5, then `=` gives 12. You can chain operators before pressing `=`.

## Known issues
- Whole numbers only. There is no decimal point, and the code uses `parseInt`.
- There is no keyboard input. You have to click the buttons. My old README said keyboard support existed, but the code does not have it.
- Dividing by zero shows `Infinity`.
- A running total of 0 is treated as "nothing yet", so some chains starting from 0 do not behave correctly.

## Project structure
```
index.html        layout and buttons
Assets/styles.css styles
Assets/index.js   calculator logic
```
