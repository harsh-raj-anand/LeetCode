# 06. Roman to Integer

**Difficulty:** Easy  
**Topic:** Hash Table, Math, String  
**Platform:** [LeetCode](https://leetcode.com/problems/roman-to-integer/)

## Problem Statement

Given a Roman numeral `s`, convert it to an integer. Roman numerals use seven symbols: `I` = 1, `V` = 5, `X` = 10, `L` = 50, `C` = 100, `D` = 500, and `M` = 1000.

Symbols are generally written from largest to smallest and added together. When a smaller symbol appears before a larger one, its value is subtracted instead. This applies to `IV` (4), `IX` (9), `XL` (40), `XC` (90), `CD` (400), and `CM` (900).

The input is guaranteed to be a valid Roman numeral in the range `[1, 3999]`.

## Examples

**Example 1:**
- Input: `s = "III"`
- Output: `3`
- Explanation: `III = 1 + 1 + 1 = 3`.

**Example 2:**
- Input: `s = "LVIII"`
- Output: `58`
- Explanation: `L + V + III = 50 + 5 + 3 = 58`.

**Example 3:**
- Input: `s = "MCMXCIV"`
- Output: `1994`
- Explanation: `M + CM + XC + IV = 1000 + 900 + 90 + 4 = 1994`.

## Solution Approach

1. Create a mapping from each Roman symbol to its integer value.
2. Initialize `result = 0` and scan the string from left to right.
3. For each symbol, compare its value with the next symbol's value (if there is a next symbol).
4. If the current value is smaller than the next value, subtract it from `result`. This handles the subtractive pairs such as `IV` and `CM`.
5. Otherwise, add the current value to `result`.
6. Return `result` after processing all symbols.

## Complexity Analysis

- **Time Complexity:** O(n) – Each symbol is processed once.
- **Space Complexity:** O(1) – The symbol-to-value mapping has a fixed size of seven entries.

## Solution

See [Solution.py](./Solution.py).
