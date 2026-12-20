# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm
1. Open the file `story.txt` in **read mode**.
2. Initialize a counter `count` to zero.
3. Iterate through each line of the file:
   - Check if the first character of the line is **not** `'T'`.
   - If the line does not start with `'T'`, increment the `count` by 1.
4. After processing all lines, print the `count` value, which represents the number of lines that do not start with `'T'`.

## 🧾 Program
```python
class Calculation1:
    def Summation(self, a, b):
        return a + b


class Calculation2:
    def Subtraction(self, a, b):
        return a - b


class Derived(Calculation1, Calculation2):
    def Division(self, a, b):
        return a / b


x = float(input("Enter the first number: "))
y = float(input("Enter the second number: "))

calc = Derived()
print("Summation:", calc.Summation(x, y))
print("Subtraction:", calc.Subtraction(x, y))
print("Division:", calc.Division(x, y))
```

## Output Example

```text
Enter the first number: 20
Enter the second number: 5
Summation: 25.0
Subtraction: 15.0
Division: 4.0
```

## Result

The Python program demonstrating multiple inheritance with `Calculation1`, `Calculation2`, and `Derived` was executed and verified successfully.
