# 04. Two Sum

**Difficulty:** Easy  
**Topic:** Array  
**Platform:** [LeetCode](https://leetcode.com/problems/two-sum/)

## Problem Statement

Given an array of integers `nums` and an integer `target`, return the indices of the two numbers such that they add up to the target.

You may assume that each input has exactly one solution, and you cannot use the same element twice.

You can return the answer in any order.

## Examples

**Example 1:**
- Input: `nums = [2,7,11,15], target = 9`
- Output: `[0,1]`
- Explanation: `nums[0] + nums[1] = 2 + 7 = 9`

**Example 2:**
- Input: `nums = [3,2,4], target = 6`
- Output: `[1,2]`
- Explanation: `nums[1] + nums[2] = 2 + 4 = 6`

**Example 3:**
- Input: `nums = [3,3], target = 6`
- Output: `[0,1]`
- Explanation: `nums[0] + nums[1] = 3 + 3 = 6`

## Solution Approach

1. Create an empty dictionary named `seen`.
2. Iterate through the array using `enumerate()` to get both index and value.
3. Calculate the complement using `target - num`.
4. Check whether the complement already exists in the dictionary.
5. If found, return the stored index and current index.
6. Otherwise, store the current number and its index in the dictionary.
7. Return the indices when the required pair is found.

## Complexity Analysis

- **Time Complexity:** O(n) – The array is traversed only once, with average O(1) dictionary lookups.
- **Space Complexity:** O(n) – A dictionary is used to store elements and their indices.

## Solution

See [Solution.py](./Solution.py).