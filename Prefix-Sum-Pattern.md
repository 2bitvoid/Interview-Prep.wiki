The prefix sum pattern is a technique that involve cumulative sums or range queries. The basic idea is to maintain a running total of sums up to a certain index in an array so that you can quickly compute the sum of any subarray.

Given an array, find sum of elements from range i to j.
for single such query we can iterate once over an array and determine the solution but if we have multiple such query then this can take upto O(m*n) time.

Solution: use prefix sum array.

A = {1, 2, 3, 4, 5, 6, 10, 15}
Prefix sum array T will be sum of element from 0 to i.
so T = {1, 3, 6, 10, 15, 21, 31, 46}

T[1] = A[0]+A[1];
T[2] = A[0]+A[1]+A[2];
T[3] = A[0]+A[1]+A[2]+A[3];

Complexity O(n);

Questions:
* https://leetcode.com/problems/range-sum-query-immutable/description/
* https://leetcode.com/problems/contiguous-array/description/
* https://leetcode.com/problems/subarray-sum-equals-k/description/