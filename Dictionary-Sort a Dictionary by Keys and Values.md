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
dictionary = {
    "banana": "yellow",
    "apple": "red",
    "grape": "purple",
    "cherry": "dark red"
}

sorted_by_keys = dict(sorted(dictionary.items()))
sorted_by_values = dict(sorted(dictionary.items(), key=lambda item: item[1]))

print("Original dictionary:", dictionary)
print("Sorted by keys:", sorted_by_keys)
print("Sorted by values:", sorted_by_values)

## Sample Output
Original dictionary: {'banana': 'yellow', 'apple': 'red', 'grape': 'purple', 'cherry': 'dark red'}
Sorted by keys: {'apple': 'red', 'banana': 'yellow', 'cherry': 'dark red', 'grape': 'purple'}
Sorted by values: {'cherry': 'dark red', 'apple': 'red', 'grape': 'purple', 'banana': 'yellow'}

## Result
The program successfully displays the dictionary sorted alphabetically by keys and by values.
