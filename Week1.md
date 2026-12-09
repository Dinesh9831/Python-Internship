
# YuvaIntern – Python Programming Winter Internship

## Week 1: Python Basics

### 1. Introduction to Python

This week covers the fundamentals of Python programming.

**Concepts Covered:**
- Variables
- Data Types
- User Input
- Type Conversion
- Conditional Statements
- Arithmetic Operators
- For Loops

**Reference:**
- [Python Introduction](https://docs.python.org/3/tutorial/introduction.html)
- [Python Control Flow](https://docs.python.org/3/tutorial/controlflow.html)

---

## 2. Task 1: Simple Calculator

### Objective
Create a simple calculator that performs addition, subtraction, multiplication, and division based on user input.

### Python Code

```python
num1 = float(input("Enter first number: "))
num2 = float(input("Enter second number: "))
operator = input("Enter operator (+, -, *, /): ")

if operator == "+":
    print("Result:", num1 + num2)
elif operator == "-":
    print("Result:", num1 - num2)
elif operator == "*":
    print("Result:", num1 * num2)
elif operator == "/":
    if num2 == 0:
        print("Error: Cannot divide by zero.")
    else:
        print("Result:", num1 / num2)
else:
    print("Error: Invalid operator.")
```

### Test Case 1: Multiplication

**Input:**
```text
Enter first number: 12
Enter second number: 4
Enter operator (+, -, *, /): *
```

**Output:**
```text
Result: 48.0
```

### Test Case 2: Division by Zero

**Input:**
```text
Enter first number: 10
Enter second number: 0
Enter operator (+, -, *, /): /
```

**Output:**
```text
Error: Cannot divide by zero.
```

---

## 3. Task 2: Student Marks and Grade Calculator

### Objective
Create a Python program that accepts marks for five subjects, calculates the total and percentage, and assigns a grade.

### Grading System

| Percentage | Grade |
|---|---|
| 80% and above | A |
| 65% to below 80% | B |
| 50% to below 65% | C |
| 40% to below 50% | D |
| Below 40% | Fail |

### Python Code

```python
total = 0
valid = True

for i in range(1, 6):
    mark = float(input(f"Enter marks for subject {i} (0-100): "))

    if mark < 0 or mark > 100:
        valid = False

    total = total + mark

if not valid:
    print("Error: Marks must be between 0 and 100.")
else:
    percentage = (total / 500) * 100

    if percentage >= 80:
        grade = "A"
    elif percentage >= 65:
        grade = "B"
    elif percentage >= 50:
        grade = "C"
    elif percentage >= 40:
        grade = "D"
    else:
        grade = "Fail"

    print("Total:", total, "/ 500")
    print(f"Percentage: {percentage:.2f}%")
    print("Grade:", grade)
```

### Test Case 1: Passing Result

**Input:**
```text
Enter marks for subject 1 (0-100): 85
Enter marks for subject 2 (0-100): 78
Enter marks for subject 3 (0-100): 92
Enter marks for subject 4 (0-100): 74
Enter marks for subject 5 (0-100): 88
```

**Output:**
```text
Total: 417.0 / 500
Percentage: 83.40%
Grade: A
```

### Test Case 2: Fail Result

**Input:**
```text
Enter marks for subject 1 (0-100): 30
Enter marks for subject 2 (0-100): 25
Enter marks for subject 3 (0-100): 40
Enter marks for subject 4 (0-100): 35
Enter marks for subject 5 (0-100): 20
```

**Output:**
```text
Total: 150.0 / 500
Percentage: 30.00%
Grade: Fail
```

---

## 4. Concepts Practised

- Python Variables and Data Types
- User Input and Type Conversion
- Arithmetic Operations
- Conditional Statements
- For Loops
- Input Validation
- Basic Error Handling

---

## 5. Conclusion

In Week 1 of the YuvaIntern Python Programming Winter Internship, I practised fundamental Python concepts through two practical programs.

The Simple Calculator performs basic arithmetic operations and handles division by zero and invalid operators.

The Student Marks and Grade Calculator accepts marks for five subjects, validates the input range, calculates the total and percentage, and determines the final grade.

These exercises strengthened my understanding of Python fundamentals and basic programming logic.

---

## 6. Google Colab Notebook

[Open Week 1 Python Basics Notebook](https://colab.research.google.com/drive/1paHhGWeF6QB75gn_4Pog3-wwSXagHaLp?usp=sharing)

**Internship:** YuvaIntern – Python Programming Winter Internship  
**Week:** 1 – Python Basics
