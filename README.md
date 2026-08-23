# 🧮 Calculator App — React

> A clean and interactive calculator built with **React.js and Vite**, created to strengthen my understanding of React components, state-driven UI, event handling, and interactive frontend application development.

[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge\&logo=react\&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-7-646CFF?style=for-the-badge\&logo=vite\&logoColor=white)](https://vite.dev/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge\&logo=javascript\&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![CSS](https://img.shields.io/badge/CSS-Modules-1572B6?style=for-the-badge\&logo=css3\&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![Vercel](https://img.shields.io/badge/Deployed_on-Vercel-000000?style=for-the-badge\&logo=vercel)](https://vercel.com/)

---

## 🚀 Live Demo

### 👉 [Open Calculator](https://calculator-rupesh.vercel.app/)

**🌐 Live Website:**
https://calculator-rupesh.vercel.app/

Try the calculator directly in your browser — no installation required.

---

## 📌 About The Project

This project is a **browser-based calculator built with React.js**.

The main purpose of the project was to practice building an interactive application where the user interface responds dynamically to user input and application state.

Unlike a static calculator interface, the application uses React to manage the displayed value and update the interface as the user interacts with the calculator.

The project helped me understand how fundamental React concepts can be combined to create a small but complete interactive application.

---

# ✨ Features

### 🔢 Calculator Interface

Provides a familiar calculator-style interface for entering numbers and performing calculations.

### ➕ Arithmetic Operations

Supports common mathematical operations such as:

* Addition `+`
* Subtraction `−`
* Multiplication `×`
* Division `÷`

### 🔢 Number Input

Users can enter numbers directly through the calculator buttons.

### 🧹 Clear Functionality

The calculator provides functionality to clear the current input and start a new calculation.

### ⚡ Interactive UI

Every button interaction immediately updates the calculator interface.

### 📱 Responsive Interface

The calculator is designed to provide a clean experience across different screen sizes.

### ⚛️ React-Based Architecture

The application is built using React components rather than manipulating the DOM manually.

---

# 🧠 How The Calculator Works

The application follows a simple state-driven interaction model:

```text
User clicks a calculator button
            ↓
      Event Handler
            ↓
      Update React State
            ↓
       Re-render UI
            ↓
  Display updated calculation
```

The key idea is that the **calculator display is controlled by application state**.

When the user presses a button, the corresponding event handler updates the state, and React automatically reflects the new value in the interface.

---

# 🏗️ Application Architecture

The project follows a simple React component structure:

```text
                    App
                     │
          ┌──────────┴──────────┐
          │                     │
          ▼                     ▼
     Calculator UI        Calculator Logic
          │                     │
          └──────────┬──────────┘
                     │
                     ▼
               React State
                     │
                     ▼
              Updated Display
```

The application demonstrates an important React development pattern:

> **User interaction → State update → React re-render → Updated UI**

---

# ⚛️ React Concepts Used

## Components

The application is organized using React components, allowing different parts of the interface and functionality to remain easier to manage.

The project contains a dedicated `Components` directory for reusable UI logic.

---

## State Management

React state is used to keep track of the calculator's current information.

Conceptually:

```text
Current State
     ↓
User clicks button
     ↓
State changes
     ↓
React re-renders
     ↓
New calculator display
```

This is one of the most important concepts in React:

> **The UI reflects the current state of the application.**

---

## Event Handling

Calculator buttons respond to user interactions through React event handlers.

For example:

```text
Button Click
     ↓
Event Handler
     ↓
Determine Operation
     ↓
Update State
     ↓
Update Display
```

This provides hands-on practice with event-driven UI development.

---

## Component-Based Development

Instead of placing the entire calculator inside one large component, the project uses a component-oriented structure.

This makes it easier to:

* Understand the code
* Reuse UI pieces
* Maintain the application
* Add future functionality

---

# 🛠️ Technologies Used

| Technology       | Purpose                           |
| ---------------- | --------------------------------- |
| React.js 19      | Building the interactive UI       |
| Vite             | Development server and build tool |
| JavaScript       | Application and calculation logic |
| CSS Modules      | Component-specific styling        |
| React Components | UI organization                   |
| Vercel           | Production deployment             |

The repository's current `package.json` uses React 19.2.0, React DOM 19.2.0 and Vite 7.2.4.

---

# 📂 Project Structure

```text
Calculator-App/
│
├── public/
│
├── src/
│   │
│   ├── Components/
│   │
│   ├── assets/
│   │
│   ├── App.jsx
│   ├── App.module.css
│   └── main.jsx
│
├── index.html
├── package.json
├── package-lock.json
├── vite.config.js
├── eslint.config.js
└── README.md
```

The repository currently follows a Vite-based React structure with the main application inside `src/`, including `App.jsx`, `App.module.css`, `main.jsx`, and a `Components` directory.

---

# 🔄 Calculator Interaction Flow

The overall interaction can be represented as:

```text
                 START
                   │
                   ▼
          Calculator Interface
                   │
                   ▼
          User selects button
                   │
          ┌────────┴─────────┐
          │                  │
       Number             Operator
          │                  │
          └────────┬─────────┘
                   │
                   ▼
             Update State
                   │
                   ▼
            Update Display
                   │
                   ▼
           Continue Input
                   │
                   ▼
              Calculate
                   │
                   ▼
              Show Result
```

This simple flow demonstrates how an interactive frontend application processes user input and updates its state.

---

# 📚 What I Learned

This project helped me strengthen several important React and frontend development concepts.

## ⚛️ React Fundamentals

I practiced:

* Components
* JSX
* State management
* Event handling
* Component composition
* Dynamic rendering

## 🧠 State-Driven UI

One of the most important lessons was understanding the difference between manually changing a webpage and allowing React to control the UI through state.

### Traditional DOM Approach

```text
User Action
    ↓
Manually modify DOM
```

### React Approach

```text
User Action
    ↓
Update State
    ↓
React Re-renders
    ↓
Updated UI
```

Understanding this difference is fundamental to working with modern frontend frameworks.

---

# 🎯 Key Takeaways

Although a calculator is a relatively small application, it provides a useful foundation for understanding larger frontend systems.

This project helped me practice:

* Managing application state
* Handling user events
* Creating reusable components
* Designing interactive interfaces
* Structuring React applications
* Separating UI from application logic
* Building and deploying a production frontend

The same principles become increasingly important when building larger applications such as dashboards, SaaS platforms, e-commerce applications, and full-stack products.

---

# 🚀 Deployment

The application has been successfully deployed using **Vercel**.

### Production Application

🌐 **https://calculator-rupesh.vercel.app/**

### Deployment Flow

```text
React + Vite Application
          ↓
        GitHub
          ↓
        Vercel
          ↓
   Production Website
```

### 👉 [Visit the Live Calculator](https://calculator-rupesh.vercel.app/)

---

# 💻 Run Locally

## 1. Clone the repository

```bash
git clone https://github.com/rupesh568/Calculator-App.git
```

## 2. Navigate into the project

```bash
cd Calculator-App
```

## 3. Install dependencies

```bash
npm install
```

## 4. Start the development server

```bash
npm run dev
```

Vite will start the development server and display the local development URL in the terminal.

---

# 📦 Available Scripts

### Start Development Server

```bash
npm run dev
```

Runs the application in development mode.

### Create Production Build

```bash
npm run build
```

Creates an optimized production build.

### Preview Production Build

```bash
npm run preview
```

Runs the production build locally for testing.

### Run ESLint

```bash
npm run lint
```

Checks the project for JavaScript and React code-quality issues.

These scripts are defined in the project's current `package.json`.

---

# 🔮 Future Improvements

The current calculator focuses on React fundamentals. Possible future improvements include:

* [ ] Add keyboard support
* [ ] Add decimal calculations
* [ ] Add percentage functionality
* [ ] Add square root and power operations
* [ ] Add calculation history
* [ ] Add memory functions such as `M+`, `M-`, and `MR`
* [ ] Add dark/light theme
* [ ] Improve accessibility
* [ ] Add advanced scientific calculator mode
* [ ] Add improved error handling for invalid calculations
* [ ] Add automated tests

---

# 🎓 Learning Context

This project is part of my ongoing journey of learning **frontend and full-stack development**.

Through projects like this, I am progressively moving from understanding individual programming concepts toward building complete, interactive applications.

My current learning journey focuses on three major areas:

```text
       RUPESH KUMAR CHAUDHARY
                  │
       ┌──────────┼──────────┐
       │          │          │
       ▼          ▼          ▼
   Full-Stack    AI / ML     DSA
     MERN       Python      C++
       │          │          │
       ▼          ▼          ▼
   Web Apps   Intelligent   Problem
              Systems       Solving
```

---

# 👨‍💻 About Me

## Rupesh Kumar Chaudhary

**Computer Science & Engineering Student | Full-Stack Developer | AI/ML Learner | DSA in C++**

I am continuously building projects while strengthening my foundations across:

* 💻 Full-Stack Development — MERN
* ⚛️ React.js
* 🤖 Artificial Intelligence & Machine Learning
* 🧠 Data Structures & Algorithms — C++
* 🐍 Python
* 🌐 Web Development

I believe in:

> **Learning by building, solving problems, and turning concepts into working applications.**

---

# 🔗 Project Links

### 🌐 Live Application

**[Open Calculator](https://calculator-rupesh.vercel.app/)**

### 💻 GitHub Repository

**[View Source Code](https://github.com/rupesh568/Calculator-App)**

---

# ⭐ Support

If you found this project interesting, feel free to explore the source code and give the repository a ⭐.

---

## 📄 License

This project was created for **learning and educational purposes**.
