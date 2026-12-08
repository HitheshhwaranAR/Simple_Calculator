# Ex04 Simple Calculator - React Project
## Date:17-11-2026
## Name : Hitheshhwaran A R
## Reg No : 212224040118

## AIM
To  develop a Simple Calculator using React.js with clean and responsive design, ensuring a smooth user experience across different screen sizes.

## ALGORITHM
### STEP 1
Create a React App.

### STEP 2
Open a terminal and run:
  <ul><li>npx create-react-app simple-calculator</li>
  <li>cd simple-calculator</li>
  <li>npm start</li></ul>

### STEP 3
Inside the src/ folder, create a new file Calculator.js and define the basic structure.

### STEP 4
Plan the UI: Display screen, number buttons (0-9), operators (+, -, *, /), clear (C), and equal (=).

### STEP 5
Create a new file Calculator.css in src/ and add the styling.

### STEP 6
Open src/App.js and modify it.

### STEP 7
Start the development server.
  npm start

### STEP 8
Open http://localhost:3000/ in the browser.

### STEP 9
Test the calculator by entering numbers and operations.

### STEP 10
Fix styling issues and refine content placement.

### STEP 11
Deploy the website.

### STEP 12
Upload to GitHub Pages for free hosting.

## PROGRAM
```
import { useEffect, useState } from "react";
import "./App.css";

const keys = ["AC", "±", "%", "÷", "7", "8", "9", "×", "4", "5", "6", "−", "1", "2", "3", "+", "⌫", "0", ".", "="];

function calculate(first, second, operator) {
  const a = Number(first);
  const b = Number(second);
  if (operator === "+") return a + b;
  if (operator === "−") return a - b;
  if (operator === "×") return a * b;
  if (operator === "÷") return b === 0 ? "Error" : a / b;
  return b;
}

function format(value) {
  if (value === "Error") return value;
  if (!Number.isFinite(Number(value))) return "Error";
  return String(Number(Number(value).toPrecision(12)));
}

function App() {
  const [display, setDisplay] = useState("0");
  const [previous, setPrevious] = useState("");
  const [operator, setOperator] = useState("");
  const [waiting, setWaiting] = useState(false);
  const [history, setHistory] = useState([]);

  function inputDigit(digit) {
    if (display === "Error" || waiting) {
      setDisplay(digit);
      setWaiting(false);
      return;
    }
    setDisplay(display === "0" ? digit : display.length < 14 ? display + digit : display);
  }

  function inputDecimal() {
    if (display === "Error" || waiting) {
      setDisplay("0.");
      setWaiting(false);
      return;
    }
    if (!display.includes(".")) setDisplay(display + ".");
  }

  function chooseOperator(nextOperator) {
    if (display === "Error") return;
    if (operator && !waiting) {
      const result = format(calculate(previous, display, operator));
      setDisplay(result);
      setPrevious(result);
    } else {
      setPrevious(display);
    }
    setOperator(nextOperator);
    setWaiting(true);
  }

  function equals() {
    if (!operator || waiting || display === "Error") return;
    const result = format(calculate(previous, display, operator));
    setHistory(items => [{ expression: previous + " " + operator + " " + display, result }, ...items].slice(0, 5));
    setDisplay(result);
    setPrevious("");
    setOperator("");
    setWaiting(true);
  }

  function clear() {
    setDisplay("0");
    setPrevious("");
    setOperator("");
    setWaiting(false);
  }

  function handleKey(key) {
    if (/^[0-9]$/.test(key)) return inputDigit(key);
    if (key === ".") return inputDecimal();
    if (["+", "-", "*", "/"].includes(key)) return chooseOperator(({ "-": "−", "*": "×", "/": "÷" })[key] || key);
    if (key === "Enter" || key === "=") return equals();
    if (key === "Escape") return clear();
    if (key === "Backspace") {
      if (!waiting) setDisplay(display.length > 1 ? display.slice(0, -1) : "0");
      return;
    }
  }

  useEffect(() => {
    function onKeyDown(event) {
      if (["Enter", "=", "Escape", "Backspace", "+", "-", "*", "/", "."].includes(event.key) || /^[0-9]$/.test(event.key)) {
        event.preventDefault();
        handleKey(event.key);
      }
    }
    window.addEventListener("keydown", onKeyDown);
    return () => window.removeEventListener("keydown", onKeyDown);
  });

  function press(key) {
    if (key === "AC") return clear();
    if (key === "±") return setDisplay(display === "Error" ? "0" : format(-Number(display)));
    if (key === "%") return setDisplay(display === "Error" ? "0" : format(Number(display) / 100));
    if (key === "⌫") return handleKey("Backspace");
    if (key === ".") return inputDecimal();
    if (key === "=") return equals();
    if (["+", "−", "×", "÷"].includes(key)) return chooseOperator(key);
    inputDigit(key);
  }

  return (
    <main className="page">
      <section className="calculator">
        <header className="topbar">
          <div className="brand"><span className="brand-icon">＋</span><div><h1>Calc<span>ly</span></h1><p>Simple Calculator</p></div></div>
          <span className="status"><i /> READY</span>
        </header>
        <div className="display">
          <div className="equation">{previous} {operator}</div>
          <div className="result" aria-live="polite">{display}</div>
        </div>
        <div className="keypad">
          {keys.map(key => <button key={key} onClick={() => press(key)} className={`key ${["÷", "×", "−", "+"].includes(key) ? "operator" : ""} ${key === "=" ? "equals" : ""} ${["AC", "±", "%"].includes(key) ? "utility" : ""} ${key === "⌫" ? "delete" : ""}`} aria-label={key === "⌫" ? "Backspace" : key}>{key}</button>)}
        </div>
        <footer className="calculator-footer"><span>⌨ Keyboard supported</span><span>Made with React</span></footer>
      </section>
      <aside className="history">
        <div className="history-heading"><div><p className="eyebrow">YOUR WORKSPACE</p><h2>Recent history</h2></div><button onClick={() => setHistory([])} className="clear-history">Clear</button></div>
        {history.length ? <div className="history-list">{history.map((item, index) => <div className="history-item" key={index}><span>{item.expression}</span><strong>= {item.result}</strong></div>)}</div> : <div className="empty-history"><div className="history-symbol">↗</div><p>No calculations yet</p><span>Your recent calculations will appear here.</span></div>}
        <div className="tip"><span>✦</span><p><strong>Quick tip</strong><br />Use your keyboard for faster calculations. Press Enter to get the result.</p></div>
      </aside>
    </main>
  );
}

export default App;
```


## OUTPUT
![alt text](<Screenshot 2026-12-08 134656.png>)

## RESULT
The program for developing a simple calculator in React.js is executed successfully.
