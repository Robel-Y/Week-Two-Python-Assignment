# Python List Operations

This project demonstrates basic list operations in Python, including adding, inserting, removing, extending, sorting, and finding the index of an element within a list.

## Task Description

The task involves performing the following list operations on an initially empty list `my_list`:

1. **Append Elements**: Add the elements `10`, `20`, `30`, and `40` to `my_list`.
2. **Insert Element**: Insert the value `15` at the second position (index 1) of the list.
3. **Extend List**: Add another list `[50, 60, 70]` to `my_list`.
4. **Remove Last Element**: Remove the last element of the list.
5. **Sort List**: Sort the list in ascending order.
6. **Find Index**: Find and print the index of the value `30` in `my_list`.

## Code Implementation

### Python Code:

```python
# Initialize an empty list
my_list = []

# Append elements to my_list
my_list.append(10)
my_list.append(20)
my_list.append(30)
my_list.append(40)

# Insert the value 15 at the second position (index 1)
my_list.insert(1, 15)

# Extend my_list with another list: [50, 60, 70]
my_list.extend([50, 60, 70])

# Remove the last element from my_list
del my_list[-1]

# Sort my_list in ascending order
my_list.sort()

# Find and print the index of the value 30
index_of_30 = my_list.index(30)
print("Index of 30:", index_of_30)

# Print the final sorted list
print("Final sorted list:", my_list)
