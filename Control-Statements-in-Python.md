
# INTRODUCTION

Python control statements are used to control the order in which instructions are executed in a program. They help a program make decisions, repeat operations, and change the normal flow of execution.

Instead of executing every statement from top to bottom, control statements allow Python programs to respond differently depending on conditions and situations.

**Types of Control Statements in Python**

[Python control statements](https://www.tpointtech.com/control-statements-in-python) can broadly be divided into three categories:

Conditional Statements
Loop Statements
Jump Statements

These statements are important for creating logical, flexible, and interactive Python programs.

**1. Conditional Statements**

Conditional statements are used when a program needs to make a decision. Python evaluates a condition and executes a particular block of code depending on whether the condition is True or False.

The commonly used conditional statements are:

if
if-else
if-elif-else
if Statement

The if statement executes a block of code only when a specified condition is true.

age = 20

if age >= 18:
    print("Eligible to vote")

Output:

Eligible to vote

In this example, the condition age >= 18 is true, so the statement inside the if block is executed.

if-else Statement

The if-else statement provides two possible execution paths. The if block runs when the condition is true; otherwise, the else block runs.

number = 7

if number % 2 == 0:
    print("Even number")
else:
    print("Odd number")

Output:

Odd number
if-elif-else Statement

When a program needs to check multiple conditions, if-elif-else can be used. Python checks the conditions in order and executes the first matching block.

marks = 75

if marks >= 90:
    print("Grade A")
elif marks >= 60:
    print("Grade B")
else:
    print("Grade C")

Output:

Grade B

**2. Loop Statements**

Loop statements allow a program to execute the same block of code repeatedly. They are useful when working with collections, processing data, or performing repetitive operations.

Python mainly provides two types of loops:

for loop
while loop
for Loop

The for loop is commonly used to iterate over an iterable such as a list, tuple, string, or range.

languages = ["Python", "Java", "C++"]

for language in languages:
    print(language)

Output:

Python
Java
C++

The loop takes each element from the list and executes the code inside the loop.

while Loop

A while loop repeatedly executes its block as long as its condition remains true.

count = 1

while count <= 5:
    print(count)
    count += 1

Output:

1
2
3
4
5

The value of count increases after every iteration. Once the condition becomes false, the loop stops.

**3. Jump Statements**

Jump statements are used to alter the normal execution of a loop or code block. Python commonly uses the following statements:

break
continue
pass
break Statement

The break statement immediately terminates the loop in which it appears.

for number in range(1, 10):
    if number == 5:
        break
    print(number)

Output:

1
2
3
4

When number becomes 5, the break statement stops the loop.

continue Statement

The continue statement skips the current iteration and moves to the next iteration of the loop.

for number in range(1, 6):
    if number == 3:
        continue
    print(number)

Output:

1
2
4
5

Here, the number 3 is skipped, while the loop continues with the remaining values.

**pass Statement**

The pass statement does nothing when executed. It is useful as a placeholder when a block of code is required syntactically but its implementation has not yet been written.

for number in range(1, 4):
    if number == 2:
        pass
    print(number)

Output:

1
2
3

Unlike continue, pass does not skip the iteration.

**Why Are Control Statements Important?**

Control statements are an essential part of Python programming because they allow developers to:

Make decisions based on conditions
Repeat operations efficiently
Stop loops when required
Skip selected iterations
Build logical program flows
Reduce repetitive code
Create more flexible applications

Without control statements, programs would have very limited ability to respond to different conditions or process repeated tasks.

Example Combining Control Statements

The following example combines a conditional statement and a loop:

for number in range(1, 11):
    if number % 2 == 0:
        print(number, "is even")
    else:
        print(number, "is odd")

Output:

1 is odd
2 is even
3 is odd
4 is even
5 is odd
6 is even
7 is odd
8 is even
9 is odd
10 is even

This example demonstrates how a for loop can repeatedly execute an if-else decision.

**Conclusion**

Control statements provide the foundation for controlling program execution in Python. Conditional statements are useful for decision-making, loops are used for repetition, and jump statements provide additional control over loop execution.

Understanding if, if-else, if-elif-else, for, while, break, continue, and pass is important for anyone learning Python programming. These concepts are widely used in beginner programs as well as larger Python applications.