# 02. Shuffle the Array

**Difficulty:** Easy  
**Topic:** Array  
**Platform:** [LeetCode](https://leetcode.com/problems/shuffle-the-array/)

## Problem Statement

Given an array `nums` consisting of `2n` elements in the form `[x1, x2, ..., xn, y1, y2, ..., yn]`, return the array in the form `[x1, y1, x2, y2, ..., xn, yn]`.

## Examples

**Example 1:**
- Input: `nums = [2,5,1,3,4,7], n = 3`
- Output: `[2,3,5,4,1,7]`

**Example 2:**
- Input: `nums = [1,2,3,4,4,3,2,1], n = 4`
- Output: `[1,4,2,3,3,2,4,1]`

**Example 3:**
- Input: `nums = [1,1,2,2], n = 2`
- Output: `[1,2,1,2]`

## Solution Approach

1. Create an empty list named `ans`.
2. Run a loop from `0` to `n-1`.
3. Append `nums[i]` to the result.
4. Append `nums[i+n]` immediately after it.
5. Return the final shuffled array.

## Complexity Analysis

- **Time Complexity:** O(n) – The loop runs n times.
- **Space Complexity:** O(n) – A new result list of 2n elements is created.

## Solution

See [Solution.py](./Solution.py).