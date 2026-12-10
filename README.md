# 🎟️ React Lottery Game

A simple and interactive **Lottery Game built with React.js**. Generate random lottery tickets, check winning conditions, and explore the fundamentals of React through a hands-on project.

## 📌 About the Project

This project is built to practise React fundamentals, including functional components, props, state management, event handling, and conditional rendering.

Users can generate a new lottery ticket by clicking the **Buy New Ticket** button. The application checks whether the sum of the generated numbers matches the target winning sum.

## ✨ Features

- 🎲 Generate random lottery tickets.
- 🔄 Generate new numbers with a single click.
- 🧮 Calculate the sum of ticket numbers.
- 🏆 Check winning conditions automatically.
- ⚛️ Component-based React architecture.
- 🎨 Clean and responsive user interface.
- 📱 Custom CSS styling.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| React.js | UI development |
| JavaScript | Application logic |
| HTML5 | Structure |
| CSS3 | Styling |
| Vite | Development environment |

## 📂 Project Structure

```text
src/
│
├── App.jsx
├── App.css
│
├── Lottery.jsx
├── Lottery.css
│
├── Ticket.jsx
├── Ticket.css
│
├── TicketNum.jsx
├── TicketNum.css
│
└── helper.js
```

## ⚙️ How It Works

1. The application generates a lottery ticket containing random numbers.
2. Each number is displayed using the `TicketNum` component.
3. The `Ticket` component renders all numbers using the JavaScript `map()` method.
4. The `Lottery` component calculates the sum of the generated numbers.
5. The sum is compared with the target winning sum.
6. If both values match, a winning message is displayed.
7. Clicking **Buy New Ticket** generates a fresh ticket.

## 🧠 React Concepts Practised

- Functional Components
- Props
- `useState` Hook
- Event Handling (`onClick`)
- Array Methods (`map`)
- Conditional Rendering
- Component Composition
- JavaScript Modules and Imports
- CSS Component Styling

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
```

### 2. Navigate to the Project

```bash
cd React-Lottery-Game
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Start Development Server

```bash
npm run dev
```

Open the local URL displayed in your terminal to run the application.

## 🎯 Winning Condition

The game checks whether the sum of all generated ticket numbers equals the target winning sum.

**Example:**

```text
Ticket Numbers: 5 + 4 + 6
Target Sum: 15

Result: 🎉 Congratulations! You Won!
```

## 📚 Learning Objective

The main objective of this project is to strengthen React fundamentals by building a small interactive application and understanding how components, props, state, and event handling work together.

---

**Built with ❤️ while learning React.js.**

*Learning React, one component at a time.* 🚀
