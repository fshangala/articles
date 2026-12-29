---
title: "Programming language"
seoTitle: "Programming languages"
seoDescription: "Explains what a programming language is and how to use python to write computer programs in vscode"
datePublished: 2026-12-29T18:27:17.283Z
cuid: cmy91g4ov000102qveuz389ae
slug: programming-language
cover: https://cdn.hashnode.com/uploads/covers/6687afc335eeab9403bc2e1a/058b3ee1-4121-4e67-820c-2754a5205276.jpg
ogImage: https://cdn.hashnode.com/uploads/og-images/6687afc335eeab9403bc2e1a/e1ee31d9-ae81-41a9-81a1-90f896c3264e.jpg
tags: python, vs-code, python-beginner, vscode-extensions

---

# 🐍 Coding Lesson 1: Talking to Computers & Chef Python!

**Welcome to Python Programming!** Today you set up your coding kitchen and took your very first step into telling computers what to do. Here is a summary of everything we learned.

---

### 1\. Setting Up Our Kitchen: Visual Studio Code (VS Code) 🛠️

Before a chef can cook, they need a kitchen and the right tools. Today, we used **VS Code** as our coding workspace and installed three helpful extensions (power-ups) to make writing Python super smooth:

1. **Python:** Teaches VS Code how to understand and run Python code.
2. **Pylance:** Acts like a smart spell-checker that gives helpful hints and spots typos before we even run our code.
3. **Python Debugger:** Helps us hunt down and fix bugs (mistakes) step-by-step if something doesn't work as expected.

**Quick Recap — How to Check or Enable Extensions:**

- Click the **Extensions icon** on the left sidebar (it looks like four little squares).
- Type the extension name in the search box, click **Install**, and make sure it is **Enabled**!

**Handy Keyboard Shortcuts We Learned:**

- **Highlight All (**`Ctrl + A`**):** Selects everything on your screen.
- **Copy (**`Ctrl + C`**):** Makes a copy of whatever you highlighted.
- **Cut (**`Ctrl + X`**):** Moves whatever you highlighted so you can put it somewhere else.
- **Save (**`Ctrl + S`**):** Saves your work so you don't lose your code! *(Remember to always save before running your code!)*

---

### 2\. Why Must Our Files End in `.py`? 📁

Every file name on a computer has two parts separated by a dot (`.`): **the name** (like `adder`) and **the file extension** (like `.py`). Think of a file extension like a **label on a kitchen jar**—it tells your computer what is inside the file and how to use it:

- `.jpg` or `.png` ➔ A picture
- `.mp3` ➔ A song or sound
- `.txt` ➔ Plain text notes
- `.py` ➔ **A Python program!**

**Why** `.py` **is super important:**

- **Turns on Python superpowers:** As soon as VS Code sees `.py`, it wakes up the **Python** and **Pylance** extensions, giving you color-coded text and helpful hints.
- **Brings up the Play button:** Without `.py`, VS Code thinks your file is just a plain note and won't show the **Run (▶)** button to execute your code.

*(💡* ***Pro-Tip:*** *If you ever type Python code and all the text stays plain white with no colors, check that your file name ends with* `.py`*!)*

---

### 3\. What is a Program & a Programming Language?

- **A Program:** A step-by-step set of instructions that tells a computer how to complete a task—just like a **recipe** tells a chef how to make a delicious **egg omelet**!
- **A Programming Language:** Computers don't speak English or Hindi the way humans do. A programming language is a special language that both humans and computers can understand so we can write those instructions clearly.
- **Python:** Today, we started using **Python**, one of the most popular programming languages in the world (used to build games, apps, and even space rockets!).

---

### 4\. How Computers Think: Input ➔ Processing ➔ Output

Every computer program—from a simple calculator to a giant video game—follows three main steps, just like **Chef Python cooking an omelet**:

1. **Input (Gathering Ingredients):** Getting information from the user (like cracking eggs, chopping onions, and adding salt).
2. **Processing (Cooking on the Stove):** The computer thinks, calculates, or mixes the information using the rules we gave it.
3. **Output (Serving on a Plate):** Showing the final result back to the user on the screen.

---

### 5\. Today’s Code: The Python Adder! ➕

We wrote a real Python program in VS Code that asks for two whole numbers (**integers**), adds them together, and shows the answer.

```python
# 1. INPUT: Ask the user for two numbers
a = input("Enter the first number: ")
b = input("Enter the second number: ")

# 2. PROCESSING: Add the numbers together and save the answer in 'c'
c = int(a) + int(b)

# 3. OUTPUT: Show the final answer on the screen
print(c)
```

#### 🔍 Breaking Down the Code:

- `a`**,** `b`**, and** `c` **(Variables):** Think of these like labeled kitchen jars or bowls that store our information in the computer's memory.
- `input(...)`**:** Pauses the program and waits for the user to type something.
- `int(a)` **and** `int(b)`**:** By default, `input()` treats what you type like text. Wrapping `a` and `b` inside `int(...)` converts them into **integers** (whole numbers, like `5` or `12`) so Python can do math with them instead of just sticking the text together!
- `c = int(a) + int(b)`**:** Adds the two numbers together and puts the result into `c`.
- `print(c)`**:** Displays whatever is stored inside `c` onto the screen.

---

### 🏆 3 Quick Practice Exercises

Try creating a new `.py` file in VS Code for each of these mini-programs before our next class! *(Hint: In Python,* `-` *is for subtraction, and* `*` *is for multiplication.)*

#### Exercise 1: Chef’s Omelet Calculator 🍳

Imagine you are making omelets for your family, and every omelet needs **2 eggs**.

- **Task:** Write a program that asks the user how many omelets they want to make (`omelets`), multiplies that number by `2`, and prints the total number of eggs needed.

#### Exercise 2: Cricket Score Tracker 🏏

A batter scores runs in two different overs.

- **Task:** Ask the user for the runs scored in **Over 1** (`over1`) and **Over 2** (`over2`). Add them together and print the total runs scored!

#### Exercise 3: Pocket Money Leftover 💰

You have some pocket money in Rupees (`₹`), and you buy a snack at the canteen.

- **Task:** Ask the user how much money they started with (`total_money`) and how much the snack cost (`snack_cost`). Subtract the cost from the total and print how much money is left.

---

### 💡 Answer Key (Try them yourself before peeking!)

**Exercise 1:**

```python
omelets = input("How many omelets do you want to make? ")
eggs = int(omelets) * 2
print(eggs)
```

**Exercise 2:**

```python
over1 = input("Runs in Over 1: ")
over2 = input("Runs in Over 2: ")
total_runs = int(over1) + int(over2)
print(total_runs)
```

**Exercise 3:**

```python
total_money = input("Enter your pocket money (₹): ")
snack_cost = input("Enter the cost of the snack (₹): ")
money_left = int(total_money) - int(snack_cost)
print(money_left)
```

[Python icons created by Magnific - Flaticon](https://www.flaticon.com/free-icons/python "python icons")