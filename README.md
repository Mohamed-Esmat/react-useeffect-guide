# 🧠 Mastering `useEffect()` in React — A Complete Beginner-to-Pro Guide

> A comprehensive and beginner-friendly guide to understanding and mastering the `useEffect()` Hook in React.
> Written for students, junior developers, and anyone who wants to truly **understand when and how useEffect runs** — not just memorize it.

---

## 📘 Table of Contents

1. [What Is a Side Effect?](#-1-what-is-a-side-effect)
2. [What Is `useEffect()`?](#-2-what-is-useeffect)
3. [When Does It Run?](#-3-understanding-when-it-runs)
4. [The Dependency Array](#-4-the-dependency-array--the-brain-of-useeffect)
5. [Cleanup Functions](#-5-cleanup-function--the-janitor-of-useeffect)
6. [The Three Phases](#-6-the-three-phases-to-understand)
7. [Real Example: Fetching Data](#-7-real-example-fetching-data)
8. [Common Mistakes](#-8-common-mistakes-and-how-to-avoid-them)
9. [`useEffect` vs `useLayoutEffect`](#-9-useeffect-vs-uselayouteffect)
10. [Advanced Notes](#-10-advanced-notes)
11. [Practice Exercises](#-11-practice-ideas-for-you)
12. [Summary](#-12-summary)
13. [About the Author](#-13-about-the-author)

---

## 🤩 1. What Is a Side Effect?

A **side effect** is any action that affects something **outside of React’s rendering process** — or depends on something outside of it.

### ✅ Examples of Side Effects

* Fetching data from an API
* Subscribing to events (`window.addEventListener`)
* Using `setTimeout` or `setInterval`
* Changing the document title
* Logging data or sending analytics

### 🚫 Non-Side Effects (Pure Code)

* Calculating derived values from props/state
* Rendering JSX
* Updating local variables

> 🧠 **Rule of Thumb:** React components should be *pure* — meaning no side effects during rendering.
> That’s why we use `useEffect()` to handle side effects *after* rendering.

---

## ⚙️ 2. What Is `useEffect()`?

`useEffect()` is a **React Hook** that allows you to run side effects in function components.

```jsx
useEffect(() => {
  // side effect code here
}, [dependencies]);
```

It tells React:

> “After rendering this component, please run this code.”

---

## 🔁 3. Understanding When It Runs

By default, `useEffect()` runs **after every render**.

```jsx
import { useState, useEffect } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    console.log("The component rendered! Count:", count);
  });

  return (
    <div>
      <p>{count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
}
```

✅ Runs:

* After the **first render**
* After **every re-render** caused by state changes

---

## 🧠 4. The Dependency Array — The Brain of `useEffect`

### Syntax

```jsx
useEffect(() => {
  // effect code
}, [dep1, dep2]);
```

| Dependency Array | When It Runs                             |
| ---------------- | ---------------------------------------- |
| No array         | After every render                       |
| `[]` (empty)     | Only after the first render (on mount)   |
| `[a, b]`         | After mount + whenever `a` or `b` change |

### Example 1 — Run Once (Mount)

```jsx
useEffect(() => {
  console.log("Component mounted!");
}, []);
```

Good for:

* Fetching data once
* Setting up event listeners

### Example 2 — Run When Dependencies Change

```jsx
useEffect(() => {
  console.log("Count changed:", count);
}, [count]);
```

Runs when `count` changes.

---

## 🧹 5. Cleanup Function — The Janitor of `useEffect`

Sometimes effects create resources that must be cleaned up, like:

* Event listeners
* Timers
* Subscriptions

You can **return a cleanup function** from inside `useEffect()`:

```jsx
useEffect(() => {
  const interval = setInterval(() => {
    console.log("Running...");
  }, 1000);

  return () => {
    clearInterval(interval);
    console.log("Cleanup done!");
  };
}, []);
```

🧽 **Cleanup runs when:**

* The component unmounts
* OR before the effect runs again (if dependencies changed)

---

## ⏳ 6. The Three Phases to Understand

Here’s a mental model you can visualize or draw for students:

| Phase          | What Happens                                           |
| -------------- | ------------------------------------------------------ |
| 🏁 **Mount**   | Component appears → effect runs after render           |
| 🔁 **Update**  | Dependencies change → cleanup old effect → run new one |
| 🧹 **Unmount** | Component removed → cleanup runs                       |

### Example

```jsx
useEffect(() => {
  console.log("Effect runs");

  return () => {
    console.log("Cleanup runs");
  };
}, [count]);
```

---

## 🌐 7. Real Example: Fetching Data

```jsx
import { useState, useEffect } from "react";

function UsersList() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    async function fetchUsers() {
      const res = await fetch("https://jsonplaceholder.typicode.com/users");
      const data = await res.json();
      setUsers(data);
    }

    fetchUsers();
  }, []); // run once

  return (
    <ul>
      {users.map(user => <li key={user.id}>{user.name}</li>)}
    </ul>
  );
}
```

✅ Teaches:

* Running only once
* Async pattern inside `useEffect`
* Data fetching workflow

---

## ⚠️ 8. Common Mistakes and How to Avoid Them

| Mistake                             | Why It’s Wrong                      | Correct Way                           |
| ----------------------------------- | ----------------------------------- | ------------------------------------- |
| Forgetting dependency               | May use stale values                | Always list all dependencies          |
| Adding too many dependencies        | Causes unnecessary re-renders       | Use `useMemo` or refactor logic       |
| Using async directly in `useEffect` | Returns a Promise (invalid cleanup) | Define async function *inside* effect |

### Correct Async Pattern:

```jsx
useEffect(() => {
  async function loadData() {
    const res = await fetch("...");
    const data = await res.json();
    console.log(data);
  }
  loadData();
}, []);
```

---

## ⚡ 9. `useEffect` vs `useLayoutEffect`

| Hook              | When It Runs                | Use Case                                         |
| ----------------- | --------------------------- | ------------------------------------------------ |
| `useEffect`       | After the screen is painted | Most side effects (data fetching, logging, etc.) |
| `useLayoutEffect` | Before the screen paints    | Measuring layout or preventing flicker           |

> 💡 Beginners rarely need `useLayoutEffect`.
> Start with `useEffect` and only use `useLayoutEffect` when performance or layout flicker issues appear.

---

## 🧩 10. Advanced Notes

* You can have **multiple `useEffect()` calls** in a single component.

  ```jsx
  useEffect(() => { /* fetch data */ }, []);
  useEffect(() => { /* subscribe to resize */ }, []);
  ```

  → Helps separate concerns.

* `useEffect` does **not block rendering** — React paints the UI first, then runs effects.

---

## 🧪 11. Practice Ideas for You

1. 🧮 Change document title whenever count updates
2. 🔌 Log a message when component mounts/unmounts
3. ⏰ Build a simple timer that starts and stops
4. 🌐 Fetch and render a list of users once
5. 📏 Track and display current window size dynamically

---

## 🦯 12. Summary

> **Effect = runs after render**
> **Dependencies = when to run**
> **Return = cleanup logic**

| Concept          | Explanation              |
| ---------------- | ------------------------ |
| Purpose          | Handle side effects      |
| When it runs     | After rendering          |
| Dependency array | Controls timing          |
| Cleanup          | Handles resource cleanup |

---

## 👨‍🎓 13. About the Author

**Mohamed Esmat** — Frontend Engineer & Mentor
Experienced React.js Developer passionate about teaching, clean code, and helping beginners understand React deeply.
📍 Giza, Egypt
🌐 [Portfolio](http://mohamedesmat.me) • [GitHub](https://github.com/Mohamed-Esmat) • [LinkedIn](https://www.linkedin.com/in/mohamed-esmat-abdalhafiz-frontend-developer) • [Medium](https://medium.com/@msmt0452)

---

> 💬 *“If you understand `useEffect()`, you understand the React lifecycle.”*
> — Mohamed Esmat
