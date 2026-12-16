# React Calculator

Calculator app with basic arithmetic, percent, backspace and clear, built with React and Tailwind CSS.

## Project Overview

**React Calculator** is a single-screen calculator with a dark keypad. Users build an expression with digits and operators, then get the result with `=`; `AC` clears and the backspace key removes the last character.

This project was designed and developed end-to-end, including the keypad layout, the expression parser and the result logic.

## Tech Stack

### Frontend
- React 19
- Vite
- Tailwind CSS v4
- Lucide React

### Hosting
- Vercel

## How It Works

1. Each key appends its value to the expression stored in React state.
2. On `=`, the expression is split into numbers and operators and evaluated from left to right (no operator precedence).
3. A trailing `%` divides the number by 100.

## Platform Features

### Calculator
- Addition, subtraction, multiplication, division
- Percent and decimal point
- Backspace and all-clear (`AC`)

### Interface
- Dark theme with highlighted operator keys
- Large display that keeps the full expression

## Main Pages

### App
- `/` — Calculator

## Quick Start

Requires **Node.js 20+**.

```powershell
npm install
npm run dev              # http://localhost:5173
```

## Author

**Nijat Allahverdiyev** — Full Stack Developer
