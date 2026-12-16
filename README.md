# Longest-Valid-Parentheses
Java solution for the Longest Valid Parentheses problem using Stack.   Copy description

## Problem Statement
Given a string containing only '(' and ')', find the length of the longest valid (well-formed) parentheses substring.

## Approach: Stack

This solution uses a Stack Data Structure to store the indices of parentheses.

- Push the index of every opening parenthesis.
- For a closing parenthesis, pop the stack.
- If the stack becomes empty, push the current index as a new boundary.
- Otherwise, calculate the valid substring length using the current index and the top index of the stack.

## Programming Language
Java

## Complexity Analysis
- Time Complexity: O(n)
- Space Complexity: O(n)

## Sample Test Cases

| Input | Output |
|---|---|
| "(()" | 2 |
| ")()())" | 4 |
| "" | 0 |

## How to Run

```bash
javac LongestValidParentheses.java
java LongestValidParentheses
```

## Author
Kashish Bhatia
