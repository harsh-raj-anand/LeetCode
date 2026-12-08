# 05. Palindrome Number

**Difficulty:** Easy  
**Topic:** Math  
**Platform:** [LeetCode](https://leetcode.com/problems/palindrome-number/)

## Problem Statement

Given an integer `x`, return `true` if `x` is a palindrome, and `false` otherwise.

A palindrome number is a number that reads the same from left to right and right to left.

## Examples

**Example 1:**
- Input: `x = 121`
- Output: `true`
- Explanation: 121 reads the same from left to right and right to left.

**Example 2:**
- Input: `x = -121`
- Output: `false`
- Explanation: From left to right, it reads -121. From right to left, it becomes 121-. Therefore, it is not a palindrome.

**Example 3:**
- Input: `x = 10`
- Output: `false`
- Explanation: Reads 01 from right to left. Therefore, it is not a palindrome.

## Solution Approach

1. Check whether the number is negative or ends with zero (except zero itself). If so, return `false`.
2. Initialize a variable `reverse = 0` to store the reversed half of the number.
3. Use a `while` loop that runs while `x > reverse`.
4. Extract the last digit using `x % 10`.
5. Build the reversed number using `reverse = reverse * 10 + digit`.
6. Remove the last digit from `x` using `x //= 10`.
7. Continue until half of the digits have been reversed.
8. Compare both halves:
   - If `x == reverse`, the number is a palindrome with an even number of digits.
   - If `x == reverse // 10`, the number is a palindrome with an odd number of digits.
9. Return `true` if either condition is satisfied; otherwise, return `false`.

## Complexity Analysis

- **Time Complexity:** O(log n) – Only half of the digits are processed.
- **Space Complexity:** O(1) – Uses constant extra space without converting the integer into a string.

## Solution

See [Solution.py](./Solution.py).