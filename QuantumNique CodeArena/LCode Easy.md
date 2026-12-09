# LCode — Easy Problems

[Home](../README.md) · **Easy** · [Medium](./MEDIUM.md) · [Hard](./HARD.md)

**Documented problems:** 1  
**Verified solved:** Not available

## Problem index

| No. | Problem | Topics | Status |
| ---: | :--- | :--- | :--- |
| 001 | [Longest Harmonious Subsequence](#001---longest-harmonious-subsequence) | Arrays, hashing | Sample-tested |

---

## 001 - Longest Harmonious Subsequence

**Status:** Sample-tested locally; portal acceptance not verified.  
**Source:** [CodeArena problem](https://learn.quantumnique.tech/user/codearena/longest-harmonious-subsequence)  
**Topics:** Arrays, hash maps, frequency counting

### Problem description

Find the maximum number of elements you can select from an integer array, without changing their relative order, such that the largest and smallest selected values differ by exactly one. Return zero if no such selection exists.

### Input format

- Line 1: Integer `N`, the number of elements.
- Line 2: `N` space-separated integers.

### Output format

Print one integer: the length of the longest harmonious subsequence.

### Constraints

- `1 ≤ N ≤ 2 × 10⁴`
- `−10⁹ ≤ nums[i] ≤ 10⁹`

### Example 1

**Input**

```text
7
1 3 2 2 5 2 3
```

**Output**

```text
5
```

**Explanation:** Select `3, 2, 2, 2, 3`. The maximum is 3, the minimum is 2 and their difference is 1. The length is 5.

### Example 2

**Input**

```text
7
1 2 3 4 5 6 7
```

**Output**

```text
2
```

**Explanation:** Each value occurs once. Any pair of consecutive values, such as 1 and 2, forms a harmonious subsequence of length 2.

### Approach

1. Use a `HashMap` to count the frequency of every integer.
2. For each distinct value `x`, check whether `x + 1` exists.
3. If it exists, add both frequencies and update the maximum length.
4. Print the maximum length. If no pair exists, print 0.

Why it works: any valid subsequence contains exactly two distinct values differing by one. For a fixed pair, selecting every occurrence of both values gives the longest possible subsequence while preserving relative order.

### Java solution

```java
import java.util.HashMap;
import java.util.Map;
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);
        int count = input.nextInt();
        Map<Integer, Integer> frequency = new HashMap<>();
        for (int i = 0; i < count; i++) {
            frequency.merge(input.nextInt(), 1, Integer::sum);
        }

        int best = 0;
        for (Map.Entry<Integer, Integer> entry : frequency.entrySet()) {
            int adjacent = frequency.getOrDefault(entry.getKey() + 1, 0);
            if (adjacent > 0) {
                best = Math.max(best, entry.getValue() + adjacent);
            }
        }
        System.out.println(best);
    }
}
```

### Code explanation

| Code | Purpose |
| :--- | :--- |
| `input.nextInt()` | Reads the array size and elements. |
| `frequency.merge(value, 1, Integer::sum)` | Increases the frequency of a value, starting at 1 if absent. |
| `frequency.entrySet()` | Visits each distinct value and its frequency. |
| `getOrDefault(entry.getKey() + 1, 0)` | Gets the count of the next integer, or 0 if absent. |
| `Math.max(...)` | Stores the greatest valid subsequence length. |
| `System.out.println(best)` | Prints the answer. |

### Dry run

For `1 3 2 2 5 2 3`, the frequency map is `{1=1, 2=3, 3=2, 5=1}`. The following table uses ascending key order for illustration; `HashMap` iteration order is unspecified.

| Value | Next value | Combined frequency | Best so far |
| ---: | ---: | ---: | ---: |
| 1 | 2 | 4 | 4 |
| 2 | 3 | 5 | 5 |
| 3 | 4 (absent) | — | 5 |
| 5 | 6 (absent) | — | 5 |

Final answer: **5**.

### Complexity

- **Time:** O(N) expected, using hash-map operations.
- **Auxiliary space:** O(K), where K is the number of distinct values; O(N) in the worst case.

### Edge cases

| Input array | Output | Reason |
| :--- | ---: | :--- |
| `[2, 2, 2, 2]` | 0 | Difference must be exactly 1, not 0. |
| `[-2, -1, -2, -1]` | 4 | Negative integers work as map keys. |
| `[3]` | 0 | One value cannot form a valid pair. |

Both portal samples and the three edge cases above passed local Java execution. No remote submission was made.

[Back to problem index](#problem-index)


<!--
MAINTAINER TEMPLATE — copy below, remove this comment wrapper, and fill with verified details.
Add an index row linking to the exact heading anchor; use a unique stable ID.

## 001 - Problem title

**Status:** Not verified / Sample-tested / Accepted
**Source:** [Original problem](source-url)
**Topics:** Topic names

### Problem description
Explain the task in simple English.

### Input format
Specify every input line.

### Output format
Specify what must be printed.

### Constraints
- Copy verified numeric constraints; do not invent missing ones.

### Example 1

**Input**

```text
sample input
```

**Output**

```text
sample output
```

**Explanation:** Explain the sample.

### Approach
Explain the algorithm in short steps.

### Java solution

```java
// Complete runnable Main class.
```

### Code explanation
Explain the important lines and variables.

### Dry run
Trace the sample with intermediate values.

### Complexity
- Time: O(...)
- Auxiliary space: O(...)

### Edge cases
- List boundary cases and expected behavior.

[Back to problem index](#problem-index)
-->
