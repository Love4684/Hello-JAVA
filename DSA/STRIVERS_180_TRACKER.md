# Striver's 180 — Master DSA Patterns Tracker

**Source:** [TakeUForward — Striver's 180](https://takeuforward.org/prep-hub/strivers-180-master-dsa-patterns)  
**Repository:** [Hello-JAVA / DSA](https://github.com/Love4684/Hello-JAVA/tree/main/DSA)

> Goal: Complete all 179 problems in Java, understand the underlying patterns, and maintain verified progress here. The tracker is a repository-side checklist; it does not sync automatically with TakeUForward.

## Sheet overview

The current public sheet shows **179 problems across 17 modules**. Topic counts below are copied from the public sheet and should be refreshed if TakeUForward changes them.

| # | Topic | Problems | Completed | Progress |
|---:|---|---:|---:|---:|
| 1 | Arrays | 12 | 1 | 8.3% |
| 2 | Hashing | 5 | 0 | 0% |
| 3 | Binary Search | 13 | 0 | 0% |
| 4 | Sliding Window and Two Pointers | 9 | 0 | 0% |
| 5 | Recursion and Backtracking | 10 | 0 | 0% |
| 6 | Linked List | 16 | 0 | 0% |
| 7 | Stack and Queues | 14 | 0 | 0% |
| 8 | Greedy Algorithms | 8 | 0 | 0% |
| 9 | Heaps | 5 | 0 | 0% |
| 10 | Binary Trees | 15 | 0 | 0% |
| 11 | Binary Search Trees | 10 | 0 | 0% |
| 12 | Graphs | 29 | 0 | 0% |
| 13 | Dynamic Programming | 19 | 0 | 0% |
| 14 | Tries | 5 | 0 | 0% |
| 15 | Strings | 4 | 0 | 0% |
| 16 | Bit Manipulation | 4 | 0 | 0% |
| 17 | Mathematics | 1 | 0 | 0% |
| | **Total** | **179** | **1** | **0.6%** |

**Why does the tracker start at 0?** A file existing in this repository is not proof that the corresponding TakeUForward problem has been solved and verified. We'll mark completion only after matching the exact sheet problem and reviewing its Java solution.

## Completion rules

A problem is complete only when all of the following are true:

- [ ] Exact problem matched to the TakeUForward sheet.
- [ ] Java solution added or existing solution reviewed.
- [ ] Approach and pattern understood.
- [ ] Dry run and complexity documented.
- [ ] Code tested against representative and edge cases.
- [ ] Problem marked complete in this tracker.

## Existing DSA material — audit candidates

These files already exist in the repository. They are candidates for matching against the 179 sheet questions; they are **not automatically counted as completed**.

| Existing file | Repository path | Audit status |
|---|---|---|
| Two Sum | `Array/Two_Sum.md` | Match sheet entry |
| Kadane's Algorithm | `Array/KadanesAlgorithm_MaximumSubarraySum.md` | Likely sheet match; verify |
| Majority Element-I | `Array/MajorityElement_BoyerMoore.md` | [x] First-pass note + Java approaches; [LeetCode 169](https://leetcode.com/problems/majority-element/) |
| Sort Colors | `Array/Sort_Colors.md` | Match sheet entry |
| Find Missing and Repeated Values | `Array/Find_Missing_and_Repeated_Values.md` | Match sheet entry |
| Koko Eating Bananas | `Binary_Search/Koko_Eating_Bananas.md` | Match sheet entry |
| Unique Paths II | `DP/Unique_Paths_II.md` | Match sheet entry |
| Coin Change | `DP/Coin_Change.md` | Match sheet entry |
| Course Schedule | `Graph/Course_Schedule.md` | Match sheet entry |
| Course Schedule II | `Graph/Course_Schedule_II.md` | Match sheet entry |
| Number of Islands | `Graph/Number_of_Islands.md` | Match sheet entry |
| Rotting Oranges | `Graph/Rotting_Oranges.md` | Match sheet entry |
| Topological Sort | `Graph/Topological_Sort.md` | Pattern/reference; avoid double counting |
| BFS Traversal | `Graph/BFS_Traversal.md` | Pattern/reference; avoid double counting |
| DFS Traversal | `Graph/DFS_Traversal.md` | Pattern/reference; avoid double counting |
| Jump Game II | `Greedy/Jump_Game_II.md` | Match sheet entry |
| Reverse Linked List | `Linked_List/Reverse_Linked_List.md` | Match sheet entry |
| Linked List Cycle Detection | `Linked_List/Linked_List_Cycle_Detection.md` | Match sheet entry |
| Find All Anagrams in a String | `Sliding_Window/Find_All_Anagrams_in_a_String.md` | Match sheet entry |
| Min Stack | `Stack/Min_Stack.md` | Match sheet entry |

## Problem status template

For each topic, maintain a problem checklist with these states:

- [ ] **Not started**
- [~] **Attempted / learning**
- [x] **Completed and verified**
- [!] **Needs revision**

Do not mark a problem completed merely because a note or code file exists.

## Study workflow

1. Read the problem on TakeUForward.
2. Spend up to 20 minutes attempting it independently before looking at hints.
3. Explain the brute-force idea first, then derive the optimal pattern.
4. Implement in Java and test edge cases.
5. Add/update the repository note.
6. Update this tracker only after verification.
7. Revisit difficult problems after 1 day, 3 days, and 7 days.

## Problem-note naming convention

Use descriptive names with underscores, for example:

- `Maximum_Product_Subarray.md`
- `Subarray_Sum_Equals_K.md`
- `Search_in_Rotated_Sorted_Array.md`

Keep one canonical note per problem. Put multiple approaches for the same problem in that note instead of creating duplicate files.

## Source and scope

- The TakeUForward page is the authority for the exact problem list and grouping.
- This repository is the authority for our Java notes, explanations, tests, and progress evidence.
- The public sheet currently reports 179 problems; topic membership and counts may change over time.
- Old interview-preparation notes outside the 179-question sheet remain useful, but do not count toward this sheet unless the exact problem is present.

---

**Current first-pass documented: 1 / 179.**  
**Next action:** Continue with Arrays → Linear Scan → Question 2: Kadane's Algorithm. First-pass documentation is tracked separately from independent second-round mastery.
