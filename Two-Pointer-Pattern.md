We initialize two variables and iterate over an array to track positions while solving the problem efficiently.

Common Variants:
Opposite Directions: The two pointers start at opposite ends of the array and move towards each other (e.g., in a two-sum problem, or finding pairs that sum to a target).
Same Direction: Both pointers start at the same position or in some cases, one pointer is ahead of the other, and they move in the same direction (e.g., for problems like merging two sorted arrays or finding subarrays with certain conditions). 

Eg: Palindrome question: abcdcba
we will initialize 2 variables i, j at start & end respectively.
then move both variables towards each other.

Can reduce time complexity to most cases O(n).

Few Questions:
* https://leetcode.com/problems/container-with-most-water/
* https://leetcode.com/problems/3sum/description/
* https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/