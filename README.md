# JavaScript Increment & Decrement Operators Demo

This project demonstrates the difference between **pre-increment / pre-decrement** and **post-increment / post-decrement** operators in JavaScript.

## 📌 Concepts Covered

- Pre-increment (`++x`)
- Post-increment (`x++`)
- Pre-decrement (`--x`)
- Post-decrement (`x--`)
- How these operators behave in assignments and console output

---

## 🧠 Key Differences

| Operator | Name            | Behavior |
|----------|-----------------|----------|
| `++x`    | Pre-increment   | Increments first, then returns value |
| `x++`    | Post-increment  | Returns value first, then increments |
| `--x`    | Pre-decrement   | Decrements first, then returns value |
| `x--`    | Post-decrement  | Returns value first, then decrements |

---

## 💻 Example Code

```javascript
let counter = 10;
console.log(`Counter is currently ${counter}`);

let updatedCounter = counter++;
console.log(`Counter is now ${updatedCounter}`);

let score = 8;
console.log(`Score is currently ${score}`);

let finalScore = ++score;
console.log(`Score is still ${finalScore}`);

let coins = 3;
console.log(`Coins is currently ${coins}`);

let updatedCoins = coins--;
console.log(`Coins is now ${updatedCoins}`);

let health = 7;
console.log(`Health is currently ${health}`);

let newHealth = --health;
console.log(`Health is still ${newHealth}`);

⚠️ Common Mistakes
Expecting x++ to return the incremented value ❌

Confusing output when using these operators inside expressions

Redeclaring variables using let (causes errors)

✅ What I Learned
The order of execution matters when using increment/decrement operators

Pre operators modify the value immediately

Post operators delay the modification

How to Run
Copy the code into a .js file

Run using Node.js:

node filename.js
Check the console output

📂 Project Purpose
This project is part of my JavaScript learning journey, focusing on understanding how operators behave in real scenarios.