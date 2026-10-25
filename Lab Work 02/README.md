---

# 💻 SEC-532 | Software Design & Architecture | Lab 02

This lab focuses on understanding and implementing **Domain Modeling and Abstraction Concepts** in software development. Students will learn how to extract candidate domain classes from real-world scenarios, define structural object states (attributes) and behaviors (methods), differentiate between physical and pure software entities, and intentionally apply abstraction filters through practical lab tasks.

---

# ⭐ Task 1: Domain Selection and Noun-Phrase Identification
## 🔍 Overview

This program/exercise demonstrates the core foundational steps of building an architectural model from physical system workflows. It takes a simple real-world **Online Banking System** scenario, processes text to extract implicit noun phrases, and classifies structural components by sorting domain entities from operational helper labels.

## 🎯 Objective

To master domain parsing rules, differentiate runtime platform constraints from semantic models, and isolate essential structural system entities.

## ✔️ Output

Extracts clean candidate domain elements: `Customer`, `Account`, `Transfer`, `Transaction`, `Statement`, `Bank`, `Branch`, `Debit Card`, `Beneficiary`, and `Bill Payment`.

## ✍️ Learning Outcomes

- Process raw problem constraints into distinct domain boundaries
- Differentiate structural data variables from architectural system entities
- Apply criteria to drop environment references like "app" or "system"

---

# ⭐ Task 2: State and Behavior Modeling
## 🔍 Overview

This exercise builds the detailed object blueprints for three structural anchors of the banking core: `Customer`, `Account`, and `Transaction`. It isolates data definitions (attributes/state) from structural logic methods (behaviors), defining type properties and argument dependencies.

## 🎯 Objective

To map out physical properties into clear software type schemas, establishing distinct operational roles for every core class.

## ✔️ Output

Displays a fully typed design structure mapping out:
- **`Customer`**: State (`customerID`, `name`) and communication actions (`transferMoney()`, `viewBalance()`).
- **`Account`**: State variables (`accountNumber`, `balance`) and balance mutators (`deposit()`, `withdraw()`).
- **`Transaction`**: Immutable variables (`transactionID`, `amount`, `date`) and metadata filters.

## ✍️ Learning Outcomes

- Translate dynamic real-world responsibilities into static type signatures
- Enforce clear data scoping bounds across intersecting object states

---

# ⭐ Task 3: Pragmatic Model Abstraction
## 🔍 Overview

This task demonstrates the application of the Abstraction filter by choosing what to discard from the software system template. It explicitly removes non-relevant real-world properties from the user entities, optimizing data efficiency and maintenance boundaries.

## 🎯 Objective

To eliminate scope creep, maintain minimal footprint profiles, and ensure software entities only contain domain-relevant properties.

## ✔️ Output

A clean, specialized data design that strips away non-banking attributes (such as user biometric dimensions, colors, hobbies, or physical office architecture blueprints).

## ✍️ Learning Outcomes

- Evaluate structural data bounds using problem relevance filters
- Avoid code design anti-patterns by trimming bloat from entity schemas

---

# ⭐ Task 4: Pure Software Objects Design
## 🔍 Overview

This task covers the design of synthesized system elements that do not have a physical real-world counterpart but are needed to handle system workflows. It models a dedicated `TransferValidator` component to unify business rules in a centralized validation module.

## 🎯 Objective

To create cohesive architectural helper objects that encapsulate isolated logic rules without making standard data entities messy.

## ✔️ Output

Successfully establishes a decoupled validation object handling safe transaction operations (verifying balances, checking beneficiary existence, and enforcing account caps).

## ✍️ Learning Outcomes

- Identify when to use non-real-world components for better system design
- Apply decoupling patterns to isolate validation checks from data storage entities

---

# 📊 Comparison: Real-World Concepts vs. Software Objects

| Object Type / Concept | Category | Primary Purpose | Architectural Behavior |
|---|---|---|---|
| **`Customer`** | Domain Entity | Models system users and entry triggers | Tracks personal data state and initializes financial transfers |
| **`Account`** | Domain Entity | Encapsulates financial state | Updates balances and monitors transaction logs safely |
| **`Transaction`** | Domain Entity | Logs historical data footprints | Stores structural data values immutably after verification |
| **`TransferValidator`** | Pure Software Object | Unifies business logic filters | Evaluates balances and limits before processing mutations |
| **`Balance`** | Class Attribute | Stores scalar data metrics | acts as an internal state counter inside the Account boundary |

---

## 📚 Reference

- **SOLID Principles** — Object-Oriented Software Design Patterns
- **UML Distilled** — Unified Modeling Language Domain Artifacts
- **Applying UML and Patterns** — Craig Larman (Conceptual Class Frameworks)

---
