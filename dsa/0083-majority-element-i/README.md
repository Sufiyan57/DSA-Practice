# Majority Element-I

[Open on takeUforward](https://takeuforward.org/practice/dsa/majority-element-i)

| | |
|---|---|
| Number | #83 |
| Difficulty | Core |
| Topics | Arrays, Hashing |
| Language | Java |
| Runtime | 1.182 · 208.32 KiB |
| Accepted | 2027-01-01 |
| Attempts | 1 (1 accepted) |

## Problem

Given an integer array **nums** of size **n**, return the majority element of the array.

The majority element of an array is an element that appears more than n/2 times in the array. The array is guaranteed to have a majority element.

### Example 1

**Input**: nums = [7, 0, 0, 1, 7, 7, 2, 7, 7]

**Output**: 7

**Explanation**:

The number 7 appears 5 times in the 9 sized array

### Example 2

**Input**: nums = [1, 1, 1, 2, 1, 2]

**Output**: 1

**Explanation**:

The number 1 appears 4 times in the 6 sized array

### Example 3

**Input**: nums = [-1, -1, -1, -1]

### Constraints

- n == nums.length.
- 1 <= n <= 10<sup>5</sup>
- -10<sup>4</sup> <= nums[i] <= 10<sup>4</sup>
- One value appears more than n/2 times.
