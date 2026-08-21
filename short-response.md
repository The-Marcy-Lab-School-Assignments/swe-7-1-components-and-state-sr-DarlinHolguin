# Short Response: Intro to React, Components, and useState

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1 — Components and JSX

What is a React component, and what is JSX? Explain how JSX differs from plain HTML. Use a brief code example to support your answer.

**Your answer:**

A **React component** is a function that returns **JSX**, every component is a part of the user interface and handles the rendering. JSX is an extension of JavaScript that lets you basically write HTML, keep in mind though what is written inside a component is **not** HTML, although it may appear so due to similar syntax it still is JSX.

JSX differs from plain HTML in the way that you have to write your HTML. When writing HTML syntax in a javascript file you can't use regular syntax names, for example in HTML if you wanted `<button class="active">` but in JSX it's `<button className="active">`. In JSX the `className` attribute gets converted into the HTML `class` attribute when rendered.

### Syntax example

```HTML
<button class="active">English</button>
```

```jsx
<button className={isActive ? "active" : ""}>{language}</button>
```

---

## Question 2 — The Build Step and Vite

A browser cannot run a `.jsx` file directly. Why not? Explain the role of a build step and what it means to "compile" code in simple terms.

**Your answer:**
A browser cannot run a `.jsx` file directly because browsers only understand HTML, CSS, and plain JavaScript. When writing JSX the browser doesn't recognize this syntax, this is why there is compilation, compilation is the process of turning this JSX into something readable that the browser can read. Without compilation, the browser has no way of rendering your contents onto the website.

---

## Question 3 — useState

What does `useState` return, and what are the two things you get back from it? Describe how to use those values to render data and to update that data.

**Your answer:**
`useState` returns an array with two things which are the current state value and a setter function. They look something like this `const [condition, setCondition] = useState(initialValue)`, the initial value is what the state defaults to and starts as. You use the state value directly onto your **JSX** to display data, and whenever you want to update it then we can call the setter function which triggers the components to re-render with the new value.

### Example

```js
const [isComplete, setIsComplete] = useState(false);

{
  isComplete ? "✅" : "⬜"; // This line is rendering the value.
}

setIsComplete((current) => !current); // Here this line is updating the value.
```

---

## Question 4 — Lifting State Up

What does it mean to "lift state up," and when is it necessary? Use a concrete example.

**Your answer:**
What it means to "lift state up" is when you move a state into a **parent component** so that multiple **child components** can access it or update it through the props. This can become necessary when two sibling components need to share the same data. Since data in **React** only travels down through props, neither sibling can directly reach into each other's state. A good example of this can be a counter application where one component has a button to increase the count and the other displays it, since neither can access each other's state directly, the `count` state lives in the parent `App` and gets passed down to both as props.

---

## Question 5 — Bug Fix

The component below has a bug. When the user clicks "Add Cherries," the list never updates on screen. Identify what is wrong, write the corrected code, and explain **why** the original code fails in React.

```jsx
const ShoppingList = () => {
  const [items, setItems] = useState(["apples", "bananas"]);

  const addItem = () => {
    items.push("cherries");
    setItems(items);
  };

  return (
    <>
      <ul>
        {items.map((item, i) => (
          <li key={i}>{item}</li>
        ))}
      </ul>
      <button onClick={addItem}>Add Cherries</button>
    </>
  );
};
```

**Your answer:**

The bug identified is that `items.push("cherries")` mutates the array directly instead of creating a new one. Since `push()` changes the original array in place, when `setItems(items)` runs, React is looking at the same array reference it had before. In React's eyes nothing has changed, so it skips the re-render entirely and the frontend doesn't update.

### Fixed Code

```jsx
const ShoppingList = () => {
  const [items, setItems] = useState(["apples", "bananas"]);

  const addItem = () => {
    setItems([...items, "cherries"]);
  };

  return (
    <>
      <ul>
        {items.map((item, i) => (
          <li key={i}>{item}</li>
        ))}
      </ul>
      <button onClick={addItem}>Add Cherries</button>
    </>
  );
};
```

## The reason the original code fails in React is because React checks whether the state has undergone any changes through the comparison of references. It doesn't check if the actual values inside are different, so since `push()` mutates the array instead of replacing it, the reference stays the exact same even though the content within the array did undergo changes.
