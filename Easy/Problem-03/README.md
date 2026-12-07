# 03. Concatenation of Array

**Difficulty:** Easy  
**Topic:** Array  
**Platform:** [LeetCode](https://leetcode.com/problems/concatenation-of-array/)

## Problem Statement

Given an integer array `nums` of length `n`, create an array `ans` of length `2n` where `ans[i] == nums[i]` and `ans[i+n] == nums[i]`.

Return the concatenation of two copies of `nums`.

## Examples

**Example 1:**
- Input: `nums = [1,2,1]`
- Output: `[1,2,1,1,2,1]`

**Example 2:**
- Input: `nums = [1,3,2,1]`
- Output: `[1,3,2,1,1,3,2,1]`

## Solution Approaches

### Solution-01: Using Array Concatenation (+)

- Concatenate `nums` with itself using the `+` operator.
- Store the result in a new list.

**Time Complexity:** O(n)  
**Space Complexity:** O(n)

[View Solution-01.py](./Solution-01.py)

### Solution-02: Using List Repetition (*)

- Use the `*` operator to repeat the list twice.
- Store the resulting list.

**Time Complexity:** O(n)  
**Space Complexity:** O(n)

[View Solution-02.py](./Solution-02.py)

### Solution-03: Using Loop and Append

- Create an empty list.
- Traverse the original array.
- Append each element twice.
- Return the resulting list.

**Time Complexity:** O(n)  
**Space Complexity:** O(n)

[View Solution-03.py](./Solution-03.py)

## Complexity Comparison

| Approach | Time | Space |
|:---|:---:|:---:|
| Concatenation (+) | O(n) | O(n) |
| Repetition (*) | O(n) | O(n) |
| Loop + Append | O(n) | O(n) |

**Note:** All three approaches have linear time complexity and create a new array.