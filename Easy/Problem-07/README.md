# 07. Longest Common Prefix

**Difficulty:** Easy  
**Topic:** String, Trie  
**Platform:** [LeetCode](https://leetcode.com/problems/longest-common-prefix/)

## Problem Statement

Given an array of strings `strs`, find the longest common prefix shared by every string. If there is no common prefix, return an empty string `""`.

## Examples

**Example 1:**
- Input: `strs = ["flower", "flow", "flight"]`
- Output: `"fl"`

**Example 2:**
- Input: `strs = ["dog", "racecar", "car"]`
- Output: `""`
- Explanation: There is no common prefix among the input strings.

## Solution Approach

1. Start with the first string as the candidate `prefix`.
2. Compare the candidate with each remaining string using `startswith`.
3. While a string does not start with the candidate, remove its last character.
4. If the candidate becomes empty, return `""` because no prefix is shared by all strings.
5. After checking every string, return the remaining candidate prefix.

## Complexity Analysis

- **Time Complexity:** O(n * m^2) in the worst case, where `n` is the number of strings and `m` is the length of the first string. The candidate may be shortened repeatedly, and each `startswith` call can compare multiple characters.
- **Space Complexity:** O(m) - The candidate prefix can hold up to the length of the first string.

## Solution

See [Solution.py](./Solution.py).

