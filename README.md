# Module1 — Python Lab Record Programs

Complete Python programs, verified outputs, and results for **Module1**.

## Exercises

1. [Conditional Statements in Python: Even or Odd Checker](./Conditional%20Statements%20in%20Python%3A%20Even%20or%20Odd%20Checker.md)
2. [Datatypes-Boolean Expression Evaluation](./Datatypes-Boolean%20Expression%20Evaluation.md)
3. [Datatypes-Character Literals](./Datatypes-Character%20Literals.md)
4. [Datatypes-Complex Number](./Datatypes-Complex%20Number.md)
5. [Datatypes-String Literals](./Datatypes-String%20Literals.md)

---

## 1. Conditional Statements in Python: Even or Odd Checker

### Aim

To write a Python program to check whether the given number is **even** or **odd** using `if...else` statements.

### Program

```python
a = int(input("Enter a number: "))
if a % 2 == 0:
    print("EVEN")
else:
    print("ODD")
```

### Output

```text
Enter a number: 14
EVEN
```

### Result

Thus, the Python program to check whether a given number is even or odd using conditional statements was written, executed, and verified successfully.

---

## 2. Datatypes-Boolean Expression Evaluation

### Aim

To write a Python program that evaluates and prints the results of boolean and arithmetic expressions involving `True` and `False`.

### Program

```python
a = (0 == True)
b = (False == False)
c = True + True
d = False + 9
print("a is", a)
print("b is", b)
print("c:", c)
print("d:", d)
```

### Output

```text
a is False
b is True
c: 2
d: 9
```

### Result

Thus, the Python program to evaluate and print boolean and arithmetic expressions involving True and False was written, executed, and verified successfully.

---

## 3. Datatypes-Character Literals

### Aim

To write a Python program that prints the characters `'T'` and `'a'` using character literals.

### Program

```python
ch1 = 'T'
ch2 = 'a'
print(ch1)
print(ch2)
```

### Output

```text
T
a
```

### Result

Thus, the Python program to print the character literals 'T' and 'a' was written, executed, and verified successfully.

---

## 4. Datatypes-Complex Number

### Aim

To write a Python program that reads two integers, creates a complex number using them, and then prints the complex number along with its real and imaginary parts.

### Program

```python
a = int(input("Enter the real part: "))
b = int(input("Enter the imaginary part: "))
x = complex(a, b)
print("Complex number:", x)
print("Real part:", x.real)
print("Imaginary part:", x.imag)
```

### Output

```text
Enter the real part: 3
Enter the imaginary part: 4
Complex number: (3+4j)
Real part: 3.0
Imaginary part: 4.0
```

### Result

Thus, the Python program to create a complex number from two integers and display its real and imaginary parts was written, executed, and verified successfully.

---

## 5. Datatypes-String Literals

### Aim

To write a Python program to read a string from the user and then print it.

### Program

```python
men_stepped_on_the_moon = input("Enter a string: ")
print(men_stepped_on_the_moon)
```

### Output

```text
Enter a string: Hello Python!
Hello Python!
```

### Result

Thus, the Python program to read and print a string literal from the user was written, executed, and verified successfully.
