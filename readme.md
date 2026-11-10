# Python OOP Practice

Interview-style Object-Oriented Programming problems in Python. Every problem has a spec, a solution, and a test script so each solution can be verified by running a single command.

**Focus:** writing clean, correct OOP code and being able to explain the concept behind it (the way an interviewer would ask).

---

## Topics

| # | Topic | Concepts covered | Status |
|---|-------|------------------|--------|
| 1 | Classes and Objects | `__init__`, `self`, class vs instance variables | Planned |
| 2 | Encapsulation | private and protected attributes, name mangling, `@property`, validation | In progress |
| 3 | Abstraction | `abc.ABC`, `@abstractmethod`, abstract properties | In progress |
| 4 | Inheritance | single, multilevel, multiple, hierarchical, hybrid, `super()`, MRO | In progress |
| 5 | Polymorphism | method overriding, method overloading (simulated), duck typing, operator overloading | In progress |
| 6 | Inner Classes | nested classes, linking inner to outer instance | Done |
| 7 | Magic Methods | `__str__`, `__repr__`, `__eq__`, `__lt__`, `__len__`, `__iter__` | Planned |
| 8 | Exception Handling | specific `except`, custom errors, `else` / `finally` | Planned |

---

## Project structure

```
python-oop-practice/
├── README.md
├── .gitignore
│
├── 01_classes_and_objects/
│
├── 02_encapsulation/
│   ├── wallet.py
│   └── test_wallet.py
│
├── 03_abstraction/
│   └── report_generator.py
│
├── 04_inheritance/
│   ├── single/
│   │   ├── product.py
│   │   └── test_product.py
│   ├── multilevel/
│   ├── multiple/
│   ├── hierarchical/
│   └── hybrid/
│
├── 05_polymorphism/
│   ├── method_overriding/
│   │   ├── cards.py
│   │   ├── test_cards.py
│   │   ├── notification.py
│   │   └── test_notification.py
│   ├── method_overloading/
│   │   └── area_calculator.py
│   ├── duck_typing/
│   └── operator_overloading/
│
├── 06_inner_classes/
│   └── car_engine.py
│
├── 07_magic_methods/
│
└── 08_exception_handling/
```

---

## How to run

Requirements: Python 3.9 or newer. No external libraries needed.

Run any solution file directly:

```bash
python 02_encapsulation/wallet.py
```

Run a test script (from inside the topic folder):

```bash
cd 04_inheritance/single
python test_product.py
```

A test run prints one line per test and a summary:

```
PASS  test_01_product_attributes
PASS  test_02_product_final_price_is_price
...
45/45 tests passed
```

---

## Sample problems

| Problem | Topic | What it practices |
|---------|-------|-------------------|
| Wallet | Encapsulation | private balance, read-only property, validation |
| Product and DiscountedProduct | Single inheritance | `super()`, overriding `final_price()`, dynamic dispatch |
| Card payments | Method overriding | one shared `pay()` with per-class `charge_fee()` |
| Notification dispatcher | Polymorphism | same call, different behavior, no type checks |
| Area calculator | Method overloading | `*args` and `**kwargs` to simulate overloading |
| Money | Operator overloading | `__add__`, `__sub__`, `__eq__`, `__lt__` |
| Car and Engine | Inner class | nested class instantiated via `self.Engine(...)` |

---

## Rules followed in every solution

- Calculation methods **return numbers**; formatting happens only in `__str__` / `print`.
- Overridden methods keep the **same signature** as the parent.
- `super().__init__()` is called inside `__init__` and nowhere else.
- Exceptions are caught **specifically** (`except ValueError`), never with a bare `except:`.
- Shared behavior is written **once** in the parent class and is not overridden.


  This repository is updated regularly as new topics are completed.
