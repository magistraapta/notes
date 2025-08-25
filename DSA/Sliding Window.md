Tags: [[DSA]], [[Leetcode]]
### **What Is Sliding Window?**
Sliding Window is a technique used to reduce the complexity of problems by maintaining a range (window) and adjusting its boundaries dynamically. It’s particularly effective for problems that involve:
- Finding maximums/minimums in a subarray.
- Optimizing contiguous subarray conditions.
- Reducing redundant computations.
### **When to Use Sliding Window?**
You can apply the Sliding Window technique if these **two rules** hold:
1. **If a wider window is valid, all narrower windows within it must also be valid.**  
    Example: A substring with all unique characters implies any smaller substring within it is also valid.
2. **If a narrower window is invalid, any wider window containing it must also be invalid.**  
    Example: A subarray with a sum less than `K` cannot suddenly exceed `K` by expanding.

```bash
[1,2,3,4,5,6,7,8,9]

if the window size is 3 then the subarray will be

[1,2,3], [4,5,6], [7,8,9]

```

