# Problems of Note
* [Linked List Cycle](https://leetcode.com/problems/linked-list-cycle/)  
Classic application of the two-pointer method
* [Binary Tree Maximum Path Sum](https://leetcode.com/problems/binary-tree-maximum-path-sum/)  
Hard problem with post-order tree traversal
* [Word Ladder](https://leetcode.com/problems/word-ladder/)  
Useful to frame this problem in terms of a tree. Can readily reach for the BFS template to solve it.
* [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/)  
If you want the k largest elements, you'll have to maintain a min-heap of size k
* [Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/)  
Maintain a heap consisting of the heads of all the lists - then you can get the next smallest node in O(1)
* [Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/)  
Define DP `state[i]` = length of LSWRC ending on i
* [Longest Increasing Subsequence](https://leetcode.com/problems/longest-increasing-subsequence/)  
Again DP `state[i]` = length of LIS ending on i
* [Longest Common Subsequence](https://leetcode.com/problems/longest-common-subsequence/)  
State depends on 2 variables - position in string1 & position in string2; `state[i][j]` can be derived from `state[i-1][j-1]`, `state[i-1][j]` & `state[i][j-1]`
* [Wildcard Matching](https://leetcode.com/problems/wildcard-matching/)  
Interesting recursion problem - see also DP solution
* [Longest Repeating Character Replacement](https://leetcode.com/problems/longest-repeating-character-replacement)  
We know that the solution will lie in the range (k, s.length). We can binary search this space.

