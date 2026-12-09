# LCode — Easy Problems

[Home](../README.md) · **Easy** · [Medium](./MEDIUM.md) · [Hard](./HARD.md)

**Documented problems:** 4  
**Verified solved:** Not available  
**Language:** Java  
**Local validation:** 20/20 test cases passed.

## Index

| Program | Problem | Topics | Status |
| :--- | :--- | :--- | :--- |
| Program 1 | [Image Smoother](#program-1---image-smoother) | Matrices, nested loops, simulation | Sample-tested |
| Program 2 | [Longest Harmonious Subsequence](#program-2---longest-harmonious-subsequence) | Arrays, hashing, frequency counting | Sample-tested |
| Program 3 | [Set Mismatch](#program-3---set-mismatch) | Arrays, frequency counting | Sample-tested |
| Program 4 | [1-bit and 2-bit Characters](#program-4---1-bit-and-2-bit-characters) | Arrays, greedy traversal, simulation | Sample-tested |

> Source: supplied CodeArena LCode Easy material. Java source is preserved; compressed sample inputs and HTML-encoded constraints are normalized for readability. The first problem title is inferred from its description. Explanations, dry runs and edge cases are added as study aids. Local tests do not establish portal acceptance.

---

## Program 1 - Image Smoother

**Status:** Sample-tested locally; portal acceptance not verified.  
**Topics:** Matrices, nested loops, simulation

### Problem description

Given an `m × n` grayscale image matrix, replace each cell with the floor of the average of that cell and all valid neighboring cells in its surrounding 3 × 3 window. Ignore positions outside the matrix. All averages are calculated from the original image.

### Input format

- Line 1: Two integers `m` and `n`.
- Next `m` lines: `n` space-separated pixel values per row.

### Output format

Print the smoothed matrix, one row per line, with space-separated values.

### Constraints

- `1 ≤ m, n ≤ 200`
- `0 ≤ img[i][j] ≤ 255`

### Example 1

**Input**

```text
3 3
1 1 1
1 0 1
1 1 1
```

**Output**

```text
0 0 0
0 0 0
0 0 0
```

**Explanation:** Every neighborhood contains the central zero and otherwise ones, so every average is less than 1 and rounds down to 0.

### Example 2

**Input**

```text
3 3
100 200 100
200 50 200
100 200 100
```

**Output**

```text
137 141 137
141 138 141
137 141 137
```

**Explanation:** The top-left corner uses four pixels: (100 + 200 + 200 + 50) / 4 = 137 after integer division.

### Approach

1. Read the entire image into a two-dimensional array.
2. Visit every cell `(i, j)` and reset `sum` and `count`.
3. Examine rows `i - 1` to `i + 1` and columns `j - 1` to `j + 1`.
4. Add only in-bounds pixels and count them.
5. Print `sum / count` for each cell. Do not change the original image.

**Why it works:** Each valid neighbor is visited exactly once. Since pixel values are nonnegative, Java integer division gives the required floor.

### Java solution

```java
import java.util.*;

public class Main{
    public static void main(String[] args){
        Scanner sc = new Scanner(System.in);
        int m=sc.nextInt();
        int n=sc.nextInt();
        int[][] img=new int[m][n];

        for (int i=0;i<m;i++){
            for(int j=0;j<n;j++){
                img[i][j]=sc.nextInt();
            }
        }
        for (int i=0;i<m;i++){
            for(int j=0;j<n;j++){
                int sum=0;
                int count=0;

                for(int r=i-1;r<=i+1;r++){
                    for(int c=j-1;c<=j+1;c++){
                        if(r>=0 && r<m && c>=0 && c<n){
                            sum +=img[r][c];
                            count++;
                        }
                    }
                }
                if(j>0) System.out.print(" ");
                System.out.print(sum/count);
            }
            System.out.println();
        }
        sc.close();
    }
}
```

### Code explanation

| Code | Purpose |
| :--- | :--- |
| `int[][] img` | Stores the original pixel values. |
| `r = i - 1` / `c = j - 1` | Starts at the upper-left position of the 3 × 3 window. |
| `r >= 0 && r < m && c >= 0 && c < n` | Skips coordinates outside the image. |
| `sum += img[r][c]` and `count++` | Accumulates the valid pixel values and their count. |
| `sum / count` | Computes the rounded-down average. |
| `if(j>0)` | Prints spaces between columns without a leading space. |

### Dry run

For Example 2, compare three kinds of cells:

| Cell (zero-based) | Sum | Valid pixels | Integer average |
| :--- | ---: | ---: | ---: |
| (0, 0) corner | 550 | 4 | 137 |
| (0, 1) edge | 850 | 6 | 141 |
| (1, 1) center | 1250 | 9 | 138 |

The remaining cells are processed in the same way.

### Complexity

- **Time:** O(m × n). Each cell checks at most nine positions.
- **Space:** O(m × n) for the stored input matrix; O(1) extra working space beyond that matrix. The output is printed directly.

### Edge cases

| Input (lines separated by ` / `) | Expected output | Reason |
| :--- | :--- | :--- |
| `1 1 / 255` | `255` | Single pixel; its average is itself. |
| `1 3 / 0 3 6` | `1 3 4` | Single-row image; ignore nonexistent rows. |
| `2 2 / 0 0 / 0 0` | `0 0 / 0 0` | All pixels are zero. |

Both supplied samples and the three added edge cases passed local Java execution.

[Back to index](#index)

---

## Program 2 - Longest Harmonious Subsequence

**Status:** Sample-tested locally; portal acceptance not verified.  
**Topics:** Arrays, hashing, frequency counting

### Problem description

Find the longest subsequence whose maximum and minimum values differ by exactly 1. A subsequence preserves the relative order of selected elements; the elements need not be contiguous. Print 0 if no valid subsequence exists.

### Input format

- Line 1: Integer `N`, the number of elements.
- Line 2: `N` space-separated integers.

### Output format

Print the length of the longest harmonious subsequence.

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

**Explanation:** The subsequence `3, 2, 2, 2, 3` has length 5 and difference 3 − 2 = 1.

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

**Explanation:** Every value occurs once; any consecutive pair gives length 2.

### Approach

1. Count occurrences of each integer using a `HashMap`.
2. For every distinct key `x`, check whether `x + 1` exists.
3. Add the two frequencies and update the maximum length.
4. Print the maximum length.

**Why it works:** A valid integer subsequence can contain only two distinct values differing by one. Taking every occurrence of both gives the longest subsequence for that pair.

### Java solution

```java
import java.util.*;

public class Main{
    public static void main(String[] args){
        Scanner sc=new Scanner(System.in);

        if(!sc.hasNextInt()) return;
        int n=sc.nextInt();

        Map <Integer,Integer> freq=new HashMap<>();
        for ( int i = 0;i<n;i++){
            int num=sc.nextInt();
            freq.put(num,freq.getOrDefault(num,0)+1);
        }
        int maxLen=0;
        for( int key : freq.keySet()){
            if(freq.containsKey(key+1)){
                maxLen=Math.max(maxLen,freq.get(key) + freq.get(key+1));
            }
        }
        System.out.print(maxLen);
    }
}
```

### Code explanation

| Code | Purpose |
| :--- | :--- |
| `freq.getOrDefault(num,0)+1` | Increases the frequency of the current value. |
| `freq.keySet()` | Visits every distinct integer. |
| `freq.containsKey(key+1)` | Checks whether the consecutive larger integer exists. |
| `Math.max(...)` | Keeps the largest combined frequency. |
| `maxLen=0` | Returns zero when no consecutive pair exists. |

### Dry run

Example 1 produces frequencies `{1=1, 2=3, 3=2, 5=1}`. The table illustrates ascending key order; actual `HashMap` iteration order is unspecified.

| Key | Next key | Combined frequency | Best so far |
| ---: | :--- | ---: | ---: |
| 1 | 2 | 4 | 4 |
| 2 | 3 | 5 | 5 |
| 3 | 4 absent | — | 5 |
| 5 | 6 absent | — | 5 |

Final answer: **5**.

### Complexity

- **Time:** O(N) expected, using hash-map operations.
- **Auxiliary space:** O(K), where K is the number of distinct integers; O(N) in the worst case.

### Edge cases

| Input (lines separated by ` / `) | Expected output | Reason |
| :--- | :--- | :--- |
| `4 / 2 2 2 2` | `0` | All values are equal. |
| `4 / -2 -1 -2 -1` | `4` | Negative consecutive values are valid. |
| `1 / 3` | `0` | No pair exists. |

Both supplied samples and the three added edge cases passed local Java execution.

[Back to index](#index)

---

## Program 3 - Set Mismatch

**Status:** Sample-tested locally; portal acceptance not verified.  
**Topics:** Arrays, frequency counting

### Problem description

The original set contains each integer from 1 to N exactly once. One number is duplicated and another is missing. Given the resulting array, find both values.

### Input format

- Line 1: Integer `N`, the number of elements.
- Line 2: `N` space-separated integers.

### Output format

Print the duplicate number followed by the missing number, separated by a space.

### Constraints

- `2 ≤ N ≤ 10,000`
- `1 ≤ arr[i] ≤ N`

### Example 1

**Input**

```text
2
1 1
```

**Output**

```text
1 2
```

**Explanation:** 1 appears twice and 2 is absent.

### Example 2

**Input**

```text
4
1 2 2 4
```

**Output**

```text
2 3
```

**Explanation:** 2 appears twice and 3 is absent.

### Approach

1. Create a frequency array of size `N + 1`.
2. Read each integer and increment its corresponding counter.
3. Scan the counters from index 1 to N.
4. A counter of 2 identifies the duplicate; a counter of 0 identifies the missing number.
5. Print both in the required order.

**Why it works:** Every unaffected number occurs exactly once; only the duplicate and missing number have abnormal counts.

### Java solution

```java
import java.util.*;

public class Main{
    public static void main(String[] args){
        Scanner sc=new Scanner(System.in);
        if(!sc.hasNextInt()) return;
        int n=sc.nextInt();

        int[] count=new int[n+1];
        for(int i=0;i<n;i++){
            int num=sc.nextInt();
            count[num]++;
        }
        int duplicate=-1,missing=-1;
        for(int i=1;i<=n;i++){
            if(count[i]==2){
                duplicate=i;
            }else if(count[i]==0){
                missing=i;
            }
        }
        System.out.print(duplicate + " " + missing);
    }
}
```

### Code explanation

| Code | Purpose |
| :--- | :--- |
| `int[] count=new int[n+1]` | Allocates counters indexed directly by values 1 through N. |
| `count[num]++` | Records another occurrence of the number. |
| `count[i]==2` | Identifies the duplicate. |
| `count[i]==0` | Identifies the missing number. |
| `duplicate + " " + missing` | Prints both answers in the required order. |

### Dry run

For Example 2 (`1 2 2 4`):

| Value | Frequency | Meaning |
| ---: | ---: | :--- |
| 1 | 1 | Present |
| 2 | 2 | Duplicate |
| 3 | 0 | Missing |
| 4 | 1 | Present |

Final answer: **2 3**.

### Complexity

- **Time:** O(N), for counting and scanning.
- **Auxiliary space:** O(N), for the frequency array.

### Edge cases

| Input (lines separated by ` / `) | Expected output | Reason |
| :--- | :--- | :--- |
| `2 / 2 2` | `2 1` | Smallest size; missing number is 1. |
| `4 / 1 1 2 3` | `1 4` | Missing number is N. |
| `5 / 5 2 3 4 5` | `5 1` | Unsorted input and duplicate N. |

Both supplied samples and the three added edge cases passed local Java execution.

[Back to index](#index)

---

## Program 4 - 1-bit and 2-bit Characters

**Status:** Sample-tested locally; portal acceptance not verified.  
**Topics:** Arrays, greedy traversal, simulation

### Problem description

A one-bit character is encoded as `0`. A two-bit character is encoded as `10` or `11`. Given a binary array that ends with `0`, determine whether its final character must be a one-bit character.

### Input format

- Line 1: Integer `n`, the number of bits.
- Line 2: `n` space-separated binary digits.

### Output format

Print `true` if the last character is a one-bit character; otherwise print `false`.

### Constraints

- `1 ≤ n ≤ 1000`
- `bits[i]` is either `0` or `1`.
- The last element is always `0`.

### Example 1

**Input**

```text
4
1 1 1 0
```

**Output**

```text
false
```

**Explanation:** The sequence decodes into `11 | 10`; the last zero is part of a two-bit character.

### Example 2

**Input**

```text
3
1 0 0
```

**Output**

```text
true
```

**Explanation:** The sequence decodes into `10 | 0`; the last zero is a one-bit character.

### Approach

1. Read the bits into an array.
2. Start at index `i = 0`.
3. While `i < n - 1`, advance by two if the current bit is 1; otherwise advance by one.
4. Print whether `i == n - 1`.

**Why it works:** Each leading bit uniquely determines the character length. If decoding reaches the final zero as the start of a character, it must be a one-bit character.

### Java solution

```java
import java.util.*;

public class Main{
    public static void main(String[] args){
        Scanner sc =new Scanner(System.in);
        int n= sc.nextInt();
        int[] bits=new int[n];
        for ( int i =0;i<n;i++){
            bits[i]=sc.nextInt();
        }
        int i =0;
        while(i<n-1){
            if(bits[i]==1){
                i+=2;
            }else{
                i+=1;
            }
        }
        System.out.println(i==n-1);
    }
}
```

### Code explanation

| Code | Purpose |
| :--- | :--- |
| `int[] bits=new int[n]` | Stores the encoded binary sequence. |
| `while(i<n-1)` | Decodes characters before the final zero. |
| `bits[i]==1` | Identifies the start of a two-bit character. |
| `i+=2` | Consumes two bits. |
| `i+=1` | Consumes a single zero. |
| `i==n-1` | Checks if decoding stops at the final zero. |

### Dry run

For Example 1 (`1 1 1 0`):

| Current index | Current bit | Character consumed | Next index |
| ---: | ---: | :--- | ---: |
| 0 | 1 | 11 | 2 |
| 2 | 1 | 10 | 4 |

The final index is 4 rather than `n - 1 = 3`, so the answer is **false**. In Example 2, index 0 advances to 2, which equals `n - 1`, so the answer is **true**.

### Complexity

- **Time:** O(n), including input reading and decoding.
- **Space:** O(n) for the input array; O(1) extra working space beyond that array.

### Edge cases

| Input (lines separated by ` / `) | Expected output | Reason |
| :--- | :--- | :--- |
| `1 / 0` | `true` | Only one character. |
| `2 / 1 0` | `false` | Final zero belongs to a two-bit character. |
| `4 / 0 0 0 0` | `true` | Every character is one bit. |

Both supplied samples and the three added edge cases passed local Java execution.

[Back to index](#index)


<!--
MAINTAINER TEMPLATE — copy below, remove this comment wrapper, and fill with verified details.
Add an index row linking to the exact heading anchor; use the next sequential program number.

## Program N - Problem title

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

[Back to index](#index)
-->
