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
```
d = {'banana': 3, 'apple': 1, 'cherry': 2}

# Sort dictionary by keys
sort_keys = dict(sorted(d.items()))

# Sort dictionary by values
sort_values = dict(sorted(d.items(), key=lambda item: item[1]))

print("Original dictionary:", d)
print("Dictionary sorted by keys:", sort_keys)
print("Dictionary sorted by values:", sort_values)
```
## Sample Output
<img width="570" height="90" alt="image" src="https://github.com/user-attachments/assets/6b418855-b303-4d53-a7b3-5e7311cbb93d" />

## Result
Thus, the Python program to sort a dictionary alphabetically by keys and in ascending order by values was successfully executed.
