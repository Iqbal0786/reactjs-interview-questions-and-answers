# React.js Interview Questions & Answers

> A curated collection of React.js interview questions for **0–5 years of experience**, with explanations, examples, and diagrams.
> Use this as a personal revision guide — read the question, try to answer it yourself, then check the explanation.

---

## 📑 Table of Contents

1. [React Basics & JSX](#1-react-basics--jsx)
2. [Components, Props & State](#2-components-props--state)
3. [Hooks](#3-hooks)
4. [Lifecycle & Rendering Behavior](#4-lifecycle--rendering-behavior)
5. [Lists, Forms & Events](#5-lists-forms--events)
6. [Context, State Management & Performance](#6-context-state-management--performance)
7. [Routing & Code Splitting](#7-routing--code-splitting)
8. [Testing & Error Handling](#8-testing--error-handling)
9. [Quick Revision Cheatsheet](#9-quick-revision-cheatsheet)

---

## 1. React Basics & JSX

### Q1. What is React? Why use it?

**Answer:**
React is a **declarative, component-based JavaScript library** (created by Facebook/Meta) for building user interfaces, primarily for single-page applications. Instead of manually manipulating the DOM, you describe **what the UI should look like** for a given state, and React efficiently updates the real DOM to match.

**Why use it:**
- **Component-based architecture** — UI is broken into small, reusable, composable pieces.
- **Virtual DOM** — efficient diffing/reconciliation minimizes expensive real-DOM operations.
- **Declarative** — describe the desired UI state; React handles the "how."
- **Huge ecosystem** — routing, state management, testing tools, and a massive community.
- **Learn once, write anywhere** — React Native, React DOM, React Three Fiber, etc.

```mermaid
flowchart LR
    A[State Changes] --> B[React re-renders Virtual DOM]
    B --> C[Diffing Algorithm compares old vs new Virtual DOM]
    C --> D[Only changed nodes patched to Real DOM]
```

---

### Q2. What is JSX? Is it valid JavaScript?

**Answer:**
JSX (JavaScript XML) is a **syntax extension** that lets you write HTML-like markup directly inside JavaScript. It is **not valid JavaScript** on its own — it must be **transpiled** (by Babel/SWC/TypeScript compiler) into plain `React.createElement()` calls before it can run in a browser.

```jsx
// JSX
const element = <h1 className="title">Hello, World!</h1>;

// Compiles down to (roughly):
const element = React.createElement(
  "h1",
  { className: "title" },
  "Hello, World!"
);
```

```mermaid
flowchart LR
    A["JSX: &lt;h1&gt;Hello&lt;/h1&gt;"] -->|Babel/SWC transpiles| B["React.createElement('h1', null, 'Hello')"]
    B --> C["React Element (JS object)"]
    C --> D[Rendered to Real DOM]
```

---

### Q3. What is the Virtual DOM? How does Reconciliation work?

**Answer:**
The **Virtual DOM (VDOM)** is a lightweight, in-memory JavaScript representation of the real DOM. When state/props change, React:

1. Creates a **new Virtual DOM tree** reflecting the updated UI.
2. **Diffs** it against the previous Virtual DOM tree (this process is called **reconciliation**).
3. Computes the **minimal set of changes** needed.
4. **Commits** only those changes to the real DOM (this is the "commit phase").

This avoids costly full-page re-renders and direct DOM manipulation, which is slow.

```mermaid
flowchart TD
    A[Previous Virtual DOM] --> C{Diffing Algorithm}
    B[New Virtual DOM] --> C
    C --> D[Minimal list of changes]
    D --> E[Real DOM updated efficiently]
```

**Key diffing rules (React's heuristics):**
- Elements of **different types** → entire subtree is torn down and rebuilt.
- Elements of the **same type** → only changed attributes are updated.
- Lists are diffed using **`key`** props to match elements across renders (see Q24).

---

### Q4. What is the difference between a React Element and a React Component?

**Answer:**
- **React Element**: A plain JavaScript object describing what should appear on screen (the output of `React.createElement()` or JSX). Immutable, cheap to create.
- **React Component**: A function or class that **returns** React elements. Components are reusable blueprints; elements are their rendered output.

```jsx
// Element
const element = <h1>Hello</h1>;

// Component (returns an element)
function Greeting() {
  return <h1>Hello</h1>;
}
```

---

### Q5. What are Functional Components vs Class Components? Which is preferred today?

**Answer:**
Both can define a React component, but they differ significantly:

| | Functional Component | Class Component |
|---|----------------------|------------------|
| Syntax | Plain JS function returning JSX | ES6 class extending `React.Component` |
| State | `useState` hook | `this.state` + `this.setState()` |
| Lifecycle | `useEffect` hook | Lifecycle methods (`componentDidMount`, etc.) |
| `this` binding | Not needed | Often required (binding event handlers) |
| Boilerplate | Less | More |
| Current recommendation | ✅ **Preferred** in modern React | Legacy — still supported, rarely used in new code |

```jsx
// Functional component (modern, preferred)
function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}

// Class component (legacy)
class Counter extends React.Component {
  constructor(props) {
    super(props);
    this.state = { count: 0 };
  }
  render() {
    return (
      <button onClick={() => this.setState({ count: this.state.count + 1 })}>
        {this.state.count}
      </button>
    );
  }
}
```

**Interview Tip:** Since React 16.8 (Hooks), functional components can do everything class components can — and with less code. Most companies' new codebases are 100% functional components + hooks.

---

### Q6. Why can't you return multiple JSX elements without a wrapper? What are Fragments?

**Answer:**
A component must return a **single root element**, because JSX compiles to a single `React.createElement()` call tree. Wrapping everything in an extra `<div>` works but adds unnecessary DOM nodes. **Fragments** (`<>...</>` or `<React.Fragment>`) let you group elements **without adding extra nodes** to the DOM.

```jsx
function List() {
  return (
    <>
      <li>Item 1</li>
      <li>Item 2</li>
    </>
  );
}

// Equivalent, with a key (needed when mapping fragments in a list)
function List2({ items }) {
  return items.map((item) => (
    <React.Fragment key={item.id}>
      <dt>{item.term}</dt>
      <dd>{item.def}</dd>
    </React.Fragment>
  ));
}
```

---

## 2. Components, Props & State

### Q7. What is the difference between Props and State?

**Answer:**

| | Props | State |
|---|-------|-------|
| Definition | Data passed **into** a component from its parent | Data managed **internally** by the component |
| Mutability | Read-only — cannot be modified by the receiving component | Mutable via `setState`/`useState` setter |
| Ownership | Owned by the parent | Owned by the component itself |
| Triggers re-render? | Yes, when parent passes new props | Yes, when updated |

```jsx
function Welcome({ name }) {     // 'name' is a prop — read-only
  const [clicked, setClicked] = useState(false); // 'clicked' is state — mutable
  return (
    <button onClick={() => setClicked(true)}>
      {clicked ? "Clicked!" : `Hello, ${name}`}
    </button>
  );
}

<Welcome name="Sahil" />
```

```mermaid
flowchart LR
    Parent["Parent Component"] -->|passes props ⬇️| Child["Child Component"]
    Child -->|"manages its own"| State["Internal State"]
    Child -.->|"can call callback prop to notify parent"| Parent
```

---

### Q8. Why are props read-only? What happens if you try to mutate them?

**Answer:**
React follows a strict **one-way data flow** (top-down). Mutating props directly would break this predictability — a child silently changing a prop would make debugging data flow nearly impossible, and React wouldn't even know to re-render. Attempting to mutate a prop generates a console warning (in dev mode) and **doesn't actually update the parent's data**.

```jsx
function Child({ user }) {
  user.name = "Changed"; // ❌ Anti-pattern — mutates the parent's object directly
  return <p>{user.name}</p>;
}
```
Instead, the child should call a **callback function** passed down as a prop to ask the parent to update its own state.

---

### Q9. What is "prop drilling"? How can it be avoided?

**Answer:**
Prop drilling occurs when data needs to be passed through **many intermediate components** that don't actually need it themselves, just to reach a deeply nested child.

```mermaid
flowchart TD
    A[App: has 'theme'] -->|theme| B[Layout]
    B -->|theme| C[Sidebar]
    C -->|theme| D[Menu]
    D -->|theme| E[MenuItem: actually uses 'theme']
```

**Solutions:**
1. **React Context API** — share data without manually passing through every level (see Q31).
2. **Component composition** — pass components as `children` instead of drilling data.
3. **State management libraries** — Redux, Zustand, Jotai, Recoil for complex global state.

```jsx
// Using Context to avoid drilling
const ThemeContext = createContext("light");

function App() {
  return (
    <ThemeContext.Provider value="dark">
      <Layout />
    </ThemeContext.Provider>
  );
}

function MenuItem() {
  const theme = useContext(ThemeContext); // direct access, no drilling
  return <div className={theme}>Menu Item</div>;
}
```

---

### Q10. What is "controlled" vs "uncontrolled" component? *(commonly asked with forms)*

**Answer:**
> Covered in detail in [Section 5](#5-lists-forms--events) (Q25).

---

### Q11. How do you pass data from Child to Parent component?

**Answer:**
Since props flow one-way (parent → child), passing data **up** is done by having the parent give the child a **callback function** as a prop; the child calls it with the data.

```jsx
function Parent() {
  const [message, setMessage] = useState("");

  return (
    <div>
      <p>Message from child: {message}</p>
      <Child onSend={(msg) => setMessage(msg)} />
    </div>
  );
}

function Child({ onSend }) {
  return <button onClick={() => onSend("Hello from child!")}>Send</button>;
}
```

---

### Q12. What are Higher-Order Components (HOCs)?

**Answer:**
A Higher-Order Component is a **function that takes a component and returns a new, enhanced component** — a pattern for reusing component logic (similar to higher-order functions in JS).

```jsx
function withLoading(WrappedComponent) {
  return function EnhancedComponent({ isLoading, ...props }) {
    if (isLoading) return <p>Loading...</p>;
    return <WrappedComponent {...props} />;
  };
}

function UserList({ users }) {
  return <ul>{users.map((u) => <li key={u.id}>{u.name}</li>)}</ul>;
}

const UserListWithLoading = withLoading(UserList);

<UserListWithLoading isLoading={false} users={users} />
```

**Note:** With hooks, **custom hooks** have largely replaced HOCs for sharing logic, since they avoid "wrapper hell" (deeply nested wrapping components) and prop name collisions.

---

### Q13. What are Render Props? How do custom hooks compare to this pattern?

**Answer:**
Render Props is a pattern where a component takes a **function as a prop** (often named `render` or `children`) that returns JSX, allowing the component to share logic while letting the consumer control rendering.

```jsx
function MouseTracker({ render }) {
  const [position, setPosition] = useState({ x: 0, y: 0 });

  return (
    <div onMouseMove={(e) => setPosition({ x: e.clientX, y: e.clientY })}>
      {render(position)}
    </div>
  );
}

<MouseTracker render={({ x, y }) => <p>Mouse at {x}, {y}</p>} />
```

**Custom hooks comparison:** Both patterns share logic across components, but custom hooks are generally preferred today because they avoid extra nesting in the JSX tree and are easier to compose.

```jsx
// Same logic, as a custom hook (modern, cleaner)
function useMousePosition() {
  const [position, setPosition] = useState({ x: 0, y: 0 });
  useEffect(() => {
    const handler = (e) => setPosition({ x: e.clientX, y: e.clientY });
    window.addEventListener("mousemove", handler);
    return () => window.removeEventListener("mousemove", handler);
  }, []);
  return position;
}

function Component() {
  const { x, y } = useMousePosition();
  return <p>Mouse at {x}, {y}</p>;
}
```

---

## 3. Hooks

### Q14. What is `useState`? How does it differ from `this.setState` in class components?

**Answer:**
`useState` is a hook that adds **local state** to a functional component. It returns a pair: the current state value and a setter function.

```jsx
function Counter() {
  const [count, setCount] = useState(0); // 0 = initial value

  return (
    <button onClick={() => setCount(count + 1)}>
      Count: {count}
    </button>
  );
}
```

**Key differences from `this.setState`:**
| | `useState` | `this.setState` |
|---|------------|-------------------|
| Merging | **Replaces** the state value entirely (no auto-merge for objects) | Shallow-**merges** with existing state object |
| Multiple states | Usually multiple `useState` calls, one per value | Single state object holding all values |
| Functional update | `setCount(prev => prev + 1)` | `this.setState(prev => ({ count: prev.count + 1 }))` |

```jsx
// useState does NOT auto-merge objects — must spread manually
const [user, setUser] = useState({ name: "Sahil", age: 25 });
setUser({ ...user, age: 26 }); // must include all fields, or others are lost
```

---

### Q15. What is `useEffect`? Explain the dependency array and cleanup function.

**Answer:**
`useEffect` lets you perform **side effects** (data fetching, subscriptions, DOM manipulation, timers) in functional components — replacing `componentDidMount`, `componentDidUpdate`, and `componentWillUnmount` from class components.

```jsx
useEffect(() => {
  console.log("Effect ran");

  return () => {
    console.log("Cleanup before next effect or unmount");
  };
}, [dependency1, dependency2]); // dependency array
```

**Dependency array behavior:**

| Dependency array | Runs... |
|---|---|
| Omitted | After **every** render |
| `[]` (empty) | Only **once**, after the initial render (like `componentDidMount`) |
| `[a, b]` | After initial render, and whenever `a` or `b` changes |

```jsx
function UserProfile({ userId }) {
  const [user, setUser] = useState(null);

  useEffect(() => {
    let cancelled = false;

    fetchUser(userId).then((data) => {
      if (!cancelled) setUser(data);
    });

    return () => {
      cancelled = true; // cleanup: avoid setting state on unmounted/stale component
    };
  }, [userId]); // re-runs whenever userId changes

  return <div>{user?.name}</div>;
}
```

```mermaid
sequenceDiagram
    participant Render as Component Render
    participant Effect as useEffect Callback
    participant Cleanup as Cleanup Function
    Render->>Effect: Mount: run effect
    Note over Effect: dependency changes
    Effect->>Cleanup: Run cleanup (before next effect)
    Cleanup->>Effect: Run new effect
    Note over Effect: Component unmounts
    Effect->>Cleanup: Run cleanup one final time
```

---

### Q16. What is the difference between `useEffect` and `useLayoutEffect`?

**Answer:**
- **`useEffect`**: Runs **asynchronously**, after the browser has painted the screen. Doesn't block visual updates.
- **`useLayoutEffect`**: Runs **synchronously**, immediately after DOM mutations but **before** the browser paints. Blocks painting until it finishes.

**Use `useLayoutEffect`** only when you need to **read layout** (e.g., DOM measurements) and **synchronously re-render** before the user sees a flicker (e.g., tooltips positioning, measuring element size). For nearly everything else, use `useEffect`.

```jsx
useLayoutEffect(() => {
  const { height } = ref.current.getBoundingClientRect();
  setHeight(height); // measured & applied before paint — avoids visual flicker
}, []);
```

---

### Q17. What is `useRef`? Give examples of its common use cases.

**Answer:**
`useRef` returns a **mutable object** (`{ current: value }`) that persists across re-renders **without triggering a re-render** when changed. Common uses:

1. **Accessing DOM nodes directly:**
```jsx
function TextInput() {
  const inputRef = useRef(null);
  useEffect(() => {
    inputRef.current.focus(); // direct DOM access
  }, []);
  return <input ref={inputRef} />;
}
```

2. **Storing a mutable value that shouldn't cause re-renders** (e.g., previous value, interval ID):
```jsx
function Timer() {
  const intervalRef = useRef(null);

  useEffect(() => {
    intervalRef.current = setInterval(() => console.log("tick"), 1000);
    return () => clearInterval(intervalRef.current);
  }, []);

  return null;
}
```

**Key difference from `useState`:** Updating a ref does **not** trigger a re-render; updating state **does**.

---

### Q18. What is `useMemo`? When should you use it?

**Answer:**
`useMemo` **memoizes the result of an expensive computation**, recalculating it only when its dependencies change — avoiding unnecessary recalculation on every render.

```jsx
function ProductList({ products, searchTerm }) {
  const filteredProducts = useMemo(() => {
    console.log("Filtering...");
    return products.filter((p) =>
      p.name.toLowerCase().includes(searchTerm.toLowerCase())
    );
  }, [products, searchTerm]); // only re-filters when these change

  return (
    <ul>
      {filteredProducts.map((p) => <li key={p.id}>{p.name}</li>)}
    </ul>
  );
}
```

⚠️ **Don't overuse it** — `useMemo` itself has a cost (storing the cached value, comparing dependencies). Only use it for genuinely expensive calculations or to maintain **referential equality** (e.g., to prevent a child from re-rendering due to a new object/array reference).

---

### Q19. What is `useCallback`? How is it different from `useMemo`?

**Answer:**
`useCallback` memoizes a **function reference** itself (rather than a computed value), so the function isn't recreated on every render — useful for passing stable callbacks to memoized child components (`React.memo`) or as dependencies in other hooks.

```jsx
const handleClick = useCallback(() => {
  console.log("Clicked", id);
}, [id]); // same function reference unless 'id' changes
```

| | `useMemo` | `useCallback` |
|---|-----------|----------------|
| Memoizes | A **computed value** | A **function reference** |
| Equivalent to | `useMemo(() => fn, deps)` | — |

```jsx
// These are functionally equivalent:
const memoizedFn = useCallback(() => doSomething(a, b), [a, b]);
const memoizedFn2 = useMemo(() => () => doSomething(a, b), [a, b]);
```

**Common real-world use case:** preventing a child wrapped in `React.memo` from re-rendering just because the parent passed a "new" inline function on every render.

```jsx
const Child = React.memo(({ onClick }) => {
  console.log("Child rendered");
  return <button onClick={onClick}>Click</button>;
});

function Parent() {
  const [count, setCount] = useState(0);
  // Without useCallback, a NEW function is created every render,
  // causing Child to re-render even though logic didn't change.
  const handleClick = useCallback(() => console.log("clicked"), []);

  return (
    <>
      <button onClick={() => setCount(count + 1)}>Increment {count}</button>
      <Child onClick={handleClick} />
    </>
  );
}
```

---

### Q20. What is `useContext`? *(See Section 6 for full Context API discussion)*

> Covered in detail in [Section 6](#6-context-state-management--performance).

---

### Q21. What is `useReducer`? When would you choose it over `useState`?

**Answer:**
`useReducer` is an alternative to `useState` for managing **more complex state logic**, especially when state transitions depend on the previous state or involve multiple related sub-values. It follows the Redux-like `(state, action) => newState` pattern.

```jsx
const initialState = { count: 0 };

function reducer(state, action) {
  switch (action.type) {
    case "increment":
      return { count: state.count + 1 };
    case "decrement":
      return { count: state.count - 1 };
    case "reset":
      return initialState;
    default:
      throw new Error("Unknown action");
  }
}

function Counter() {
  const [state, dispatch] = useReducer(reducer, initialState);

  return (
    <>
      <p>Count: {state.count}</p>
      <button onClick={() => dispatch({ type: "increment" })}>+</button>
      <button onClick={() => dispatch({ type: "decrement" })}>-</button>
      <button onClick={() => dispatch({ type: "reset" })}>Reset</button>
    </>
  );
}
```

**Choose `useReducer` when:**
- State has **multiple sub-values** that change together.
- The next state depends on **complex logic** based on the previous state.
- You want to **centralize** state update logic for easier testing/debugging.
- You're passing down `dispatch` instead of many individual setter functions (avoids prop drilling of setters).

---

### Q22. What are the Rules of Hooks? Why do they matter?

**Answer:**
1. **Only call hooks at the top level** — never inside loops, conditions, or nested functions.
2. **Only call hooks from React function components or custom hooks** — not regular JS functions.

**Why:** React relies on the **order** in which hooks are called to correctly associate state between renders (it uses an internal linked list/array indexed by call order). Breaking this order (e.g., conditionally skipping a hook) causes React to mismatch state between hooks.

```jsx
// ❌ WRONG — conditional hook call
function Component({ shouldFetch }) {
  if (shouldFetch) {
    const [data, setData] = useState(null); // breaks hook order on re-render
  }
}

// ✅ CORRECT — hook always called, condition inside
function Component({ shouldFetch }) {
  const [data, setData] = useState(null);
  useEffect(() => {
    if (shouldFetch) {
      // fetch logic here
    }
  }, [shouldFetch]);
}
```

---

### Q23. How do you write a Custom Hook? Give a practical example.

**Answer:**
A custom hook is simply a JavaScript function whose name starts with `use` and that calls other hooks internally — used to **extract and reuse stateful logic** across components.

```jsx
// Custom hook: useFetch
function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    let isMounted = true;
    setLoading(true);

    fetch(url)
      .then((res) => res.json())
      .then((data) => {
        if (isMounted) {
          setData(data);
          setLoading(false);
        }
      })
      .catch((err) => {
        if (isMounted) {
          setError(err);
          setLoading(false);
        }
      });

    return () => { isMounted = false; };
  }, [url]);

  return { data, loading, error };
}

// Usage
function UserProfile({ userId }) {
  const { data, loading, error } = useFetch(`/api/users/${userId}`);

  if (loading) return <p>Loading...</p>;
  if (error) return <p>Error: {error.message}</p>;
  return <p>{data.name}</p>;
}
```

---

## 4. Lifecycle & Rendering Behavior

### Q24. Explain the React Component Lifecycle (class components) and how it maps to hooks.

**Answer:**
Class components go through three phases: **Mounting**, **Updating**, and **Unmounting**.

```mermaid
flowchart TD
    A[Mounting] --> A1[constructor]
    A1 --> A2[render]
    A2 --> A3[componentDidMount]

    B[Updating] --> B1[render]
    B1 --> B2[componentDidUpdate]

    C[Unmounting] --> C1[componentWillUnmount]
```

| Class Lifecycle Method | Hook Equivalent |
|--------------------------|------------------|
| `constructor` | `useState` initialization |
| `componentDidMount` | `useEffect(() => {...}, [])` |
| `componentDidUpdate` | `useEffect(() => {...}, [dep1, dep2])` |
| `componentWillUnmount` | cleanup function returned from `useEffect` |
| `shouldComponentUpdate` | `React.memo` / `useMemo` |
| `getDerivedStateFromProps` | Calculating value directly during render, or `useEffect` (rarely needed) |

```jsx
// Class component lifecycle
class UserProfile extends React.Component {
  componentDidMount() {
    this.fetchUser();
  }
  componentDidUpdate(prevProps) {
    if (prevProps.userId !== this.props.userId) {
      this.fetchUser();
    }
  }
  componentWillUnmount() {
    this.cancelRequest();
  }
}

// Equivalent with hooks
function UserProfile({ userId }) {
  useEffect(() => {
    const controller = new AbortController();
    fetchUser(userId, controller.signal);
    return () => controller.abort(); // cleanup, like componentWillUnmount
  }, [userId]); // re-runs like componentDidUpdate when userId changes
}
```

---

### Q25. What is the `key` prop in lists? Why is it important, and what happens if you use array index as a key?

**Answer:**
The `key` prop helps React **uniquely identify each element in a list** across re-renders, so it can efficiently determine which items were added, removed, or reordered during reconciliation — instead of re-rendering the entire list.

```jsx
{items.map((item) => (
  <li key={item.id}>{item.name}</li> // ✅ stable, unique identifier
))}
```

**Using array index as key (anti-pattern in most cases):**
```jsx
{items.map((item, index) => (
  <li key={index}>{item.name}</li> // ⚠️ risky if list order changes
))}
```

**Problem:** If items are reordered, inserted, or removed (not just appended at the end), using the index as a key causes React to **misassociate component state and DOM nodes** with the wrong data — leading to bugs like incorrect input values surviving in the wrong row, broken animations, or unnecessary re-renders.

```mermaid
flowchart TD
    subgraph Before["Before: [A, B, C] with index keys"]
        A0["key=0: A"] --- B0["key=1: B"] --- C0["key=2: C"]
    end
    subgraph After["After deleting 'A': [B, C] with index keys"]
        B1["key=0: B (was A!)"] --- C1["key=1: C (was B!)"]
    end
    Before -.->|"React thinks key=0 just changed text<br/>from A to B — reuses stale state!"| After
```

**Rule of thumb:** Use a **stable, unique ID** from your data (e.g., database ID) as the key. Only use the array index as a last resort, when the list is **static and never reordered/filtered/inserted**.

---

### Q26. What causes a React component to re-render?

**Answer:**
A component re-renders when:
1. **Its own state changes** (`useState` setter called, even with the same value triggers a re-render check, though it may bail out if unchanged for primitives).
2. **Its parent re-renders** (by default, all children re-render too, even if their props didn't change — unless wrapped in `React.memo`).
3. **Context value it subscribes to changes** (`useContext`).
4. **Props change** (new values passed from parent).

```mermaid
flowchart TD
    A[Parent state changes] --> B[Parent re-renders]
    B --> C[Child 1 re-renders by default]
    B --> D[Child 2 re-renders by default]
    C -.->|"unless wrapped in React.memo<br/>AND props are unchanged"| E[Skip re-render]
```

---

### Q27. What is `React.memo`? How does it differ from `useMemo`?

**Answer:**
`React.memo` is a **higher-order component** that memoizes an **entire component**, skipping re-render if its props haven't changed (shallow comparison by default).

```jsx
const ExpensiveChild = React.memo(function ExpensiveChild({ value }) {
  console.log("Rendering ExpensiveChild");
  return <div>{value}</div>;
});

// Custom comparison function (optional second argument)
const ExpensiveChild2 = React.memo(
  function ExpensiveChild2({ user }) {
    return <div>{user.name}</div>;
  },
  (prevProps, nextProps) => prevProps.user.id === nextProps.user.id
);
```

| | `React.memo` | `useMemo` |
|---|--------------|-----------|
| Memoizes | A whole **component's render output** | A **value** inside a component |
| Usage | Wraps a component definition | Used inside a component body |

⚠️ `React.memo` only helps if **props rarely change** and the component is **expensive to render**. If you pass a new inline object/function as a prop each render, memoization is defeated unless combined with `useMemo`/`useCallback` on the parent side.

---

### Q28. What is the difference between Reconciliation and the "Fiber" architecture?

**Answer:**
- **Reconciliation** is the **algorithm/concept** — comparing old and new Virtual DOM trees to determine minimal updates.
- **Fiber** is React's internal **implementation/data structure** (introduced in React 16) that powers reconciliation, enabling features like:
  - **Incremental rendering** — splitting render work into chunks that can be paused/resumed.
  - **Prioritization** — urgent updates (typing) can interrupt less urgent ones (background data fetch rendering).
  - **Concurrent features** — `startTransition`, `Suspense`, etc.

In short: Fiber made React's rendering **interruptible and asynchronous** rather than a single synchronous blocking pass through the tree.

---

## 5. Lists, Forms & Events

### Q29. What is the difference between Controlled and Uncontrolled components?

**Answer:**

| | Controlled Component | Uncontrolled Component |
|---|------------------------|---------------------------|
| Value source | React **state** (`value` + `onChange`) | DOM itself manages value (accessed via `ref`) |
| React knows current value? | Always (single source of truth) | Only when explicitly read via ref |
| Use case | Most forms — validation, conditional logic | Simple forms, file inputs, integrating with non-React code |

```jsx
// Controlled component
function ControlledForm() {
  const [name, setName] = useState("");
  return (
    <input value={name} onChange={(e) => setName(e.target.value)} />
  );
}

// Uncontrolled component
function UncontrolledForm() {
  const nameRef = useRef(null);

  const handleSubmit = () => {
    console.log(nameRef.current.value); // read directly from DOM
  };

  return (
    <>
      <input ref={nameRef} defaultValue="" />
      <button onClick={handleSubmit}>Submit</button>
    </>
  );
}
```

**Note:** File inputs (`<input type="file">`) **must** be uncontrolled, since their value can't be set programmatically for security reasons.

---

### Q30. How does Event Handling work in React? What is Synthetic Event?

**Answer:**
React wraps native DOM events in a cross-browser wrapper called **`SyntheticEvent`**, which normalizes event behavior across browsers and provides a consistent API (`e.target`, `e.preventDefault()`, etc.).

```jsx
function Button() {
  const handleClick = (e) => {
    e.preventDefault();
    console.log(e.type); // "click"
    console.log(e.target);
  };
  return <button onClick={handleClick}>Click Me</button>;
}
```

**Key points:**
- React attaches a **single event listener at the root** of the app (event delegation) rather than one listener per DOM node, for performance.
- In React 17+, synthetic events no longer pool/recycle event objects (older React versions nullified event properties after the handler ran — this is no longer the case in modern React).
- Event names use **camelCase** (`onClick`, `onChange`) instead of lowercase HTML attributes (`onclick`).

---

## 6. Context, State Management & Performance

### Q31. What is the Context API? When should you use it vs Redux/Zustand?

**Answer:**
The Context API lets you share values (state, functions, theme, auth info) across the component tree **without manually passing props at every level** (avoiding prop drilling — see Q9).

```jsx
const ThemeContext = createContext("light");

function App() {
  const [theme, setTheme] = useState("dark");
  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      <Toolbar />
    </ThemeContext.Provider>
  );
}

function Toolbar() {
  const { theme, setTheme } = useContext(ThemeContext);
  return (
    <button onClick={() => setTheme(theme === "light" ? "dark" : "light")}>
      Current theme: {theme}
    </button>
  );
}
```

**Context vs dedicated state management libraries:**

| | Context API | Redux / Zustand / Recoil |
|---|--------------|----------------------------|
| Best for | Simple, low-frequency global state (theme, auth, locale) | Complex, frequently-updated app-wide state |
| Performance | **All consumers re-render** when context value changes (no built-in selective subscription) | Optimized — components subscribe only to the slices of state they use |
| DevTools / middleware | None built-in | Rich tooling (Redux DevTools, middleware, time-travel debugging) |
| Boilerplate | Minimal | Redux: more; Zustand: minimal |

⚠️ **Common pitfall:** Putting frequently-changing state (e.g., mouse position, form input on every keystroke) in Context causes **every consumer component to re-render**, even ones that don't care about that particular change — a major performance trap.

---

### Q32. How do you prevent unnecessary re-renders caused by Context?

**Answer:**
1. **Split contexts** — separate frequently-changing state from rarely-changing state into different Context providers.
2. **Memoize the context value** with `useMemo` to avoid creating a new object reference on every render.
3. **Wrap consuming components in `React.memo`.**

```jsx
function App() {
  const [user, setUser] = useState(null);
  const [theme, setTheme] = useState("light");

  // ✅ Memoize value so consumers don't re-render unless user/setUser actually change
  const userContextValue = useMemo(() => ({ user, setUser }), [user]);

  return (
    <UserContext.Provider value={userContextValue}>
      <ThemeContext.Provider value={theme}>
        <Main />
      </ThemeContext.Provider>
    </UserContext.Provider>
  );
}
```

---

### Q33. What is "lifting state up"? When should you do it?

**Answer:**
"Lifting state up" means moving state from a child component to their **closest common ancestor**, so multiple sibling components can share and stay in sync with that state.

```jsx
// Before: each input manages its own state independently — can't sync
// After: lifted to parent
function TemperatureConverter() {
  const [celsius, setCelsius] = useState(0);

  return (
    <>
      <CelsiusInput value={celsius} onChange={setCelsius} />
      <FahrenheitInput
        value={(celsius * 9) / 5 + 32}
        onChange={(f) => setCelsius(((f - 32) * 5) / 9)}
      />
    </>
  );
}
```

**When to lift state up:** As soon as **two or more components need to reflect the same changing data**.

---

### Q34. What is `useTransition` and `useDeferredValue`? (React 18 concurrent features)

**Answer:**
Both help keep the UI **responsive** during expensive updates by marking certain state updates as "non-urgent," allowing React to interrupt them for more urgent updates (like typing).

```jsx
// useTransition — mark a state update as low priority
function SearchPage() {
  const [query, setQuery] = useState("");
  const [isPending, startTransition] = useTransition();
  const [results, setResults] = useState([]);

  const handleChange = (e) => {
    setQuery(e.target.value); // urgent — updates input immediately

    startTransition(() => {
      setResults(filterLargeList(e.target.value)); // non-urgent — can be interrupted
    });
  };

  return (
    <>
      <input value={query} onChange={handleChange} />
      {isPending ? <p>Updating...</p> : <ResultsList results={results} />}
    </>
  );
}

// useDeferredValue — defer re-rendering a value-derived UI
function SearchResults({ query }) {
  const deferredQuery = useDeferredValue(query);
  const results = useMemo(() => filterLargeList(deferredQuery), [deferredQuery]);
  return <ResultsList results={results} />;
}
```

---

## 7. Routing & Code Splitting

### Q35. How does client-side routing work in React (e.g., React Router)?

**Answer:**
React is a UI library, not a framework — it has **no built-in router**. Libraries like **React Router** intercept browser navigation (using the History API) and render different components **without a full page reload**, preserving the SPA experience.

```jsx
import { BrowserRouter, Routes, Route, Link, useParams } from "react-router-dom";

function App() {
  return (
    <BrowserRouter>
      <nav>
        <Link to="/">Home</Link>
        <Link to="/users/1">User 1</Link>
      </nav>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/users/:id" element={<UserProfile />} />
        <Route path="*" element={<NotFound />} />
      </Routes>
    </BrowserRouter>
  );
}

function UserProfile() {
  const { id } = useParams(); // access dynamic route param
  return <p>User ID: {id}</p>;
}
```

---

### Q36. What is Code Splitting? How do `React.lazy` and `Suspense` work?

**Answer:**
Code splitting breaks your JS bundle into **smaller chunks** that load on demand, rather than shipping the entire app's JS upfront — improving initial load time.

```jsx
import { lazy, Suspense } from "react";

const Dashboard = lazy(() => import("./Dashboard")); // loaded only when needed

function App() {
  return (
    <Suspense fallback={<p>Loading dashboard...</p>}>
      <Dashboard />
    </Suspense>
  );
}
```

- `React.lazy()` wraps a dynamic `import()`, returning a component that loads its code **only when first rendered**.
- `Suspense` lets you show a **fallback UI** (spinner, skeleton) while the lazy component's code is being fetched.

```mermaid
flowchart LR
    A[Initial bundle loads] --> B[App renders]
    B --> C{User navigates to /dashboard}
    C --> D[Suspense shows fallback]
    D --> E[Dashboard chunk fetched over network]
    E --> F[Dashboard chunk loaded & rendered]
```

---

## 8. Testing & Error Handling

### Q37. What are Error Boundaries? How do you implement one?

**Answer:**
Error Boundaries are React components that **catch JavaScript errors** anywhere in their child component tree during rendering, in lifecycle methods, and in constructors — preventing the **entire app** from crashing, and showing a fallback UI instead.

```jsx
class ErrorBoundary extends React.Component {
  constructor(props) {
    super(props);
    this.state = { hasError: false };
  }

  static getDerivedStateFromError(error) {
    return { hasError: true };
  }

  componentDidCatch(error, info) {
    console.error("Caught by ErrorBoundary:", error, info);
  }

  render() {
    if (this.state.hasError) {
      return <h2>Something went wrong.</h2>;
    }
    return this.props.children;
  }
}

<ErrorBoundary>
  <UserProfile />
</ErrorBoundary>
```

⚠️ **Important limitation:** Error Boundaries **cannot** be written as functional components (no hook equivalent exists yet) and **don't catch errors** in: event handlers, async code (`setTimeout`, promises), server-side rendering, or errors thrown in the boundary itself.

---

### Q38. How do you test React components? What's the difference between Enzyme and React Testing Library (RTL)?

**Answer:**
**React Testing Library (RTL)** is the current industry standard, favoring tests that interact with components **the way a user would** (querying by visible text/role, simulating clicks) rather than testing internal implementation details.

```jsx
import { render, screen, fireEvent } from "@testing-library/react";
import Counter from "./Counter";

test("increments count when button is clicked", () => {
  render(<Counter />);

  const button = screen.getByRole("button", { name: /increment/i });
  fireEvent.click(button);

  expect(screen.getByText("Count: 1")).toBeInTheDocument();
});
```

| | Enzyme | React Testing Library |
|---|--------|--------------------------|
| Philosophy | Tests implementation details (shallow rendering, internal state/props) | Tests behavior as a user experiences it |
| Maintenance | Less actively maintained for modern React | Actively maintained, recommended by React team |
| Encourages | Brittle tests tied to internals | Resilient tests focused on UI/UX outcomes |

---

## 9. Quick Revision Cheatsheet

```mermaid
mindmap
  root((React.js))
    Basics
      JSX compiles to createElement
      Virtual DOM & Reconciliation
      Fiber architecture
    Components
      Functional vs Class
      Props read-only
      State internal & mutable
      HOCs / Render Props / Custom Hooks
    Hooks
      useState
      useEffect + cleanup
      useRef (no re-render)
      useMemo (memo value)
      useCallback (memo function)
      useReducer
      Rules of Hooks
    Rendering
      key prop importance
      React.memo
      what triggers re-render
    State Management
      Context API
      prop drilling
      lifting state up
      Redux/Zustand for complex state
    Forms
      Controlled vs Uncontrolled
      Synthetic Events
    Routing & Performance
      React Router
      lazy + Suspense
      useTransition / useDeferredValue
    Testing
      Error Boundaries
      React Testing Library
```

### 🔑 Most Important Things to Remember (0–5 yrs)

1. **State updates are asynchronous & batched** — don't rely on state being updated immediately after calling the setter.
2. **`key` props must be stable, unique IDs** — never array index for dynamic lists.
3. **`useEffect` cleanup function** is essential to avoid memory leaks (subscriptions, timers, stale fetch responses).
4. **`React.memo` + `useCallback`/`useMemo`** work together — memoizing a component is pointless if you pass it new object/function references every render.
5. **Context isn't a replacement for proper state management** at scale — it causes all consumers to re-render on value change.
6. **Controlled components** are the default choice for forms; reach for uncontrolled only for simple cases or file inputs.
7. Know **why** hooks have rules (call order consistency) — this is a frequently asked "explain internals" question.

---

## 📝 How to Use This File

- Read one section per day, attempt to answer **before** reading the explanation.
- For each "Answer", try writing your **own version of the code example** from scratch.
- Add new questions you encounter in real interviews to keep this growing as a personal reference.

---

## ⭐ Support This Repo

If you found this helpful for your React.js interview prep, consider giving the repo a **star ⭐** — it helps others discover it too!

## 🤝 Contributing

This is a living document — found a mistake, have a better explanation, or want to add a new question?

- 🐛 **Found an error?** Open a PR with the fix, or raise an issue.
- ➕ **Want to add a question?** Fork the repo, add your question (with explanation + example, following the existing format), and submit a PR.
- 💡 **Suggestions/improvements** are always welcome — diagrams, real interview experiences, edge cases, etc.

### How to contribute
```bash
# 1. Fork this repository
# 2. Clone your fork
git clone https://github.com/<your-username>/<repo-name>.git

# 3. Create a new branch
git checkout -b add-new-question

# 4. Make your changes, then commit
git add .
git commit -m "Add: question on <topic>"

# 5. Push and open a Pull Request
git push origin add-new-question
```

Thanks for helping make this a better resource for everyone preparing for React.js interviews! 🙌

---

*Happy interviewing! 🚀*
