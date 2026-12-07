# 01. Max Consecutive Ones

**Difficulty:** Easy  
**Topic:** Array  
**Platform:** [LeetCode](https://leetcode.com/problems/max-consecutive-ones/)

## Problem Statement

Given a binary array `nums`, return the maximum number of consecutive `1`s in the array.

## Examples

**Example 1:**
- Input: `nums = [1,1,0,1,1,1]`
- Output: `3`

**Example 2:**
- Input: `nums = [1,0,1,1,0,1]`
- Output: `2`

## Solution Approach

1. Initialize two variables: `count = 0` and `maximum = 0`.
2. Traverse the array using a loop.
3. If the current element is `1`, increment `count`.
4. Update `maximum` using `max(maximum, count)`.
5. If the current element is `0`, reset `count` to `0`.
6. Return `maximum`.

## Complexity Analysis

- **Time Complexity:** O(n) – The array is traversed once.
- **Space Complexity:** O(1) – Only two extra variables are used.

## Solution

See [solution.py](./solution.py).