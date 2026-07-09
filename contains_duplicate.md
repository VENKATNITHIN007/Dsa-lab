# Contains Duplicate (LeetCode 217)

## Problem Statement
Given an integer array `nums`, return `true` if any value appears at least twice in the array, and return `false` if every element is distinct.

- **Link:** [LeetCode 217](https://leetcode.com/problems/contains-duplicate/)

---

## User's Code
```javascript
var containsDuplicate = function(nums) {
    const arr = new Set()
    for(let i=0; i<nums.length; i++){
        if(arr.has(nums[i])){
            return true
        }
        arr.add(nums[i])
    }
    return false 
};
```
*Time Complexity:* $O(N)$ because we traverse the array at most once.
*Space Complexity:* $O(N)$ because, in the worst case (no duplicates), we store all $N$ elements in the Set.

---

## Optimized Code (Alternative One-Liner)
A popular JavaScript one-liner for this problem uses the property of `Set` size vs. array length:

```javascript
var containsDuplicate = function(nums) {
    return new Set(nums).size !== nums.length;
};
```

### Trade-offs:
1. **Early Return (User's Loop Approach):**
   - **Pros:** Can return `true` immediately as soon as a duplicate is found (e.g., if a duplicate is at index 1 of a million-element array, it stops after 2 operations).
   - **Cons:** More lines of code.
2. **One-Liner Set Conversion:**
   - **Pros:** Extremely readable, concise, and clean.
   - **Cons:** Always processes the *entire* array to construct the Set, which consumes $O(N)$ space and time even if a duplicate is at the very beginning of the array.

---

## Real-World Connection
In real-world application development, we use this exact pattern of **Hash Set lookup** to handle uniqueness:
1. **Form Validation / Signup Deduplication:** Checking if a list of emails or usernames has duplicates in a bulk invite tool before inserting them into a database.
2. **API Request Deduplication:** In high-concurrency systems, using a cache/Set of active transaction IDs or request IDs to prevent double-submitting a payment or form (idempotency checks).
