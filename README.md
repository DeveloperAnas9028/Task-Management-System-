# 🚀 DOM Explorer: Interactive Task Manager Using Pure JavaScript

A highly optimized, production-grade Task Manager application built strictly using **Vanilla JavaScript** and **Core DOM APIs**. This project completely avoids external frameworks/libraries and demonstrates a deep understanding of the Browser Rendering Pipeline, Event Cascading, and State-Driven DOM manipulation.

---

## 🎯 Technical Concepts Explained

### 1. Tokenization
Tokenization is the absolute first phase in the browser's rendering pipeline. The rendering engine (like Blink or WebKit) takes the raw bytes of the HTML document and converts them into distinct, meaningful tokens (such as Start Tags, End Tags, Attribute Names, and Text Values) based on the HTML5 specification standard. It is a lexical analysis process that breaks down continuous code strings into identified standard building blocks.

### 2. Parsing
Parsing immediately follows tokenization. The browser takes the stream of generated tokens and runs them through a structured syntax analysis algorithm. This process verifies the legal structure of the code against grammar rules and processes nested syntax elements to build an abstract nested architectural framework. It is the engine's core translation phase before creating runtime objects.

### 3. DOM Tree (Document Object Model Tree)
The DOM Tree is the structural runtime representation of the HTML document in memory. During the parsing phase, the browser translates tokens into specific Node Objects (Elements, Text, Comments). These nodes are linked into a parent-child hierarchical tree structure. The DOM serves as the programmatic interface allowing JavaScript to dynamically read, query, and modify the document structure in real-time.

### 4. CSSOM Tree (CSS Object Model Tree)
While building the DOM, the browser encounters style tags and external stylesheets. It parses these style sheets and maps out a map of structural design blocks called the CSSOM Tree. Every node contains precise computed style values that will affect the layout. Just like the DOM, the CSSOM is structured hierarchically, enabling style inheritance down the cascades.

### 5. Render Tree
The Render Tree is the final combined structure created by intersecting the **DOM Tree** and the **CSSOM Tree**. The browser engine traverses the DOM and maps out active structural nodes, then applies matching computed styles from the CSSOM. 
> ⚠️ **Key Note:** Nodes that are structurally hidden or explicitly set to `display: none` are completely omitted from the Render Tree as they do not take physical space on the viewport.

---

## ⚡ JavaScript Architecture & Event Mechanics

### 6. Event Bubbling
Event Bubbling defines the default propagation phase of the browser's event flow model. When an event fires on a specific targeted node (Child), that event travels sequentially upward through its ancestors (Parent, Grandparent, Body, Document) in a **Bottom-to-Top** flow. This allows parent wrappers to automatically detect inner interactive updates without directly listening to the internal leaf nodes.

### 7. Event Capturing (Trick phase)
Event Capturing (also known as the trickling phase) acts as the exact inverse phase of bubbling. The execution flow processes downward from the root element down to the target node (**Top-to-Bottom**). To intercept an event during this phase, the listener must explicitly declare the `{ capture: true }` property parameter option during invocation.

### 8. Event Delegation
Event Delegation is a critical performance optimization pattern. Instead of micro-managing and attaching separate active event listeners onto hundreds of dynamic task items (which introduces major memory overhead and causes leakage), a **single listener** is bound directly onto a permanent parent wrapper container (`.tasks`). Utilizing the event state property `e.target`, the parent monitors inner bubbles and runs delegated updates based on element identification markers (such as classes or `data-*` datasets).

---

## 🛠️ Features Implemented
* **Strict Vanilla DOM Manipulation:** Created via explicit `createElement()`, `createTextNode()`, and `.append()`. No `.innerHTML` utilization for new cards.
* **Real-time Metrics Dashboard:** State-driven live computations for Total, Pending, and Completed counters.
* **Dual Tone Theme Integration:** Complete adaptive structural toggle utilizing `data-theme` and custom attributes.
* **Interactive Propagation Laboratory:** An isolated interactive interface providing live tracking outputs simulating standard Bubbling vs Capturing behaviors simultaneously.
