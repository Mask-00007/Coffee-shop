# ☕ Coffee Order Builder

A lightweight, beginner-friendly JavaScript application that allows users to build a custom coffee order while dynamically visualizing the result in real time. This project focuses on core web development fundamentals using **vanilla JavaScript**, without relying on any frameworks or build tools.

---

## 📌 Overview

The Coffee Order Builder demonstrates how to manage application state and update the UI dynamically using plain JavaScript. It is designed as a learning project to strengthen understanding of DOM manipulation, event handling, and state-driven UI updates.

---

## 🚀 Getting Started

To run the project locally:

1. Download or clone the repository
2. Open the `index.html` file in any modern web browser

No installation or setup is required.

---

## 📁 Project Structure

```
index.html   – Application markup (inputs, cup visualization, summary)
style.css    – Layout, styling, and CSS-based cup rendering
script.js    – Application logic and state management
```

---

## ⚙️ How It Works

The application is driven by a single state object:

```
order
```

This object stores all user selections (drink type, size, extras, etc.).

Whenever the user interacts with an input:

```
Input Change → Update State → updateCup() + updateSummary()
```

* `updateCup()` updates the visual representation of the coffee cup
* `updateSummary()` refreshes the order summary

The cup visualization is implemented entirely in CSS. JavaScript dynamically updates CSS custom properties:

* `--fill-colour`
* `--fill-height`

Smooth transitions are handled purely through CSS.

---

## 🧠 Key Concepts Covered

* State management using JavaScript objects and arrays
* Dynamic property access using bracket notation
* DOM selection with `querySelectorAll`
* Event handling with `addEventListener`
* Conditional UI updates using `classList.toggle`
* Template literals for dynamic HTML rendering
* Integration of JavaScript with CSS custom properties

---

## 🧪 Practice Exercises

Enhance your understanding by implementing the following features:

### 1. Add a New Drink (Mocha)

* Add a new radio input in `index.html`
* Extend the `prices` and `drinkColours` objects in `script.js`
* Ensure the new option integrates seamlessly

---

### 2. Temperature Selection (Hot / Iced)

* Add a new radio group for temperature selection
* Store the value in the `order` object
* Apply a visual change for iced drinks (e.g., lighter fill using a CSS class)
* Display the selection in the summary

---

### 3. Reset & Order Tracking

* Implement a **Reset** button to restore default selections
* Default state:

  * Drink: Espresso
  * Size: Medium
  * Milk: Regular
  * Extras: None


---

