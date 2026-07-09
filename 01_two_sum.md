
# LeetCode 1: Two Sum

## Problem Statement
Given an array of integers `nums` and an integer `target`, return indices of the two numbers such that they add up to `target`.
You may assume that each input would have exactly one solution, and you may not use the same element twice. You can return the answer in any order.

## User's Brute-Force Solution (Nested Loops)
**Complexity:** Time: $O(N^2)$, Space: $O(1)$
```javascript
var twoSum = function(nums, target) {
    for (let i = 0; i < nums.length; i++) {
        const compliment = target - nums[i];
        
        for (let k = 0; k < nums.length; k++) {
            if (nums[k] === compliment && i !== k) {
                return [i, k];
            }
        }
    }
};
```

## Optimized Solution (One-Pass Hash Map)
**Complexity:** Time: $O(N)$, Space: $O(N)$
```javascript
var twoSum = function(nums, target) {
    const seen = new Map();
    
    for (let i = 0; i < nums.length; i++) {
        const currentNum = nums[i];
        const compliment = target - currentNum;

        if (seen.has(compliment)) {
            return [seen.get(compliment), i];
        }

        seen.set(currentNum, i);
    }
};
```

## Real-World Connection Notes
In web development, we use Hash Maps (like JavaScript `Map` or plain objects) to perform instant lookup operations without scanning database rows or arrays.
* **API Caching:** Storing user session details in memory where the Session Token is the Key and User Details are the Value. This allows checking if a user is authenticated in $O(1)$ time on every request instead of making a slow $O(N)$ database scan.
* **Data Deduplication:** Finding duplicate records in an uploaded spreadsheet by writing seen entries to a hash map.
