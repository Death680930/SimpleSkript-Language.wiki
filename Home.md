# 📘 SimpleSkript Language Guide

SimpleSkript is a lightweight scripting language designed to feel natural and human-readable while giving you full power to manipulate HTML, CSS, variables, arrays, events, and logic — all without writing JavaScript directly.

This guide assumes you know **nothing at all**, and teaches everything.

---

# 🚀 What is SimpleSkript?

SimpleSkript:

* Uses simple “English-like” commands
* Can control variables
* Can update HTML and CSS
* Can create DOM elements
* Can listen for events
* Can do nearly everything JavaScript can, but easier

Files use:

```
.ss
```

---

# ✨ Basic Concepts

---

## 📦 Variables

### **Create a variable**

```
set {name} to "Death"
set {age} to 17
set {score} to 0
```

### **Reassign**

```
set {score} to 100
```

### **Alternative syntax**

```
let {score} = 100
```

### **Use variables**

```
alert({score})
say {name}
```

---

# 🧮 Numbers, Strings, Arrays

### Numbers

```
set {x} to 10
set {y} to 3.14
```

### Strings

```
set {msg} to "Hello!"
```

### Arrays

```
let {foods} = ["apple", "banana", "orange"]
```

### Access array item

```
set {favorite} to {foods}[1]
```

---

# 🗂 Control Flow

---

## 🔷 If Statements

```
if {score} > 10:
    say "Nice!"
end
```

### If/Else

```
if {age} >= 18:
    say "Adult"
else:
    say "Minor"
end
```

### If / Elseif / Else

```
if {x} == 1:
    ...
elseif {x} == 2:
    ...
else:
    ...
end
```

---

# 🔁 Loops

### Repeat

```
repeat 5 times:
    say "hi"
end
```

### While

```
while {score} < 10:
    ...
end
```

### For each item

```
for {food} in {foods}:
    say {food}
end
```

---

# 🕒 Waiting

### Wait for seconds

```
wait 2:
    say "2 seconds passed"
end
```

This is like JavaScript `setTimeout`.

---

# 🌐 DOM Manipulation (HTML)

SimpleSkript can fully control HTML elements.

---

# 🏷 Finding Elements

You may use **many variations** — all valid:

## By ID

```
element with id "title"
the element with id "title"
the element with the id "title"
element with the id "title"
```

## By Class

```
element with class "box"
elements with class "item"
```

## Query selector

```
query "#title"
the query "#title"
```

---

# 🏗 Creating Elements

### Generic element

```
set {box} to a new element
```

### Specific tags

```
set {btn} to a new button
set {title} to a new h1 with id "header"
```

### Input fields

```
set {pw} to a new input with id "pw" of type "password"
set {pw} to a new input with placeholder "Enter password"
```

### Full multi-attribute

```
set {input} to a new input with id "email" of type "text" with placeholder "Email..."
```

---

# 📌 Modifying Elements

### Text

```
set {el}'s text to "Hello"
set the text of {el} to "Hello"
```

### HTML

```
set {el}'s html to "<b>bold</b>"
```

### CSS

```
set {el}'s css "color" to "red"
set the css "font-size" of {el} to "20px"
```

### Attributes

```
set {img}'s attribute "src" to "photo.png"
```

### Value

```
set {input}'s value to "New value"
```

---

# 🔗 Appending Elements

```
append {box} to {container}
append {input} to element with id "form"
```

---

# 🖱 Events

---

## Click Event

```
on {button} click:
    alert("Clicked!")
end
```

## Keyboard Event

```
on {input} keydown:
    ...
end
```

## Input/Change Event

```
on {input} input:
    ...
end
```

---

# 🔔 Dialogs

### Alert

```
alert "Hello!"
alert({msg})
```

### Prompt

```
set {answer} to prompt "Enter your name:"
```

---

# 🧩 Functions

### Define

```
define greet(name):
    alert("Hello " + name)
end
```

### Call

```
call greet("Death")
```

---

# 📚 Full Example

```
set {output} to element with id "output"
set {output}'s text to "Welcome!"

set {input} to a new input with id "username" with placeholder "Your name..."
append {input} to {output}

set {btn} to a new button with id "submit"
set {btn}'s text to "Submit"
append {btn} to {output}

on {btn} click:
    alert("Hello " + {input}.value)
end
```

---

# 🎉 You Now Know SimpleSkript

You can now:

* Use variables
* Control HTML elements
* Add event listeners
* Create UI
* Run loops
* Use conditions
* Make everything interactive

<sub>- Guide by A.I. If you need help please let me know!</sub>