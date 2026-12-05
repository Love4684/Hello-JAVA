# Majority Element-I — HashMap and Boyer-Moore Voting

- **Striver's 180:** Arrays → Linear Scan → Question 1
- **TakeUForward:** [Majority Element-I](https://takeuforward.org/practice/dsa/majority-element-i?category=linear-scan&source=strivers-180-master-dsa-patterns)
- **LeetCode:** [169. Majority Element](https://leetcode.com/problems/majority-element/)
- **Difficulty:** Easy
- **Status:** First-pass solution documented

## 1. Problem statement

Given an integer array `nums` of size `n`, return the element that appears **more than n / 2 times**.

The problem guarantees that a majority element exists.

### Examples

| Input | Output | Explanation |
|---|---:|---|
| `[7, 0, 0, 1, 7, 7, 2, 7, 7]` | `7` | 7 appears 5 times out of 9 |
| `[1, 1, 1, 2, 1, 2]` | `1` | 1 appears 4 times out of 6 |
| `[2, 2, 1, 1, 1, 2, 2]` | `2` | 2 appears 4 times out of 7 |

**Constraints:** `1 <= n <= 10^5`; `-10^4 <= nums[i] <= 10^4`; one value appears more than `n / 2` times.

## 2. Approach 1 — HashMap (frequency counting)

This is the natural approach when we think: “I need to know how often each number occurs.”

### Idea

1. Create a HashMap where the key is the array value and the value is its frequency.
2. Traverse the array once.
3. For each number, increase its frequency.
4. As soon as a frequency becomes greater than `n / 2`, return that number.

Because the question guarantees a majority element, the loop will find one.

### Java solution

```java
import java.util.HashMap;
import java.util.Map;

class Solution {
    public int majorityElement(int[] nums) {
        int threshold = nums.length / 2;
        Map<Integer, Integer> frequency = new HashMap<>();

        for (int num : nums) {
            int count = frequency.getOrDefault(num, 0) + 1;
            frequency.put(num, count);

            if (count > threshold) {
                return num;
            }
        }

        // The problem guarantees that a majority element exists.
        return -1;
    }
}
```

### Understand the important HashMap line

```java
int count = frequency.getOrDefault(num, 0) + 1;
frequency.put(num, count);
```

- `getOrDefault(num, 0)`: if the key exists, get its current frequency; otherwise use 0.
- `+ 1`: include the current occurrence.
- `put(num, count)`: save the updated frequency.

We check `count > nums.length / 2`, not `>=`, because majority means **strictly more than half**.

### Dry run

Input: `[2, 2, 1, 1, 1, 2, 2]`

Here `n = 7`; threshold is `7 / 2 = 3`.

| Step | Current number | HashMap after update | Check |
|---:|---:|---|---|
| 1 | 2 | `{2=1}` | 1 > 3? No |
| 2 | 2 | `{2=2}` | 2 > 3? No |
| 3 | 1 | `{2=2, 1=1}` | 1 > 3? No |
| 4 | 1 | `{2=2, 1=2}` | 2 > 3? No |
| 5 | 1 | `{2=2, 1=3}` | 3 > 3? No |
| 6 | 2 | `{2=3, 1=3}` | 3 > 3? No |
| 7 | 2 | `{2=4, 1=3}` | 4 > 3? Yes — return 2 |

**Answer: `2`.**

### Complexity

- **Time:** `O(n)` average — each HashMap get/put is O(1) average, and we visit at most n elements.
- **Space:** `O(n)` — in the worst case, the map stores frequencies for many distinct values.

> Note: Since the value range is limited in this particular problem, an integer frequency array could also be used. HashMap is the general frequency-counting technique and matches the approach we are learning here.

## 3. Approach 2 — Boyer-Moore Voting (optimal)

HashMap works, but it stores frequencies for multiple values. We can do better: **O(1) extra space**.

### Core intuition: cancel different votes

Imagine every occurrence of the majority value gets one vote. Whenever we see a different value, one vote for the current candidate is cancelled.

Since the majority element appears more than all other elements combined, it cannot be completely cancelled.

Maintain two variables:

- `candidate`: current possible majority.
- `count`: candidate's remaining vote balance (not its actual frequency).

### Java solution

```java
class Solution {
    public int majorityElement(int[] nums) {
        int candidate = 0;
        int count = 0;

        for (int num : nums) {
            if (count == 0) {
                candidate = num;
            }

            if (num == candidate) {
                count++;
            } else {
                count--;
            }
        }

        // Majority element is guaranteed by the problem.
        return candidate;
    }
}
```

### Dry run

Input: `[7, 0, 0, 1, 7, 7, 2, 7, 7]`

| Step | num | candidate | count | Reason |
|---:|---:|---:|---:|---|
| 1 | 7 | 7 | 1 | count was 0; choose 7 and add vote |
| 2 | 0 | 7 | 0 | different value cancels one vote |
| 3 | 0 | 0 | 1 | count was 0; choose 0 |
| 4 | 1 | 0 | 0 | different value cancels one vote |
| 5 | 7 | 7 | 1 | count was 0; choose 7 |
| 6 | 7 | 7 | 2 | same candidate; add vote |
| 7 | 2 | 7 | 1 | different value; cancel one vote |
| 8 | 7 | 7 | 2 | same candidate; add vote |
| 9 | 7 | 7 | 3 | same candidate; add vote |

**Answer: `7`.**

Remember: the final `count` is not the actual number of occurrences. It is only the remaining balance after cancellations.

### Complexity

- **Time:** `O(n)` — one traversal.
- **Space:** `O(1)` — only a candidate and a counter.

## 4. Comparison

| Approach | Time | Extra space | When to use |
|---|---:|---:|---|
| HashMap | O(n) average | O(n) | Easy to derive; general frequency counting |
| Boyer-Moore | O(n) | O(1) | Optimal when finding an element appearing more than half |

**For this question:** Understand both. HashMap is the straightforward solution; Boyer-Moore is the optimal interview solution.

## 5. Important edge cases

| Input | Output | Why |
|---|---:|---|
| `[5]` | `5` | Single element is more than half |
| `[-1, -1, 2]` | `-1` | Negative values are valid |
| `[1, 1, 2, 2, 2]` | `2` | Frequency 3 > 5/2 |
| `[1, 1, 2, 2]` | Not a valid input for this problem | No value appears more than n/2; problem guarantees a majority |

If the majority is **not guaranteed**, Boyer-Moore only gives a candidate. Count that candidate in a second pass and verify `frequency > nums.length / 2` before returning it.

## 6. Interview explanation

“I can first solve this with a HashMap by counting every value and returning as soon as a frequency exceeds n/2. This takes O(n) average time and O(n) space. To optimize space, I use Boyer-Moore Voting: maintain a candidate and a balance; equal values increase the balance, different values cancel it. Because a majority occurs more than all other values combined, it survives cancellation. This gives O(n) time and O(1) extra space.”

## 7. Learning takeaway

- **HashMap pattern:** value → frequency.
- **Boyer-Moore pattern:** candidate + cancellation.
- **Strict condition:** majority means `frequency > n / 2`, never `>=`.
- **Problem guarantee matters:** without it, verify the final candidate.

---

**Striver's 180 — Question 1: Majority Element-I**
