# LeetCode 26: Remove Duplicates from Sorted Array

## Problem Statement
Given an integer array `nums` sorted in non-decreasing order, remove the duplicates in-place such that each unique element appears only once. The relative order of the elements should be kept the same. Then return the number of unique elements in `nums`.

Consider the number of unique elements of `nums` to be `k`, to get accepted, you need to do the following things:
1. Modify the array `nums` such that the first `k` elements of `nums` contain the unique elements in the order they were initially present in `nums`. The remaining elements of `nums` are not important.
2. Return `k`.

## User's Solution (Two Pointers)
**Complexity:** Time: $O(N)$, Space: $O(1)$
```javascript
var removeDuplicates = function(nums) {
    if (nums.length == 0) return 0 

    let writePointer = 1;

    for (let readPointer = 1; readPointer < nums.length; readPointer++) {
        if (nums[readPointer] !== nums[readPointer - 1]) {
            nums[writePointer] = nums[readPointer];
            writePointer++;
        }
    }

    return writePointer;
};
```

## Real-World Connection Notes
In-place array manipulation is critical when dealing with low-memory environments, large databases, or high-performance systems.
* **Database Ingestion / Stream Processing:** When streaming huge amounts of sorted time-series data, removing duplicate logs in-place saves valuable CPU caches and prevents memory overflow.
* **Game Development:** Reordering arrays of entities in-place to remove dead objects without allocating new memory, which avoids garbage collection pauses (framerate stutter).
