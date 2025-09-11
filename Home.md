Welcome to the InterviewPrep wiki!

### General patterns for competitive programming
1. [Prefix Sum](https://github.com/magnifer/Programming/wiki/Prefix-Sum-Pattern)
2. [Two Pointer](https://github.com/magnifer/Programming/wiki/Two-Pointer-Pattern)
3. Quick Select
4. Backtracking
5. Binary Search
6. Sliding Window
7. Monotonic Stacks
8. Matrix Traversal
9. Top 'K' elements
10. Fast & Slow Pointer
11. Dynamic Programming
12. Overlapping Intervals
13. Depth-First-Search (DFS)
14. Breadth-First-Search (BFS) 
15. Linked List In-Place traversal
***

## How to Identify the pattern & problems:
### 1. Check the Constraints
- **1<n<20:** Go for exponential approach. Why? total no of solution will be very less.
  - Backtracking
  - Brute force
  - Recursion
- **1<n<10^5:** At least linear time
  - Two Pointers
  - Greedy
  - Heap
  - DP
- **1<n<10^8:** O(logn) or O(1) solution
  - Binary Search
  - Math

### 2. Analyze the Input format
- Input is Tree, Binary Tree or Binary Search Tree
  - Indicates Tree Traversal means DFS or BFS
    - Traverse every node recursively: DFS
    - Traverse level by level : BFS
    - If question specifies preorder, postorder, InOrder: DFS
- Input is Graph
  - DFS, BFS or union find
- Input is Sorted Array
  - Two Pointer
  - Binary Search
  - Greedy

### 3. Analyze the Output format 
- Output is List of Lists
  - Backtracking
- Output is Single Number
  - DP or Greedy
- Output is Modified Array/String
  - Two Pointers
- Output is Ordered List
  - Sorting, Topological

### 4. Analyze the keywords
- DP: "No of ways", "Can you reach", "Subsequences"
- Heap: "K largest", "K smallest"
- Trie: "Word Search", "Word Prefix"
- Stack: "Parentheses"
- Hash map: "Frequency", "Duplicates"
- Two Pointers: "Palindromes", "Sorted Arrays"
- Monotonic Stack: "next greater", "next smallest"
- Binary Search: "Kth element", "Search in Sorted", "Minimize", "Maximize"
