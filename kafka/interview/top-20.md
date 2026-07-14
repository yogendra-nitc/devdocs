---
layout: default
title: Interview Questions
topic: kafka
chapter: Interview Questions
---

Python is **dynamically typed** — you don't declare types explicitly; they are inferred at runtime.

## Declaring Variables

No keyword needed. Just assign a value:

```python
age = 25
price = 9.99
name = "Alice"
is_active = True
```

## Built-in Data Types

| Type | Example | Notes |
|------|---------|-------|
| `int` | `42` | Whole numbers |
| `float` | `3.14` | Decimal numbers |
| `str` | `"hello"` | Text, use `"` or `'` |
| `bool` | `True / False` | Must be capitalized |
| `list` | `[1, 2, 3]` | Ordered, mutable |
| `dict` | `{"key": "val"}` | Key-value pairs |

## Type Checking

```python
x = 42
print(type(x))        # <class 'int'>
print(isinstance(x, int))   # True
```

<div class="note">
  Python variables are just <strong>references</strong> to objects in memory. Reassigning doesn't change the original object.
</div>

## Multiple Assignment

```python
a, b, c = 1, 2, 3
x = y = z = 0       # all point to same value
```

<div class="important">
  ⚠️ <strong>Important:</strong> Python is case-sensitive. <code>Name</code> and <code>name</code> are different variables.
</div>

## Interview Questions

<div class="qa-block">
  <div class="q">Q: What is the difference between mutable and immutable types?</div>
  <div class="a">Immutable types (int, str, tuple) cannot be changed after creation. Mutable types (list, dict, set) can be modified in-place.</div>
</div>

<div class="qa-block">
  <div class="q">Q: How does Python handle type conversion?</div>
  <div class="a">Python supports explicit conversion using built-in functions like <code>int()</code>, <code>str()</code>, <code>float()</code>. Implicit conversion (coercion) happens in some operations like <code>int + float → float</code>.</div>
</div>
