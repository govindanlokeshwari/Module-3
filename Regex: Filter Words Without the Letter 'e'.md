# Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim
To write a Python program that filters out and returns all elements from a list **that do not contain the letter `'e'`**, using **regular expressions (regex)**.

## 🧠 Algorithm
1. Import the `re` module.
2. Initialize an empty list `l1` to store results.
3. Define a list of words:  
   `items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']`
4. Iterate through each word in the list:
   - Use `re.search(r"e", i)` to check if the word contains `'e'`.
   - If **not**, append the word to `l1`.
5. Print the final filtered list.

## 🧾 Program

<img width="468" height="217" alt="Screenshot 2026-12-20 134340" src="https://github.com/user-attachments/assets/fbff81a0-3a12-4dbc-a120-72c7e6ed927c" />

## Output

<img width="472" height="227" alt="Screenshot 2026-12-20 134348" src="https://github.com/user-attachments/assets/a7d5a16e-9c52-4887-bfae-11a1f573ee2f" />

## Result
Thus the python program is successfully executed
