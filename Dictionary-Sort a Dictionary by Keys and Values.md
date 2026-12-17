# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
dictionary = {'banana': 'yellow', 'apple': 'red', 'grapes': 'green', 'orange': 'orange'}

print("Original Dictionary:", dictionary)

sort_keys = dict(sorted(dictionary.items()))
print("Sorted by Keys:", sort_keys)

sort_values = dict(sorted(dictionary.items(), key=lambda item: item[1]))
print("Sorted by Values:", sort_values)

## Sample Output
Original Dictionary: {'banana': 'yellow', 'apple': 'red', 'grapes': 'green', 'orange': 'orange'}

Sorted by Keys: {'apple': 'red', 'banana': 'yellow', 'grapes': 'green', 'orange': 'orange'}

Sorted by Values: {'grapes': 'green', 'orange': 'orange', 'apple': 'red', 'banana': 'yellow'}
## Result
Thus, the Python program to sort a dictionary alphabetically by its keys and values using the sorted() function was successfully executed.
