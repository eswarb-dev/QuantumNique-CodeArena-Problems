# HEarth — MEDIUM

[Back to Main README](../README.md)

**Platform:** HEarth  
**Difficulty:** Medium  
**Language:** Java  
**Documented programs:** 1

The original program number and Java solution are preserved. Compressed sample inputs have been reconstructed using the input format and supplied examples. The explanations, dry runs and edge cases below are study annotations.

## Index

| Program | Problem |
|---|---|
| Program 5 | [2 Arrays](#program-5---2-arrays) |

---

## Program 5 - 2 Arrays

### Problem description

Given two arrays `A` and `B`, each containing `N` elements, there are exactly one or two occurrences of `-1` across both arrays. Replace each `-1` with a non-negative integer so that the sums of both arrays become equal.

Find how many distinct assignments of replacement values are possible. Print `Infinite` if there are infinitely many valid assignments.

### Input format

- First line: an integer `N`, the length of each array.
- Second line: `N` space-separated integers representing array `A`.
- Third line: `N` space-separated integers representing array `B`.

### Output format

Print the number of valid replacements, or `Infinite` if there are infinitely many. Print `0` if no valid replacement exists.

### Constraints

- `1 ≤ N ≤ 10^5`
- `-1 ≤ A[i], B[i] ≤ 10^9`
- The total number of `-1` values is exactly 1 or 2.
- Every replacement must be a non-negative integer, with no upper bound stated.

**Source note:** The description calls the known elements positive integers, while the numerical bounds also permit zero. The original bounds are retained; the supplied solution handles zero as well.

### Examples

**Example 1**

Input:

```text
4
1 2 -1 4
3 3 -1 1
```

Output:

```text
Infinite
```

**Explanation:** Both known sums equal 7. Replacing the missing values with `x` and `y` gives `7 + x = 7 + y`. Any non-negative value can be assigned to both, such as `(0, 0)`, `(1, 1)` or `(2, 2)`. There are infinitely many possibilities.

**Example 2**

Input:

```text
4
1 2 -1 4
3 3 3 1
```

Output:

```text
1
```

**Explanation:** The known sum of A is 7 and the sum of B is 10. The missing value must be 3, so there is exactly one valid replacement.

### Step-by-step approach

1. Read `N`.
2. Read both arrays, adding only known values to `sumA` and `sumB` and counting missing values in `negA` and `negB`.
3. If each array has one missing value, print `Infinite`. Both missing values can be increased together without changing the equality.
4. If there is only one missing value, calculate `diff = complete array sum - incomplete array known sum`. If `diff >= 0`, print `1`; otherwise print `0`.
5. If both missing values belong to the same array, calculate the same difference. For `diff >= 0`, the replacements must satisfy `x + y = diff`. There are `diff + 1` ordered pairs, from `(0, diff)` to `(diff, 0)`. Otherwise print `0`.

### Java solution

```java
import java.util.*;

public class Main{
    public static void main(String [] args){
        Scanner sc=new Scanner(System.in);

        if(!sc.hasNextInt()) return;
        int n=sc.nextInt();

        long sumA=0,sumB=0;
        int negA=0,negB=0;

        for ( int i=0;i<n;i++){
            long val=sc.nextLong();
            if (val==-1){
                negA++;
            }else{
                sumA+=val;
            }
        }
        for(int i=0;i<n;i++){
            long val=sc.nextLong();
            if(val==-1){
                negB++;
            }else{
                sumB+=val;
            }
        }
        if(negA==1 && negB==1){
            System.out.println("Infinite");
        }else if(negA+negB==1){
            long diff=(negA==1) ? (sumB-sumA) : (sumA-sumB);
            System.out.println(diff>=0 ? 1:0);
        }else{
            long diff=(negA==2) ? (sumB-sumA) : (sumA-sumB);
            System.out.println(diff>=0 ? (diff+1) : 0);
        }

    }
}
```

### Code explanation

| Code | Purpose |
|---|---|
| `long sumA=0,sumB=0;` | Stores known sums using 64-bit integers because a sum can reach 10^14. |
| `int negA=0,negB=0;` | Counts missing values in each array. |
| `if (val==-1)` | Identifies a missing value rather than adding it to the known sum. |
| `negA==1 && negB==1` | Handles one unknown in each array; infinitely many solutions exist. |
| `negA+negB==1` | Handles the single-unknown case. |
| `diff=(negA==1) ? (sumB-sumA) : (sumA-sumB)` | Calculates the required replacement for the incomplete array. |
| `diff>=0 ? 1:0` | Counts the single solution only when the replacement is non-negative. |
| `diff=(negA==2) ? (sumB-sumA) : (sumA-sumB)` | Calculates the required combined value of two unknowns in the same array. |
| `diff>=0 ? (diff+1) : 0` | Counts all ordered non-negative pairs whose sum equals the difference. |

### Dry run

**Example 2:** `A = [1, 2, -1, 4]`, `B = [3, 3, 3, 1]`

| Step | sumA | negA | sumB | negB |
|---|---:|---:|---:|---:|
| Initial state | 0 | 0 | 0 | 0 |
| Read A[0] = 1 | 1 | 0 | 0 | 0 |
| Read A[1] = 2 | 3 | 0 | 0 | 0 |
| Read A[2] = -1 | 3 | 1 | 0 | 0 |
| Read A[3] = 4 | 7 | 1 | 0 | 0 |
| Read B[0] = 3 | 7 | 1 | 3 | 0 |
| Read B[1] = 3 | 7 | 1 | 6 | 0 |
| Read B[2] = 3 | 7 | 1 | 9 | 0 |
| Read B[3] = 1 | 7 | 1 | 10 | 0 |

- `negA + negB = 1`
- `diff = sumB - sumA = 10 - 7 = 3`
- Since the difference is non-negative, output `1` (the number of assignments, not the replacement value).

**Additional study example:** A = `[-1, -1, 2]`, B = `[1, 2, 3]`.

The known sums are 2 and 6, so `diff = 4`. The possible assignments are:

| First missing value | Second missing value |
|---:|---:|
| 0 | 4 |
| 1 | 3 |
| 2 | 2 |
| 3 | 1 |
| 4 | 0 |

Output: `5`.

### Complexity analysis

- **Time complexity:** O(N) — each of the two arrays is read once; the final calculation takes constant time.
- **Auxiliary space complexity:** O(1) — only sums, counters and temporary scalar variables are stored, excluding input buffering.

### Edge cases

| Situation | A | B | Output |
|---|---|---|---|
| One missing value in each array, unequal known sums | `[-1, 2]` | `[-1, 5]` | `Infinite` |
| One missing value, zero required | `[-1, 2]` | `[1, 1]` | `1` |
| One missing value, negative required | `[-1, 5]` | `[1, 1]` | `0` |
| Two missing values in A, positive difference | `[-1, -1, 2]` | `[1, 2, 3]` | `5` |
| Two missing values in B, positive difference | `[1, 2, 3]` | `[-1, -1, 2]` | `5` |
| Two missing values, zero difference | `[-1, -1, 3]` | `[1, 1, 1]` | `1` |
| Two missing values, negative difference | `[-1, -1, 5]` | `[1, 1, 1]` | `0` |

### Implementation notes

The solution assumes the given guarantee of exactly one or two missing values. It does not need to store the arrays. Replacements at different indices are counted as distinct assignments. The use of `long` avoids overflow for the stated bounds.

[Back to index](#index)
