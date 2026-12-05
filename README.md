# SegmentTree
# Segment Tree – Java

## Overview

A Segment Tree is an advanced tree-based data structure used to perform efficient range queries and updates on an array. It divides an array into smaller segments and stores information about each segment, making query operations faster than checking every element individually.

## Features

- **Build Segment Tree:** Constructs the tree from the given array.
- **Range Sum Query:** Calculates the sum of elements within a specified range.
- **Point Update:** Updates an element at a particular index.
- **Efficient Queries:** Supports fast range sum calculations.
- **Recursive Implementation:** Uses recursion to build, query, and update the tree.

## Technologies Used

- Java
- Object-Oriented Programming
- Recursion
- Arrays
- Tree Data Structure

## Operations and Time Complexity

| Operation | Time Complexity |
|---|---|
| Build Segment Tree | O(n) |
| Range Sum Query | O(log n) |
| Point Update | O(log n) |
| Space Complexity | O(n) |

## Example

**Input Array:**
```java
int[] arr = {1, 3, 5, 7, 9, 11};
```

**Operations:**
- Find the sum from index 1 to 3.
- Update the element at index 2 to 10.
- Calculate the range sum again.

**Output:**
```text
Range Sum: 15
After Update: 20
```

## Applications

- Range sum queries
- Competitive programming
- Dynamic array queries
- Range minimum and maximum queries
- Efficient data processing

## Learning Outcomes

Through this implementation, I learned how to construct a Segment Tree, perform range sum queries, update individual elements, and optimize array operations using a tree-based data structure.

## Author

**Shaik Shane Rabbani**

Java | Data Structures and Algorithms
