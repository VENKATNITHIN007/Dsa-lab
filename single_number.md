# Single Number (LeetCode 136)

## Problem Statement
Given a non-empty array of integers `nums`, every element appears twice except for one. Find that single one.
*Constraint:* Implement a solution with linear runtime complexity ($O(N)$) and use only constant extra space ($O(1)$).

## User's Solution (For Loop approach)
```javascript
var singleNumber = function(nums) {
    let result = 0;
    for (let i = 0; i < nums.length; i++) {
        result = result ^ nums[i];
    }
    return result;
};
```

## Optimized/Alternative Solution (Functional JavaScript approach)
```javascript
var singleNumber = function(nums) {
    return nums.reduce((result, current) => result ^ current, 0);
};
```

## How the Bitwise XOR (^) works
- **Rule 1 (Cancellation):** XORing a number with itself cancels it out to 0: $A \oplus A = 0$
- **Rule 2 (Identity):** XORing a number with 0 remains unchanged: $A \oplus 0 = A$
- Since order does not matter in XOR, when we XOR all numbers in the array, every number that appears twice cancels out to 0, leaving only the single unique number.

## Real-World Connection
Bitwise XOR is often used in hardware programming, cryptography (simple symmetric key encryption), and low-level data checksum algorithms to verify packet integrity with minimal CPU cycles and memory.
