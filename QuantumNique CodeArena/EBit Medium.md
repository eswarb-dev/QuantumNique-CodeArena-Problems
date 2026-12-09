# EBit — MEDIUM

[Back to Main README](../README.md)

**Platform:** EBit  
**Difficulty:** Medium  
**Language:** Java  
**Documented programs:** 2

Program numbers are preserved from the supplied source. Input/output formats not explicitly stated are inferred from the examples and the supplied Java code. Explanations, dry runs, complexity estimates and edge cases are study annotations; they are not additional portal constraints.

## Index

| Program | Problem |
|---|---|
| Program 4 | [Any Prime Number in Range](#program-4---any-prime-number-in-range) |
| Program 5 | [Array Multiplier](#program-5---array-multiplier) |

---

## Program 4 - Any Prime Number in Range

### Problem description

Determine whether the inclusive range from `n1` to `n2` contains at least one prime number. A prime number has exactly two positive divisors: 1 and itself.

### Input format

Two space-separated integers, `n1` and `n2`, describing the inclusive range.

### Output format

Print `True` if at least one number in the range is prime; otherwise print `False`. Preserve this capitalization.

### Constraints

- `n2` is always greater than `n1`.
- Both endpoints are positive.
- 0 and 1 are not prime numbers.
- No upper bound is specified.

### Examples

**Example 1**

Input:

```text
10 12
```

Output:

```text
True
```

**Explanation:** 11 is prime, so the range contains a prime.

**Example 2**

Input:

```text
62 66
```

Output:

```text
False
```

**Explanation:** 62, 63, 64, 65 and 66 are all composite.

### Step-by-step approach

1. Read both range endpoints.
2. Visit each integer from `n1` to `n2`, inclusive.
3. Reject any candidate less than or equal to 1.
4. Check divisibility from 2 up to the square root of the candidate. If a divisor is found, the candidate is not prime.
5. Return immediately when a prime is found; otherwise return false after checking the full range.

### Java solution

```java
import java.util.*;

public class Main{
    public static void main(String[] args){
        Scanner sc=new Scanner(System.in);
        
        int n1=sc.nextInt();
        int n2=sc.nextInt();

        if(hasPrime(n1,n2)){
            System.out.println("True");
        }else{
            System.out.println("False");
        }
        sc.close();
    }
    public static boolean hasPrime(int n1,int n2){
        for(int num=n1;num<=n2;num++){
            if(isPrime(num)){
                return true;
            }
        }
        return false;
    }
    public static boolean isPrime(int num){
        if(num<=1) return false;

        for(int i=2;i*i<=num;i++){
            if(num%i==0){
                return false;
            }
        }
        return true;
    }
}
```

### Code explanation

| Code | Purpose |
|---|---|
| `hasPrime(n1,n2)` | Scans the inclusive range. |
| `isPrime(num)` | Tests whether a candidate is prime. |
| `num<=1` | Rejects values that are not prime by definition. |
| `i*i<=num` | Checks potential factors up to the square root. |
| `num%i==0` | Detects an exact divisor. |
| `return true` in `hasPrime` | Stops scanning once the first prime is found. |

### Dry run

| Candidate | Prime check | Result |
|---:|---|---|
| 10 | Divisible by 2 | Not prime |
| 11 | Not divisible by 2 or 3 | Prime |
| 12 | Not checked; early return | — |

Printed output: `True`.

### Complexity analysis

- **Time complexity:** O(k × √n2) worst case, where k = n2 − n1 + 1, assuming arithmetic does not overflow.
- **Space complexity:** O(1)

### Edge cases

- Range `1 2` returns `True` because 2 is prime.
- A prime at the last endpoint is included.
- A range containing only composite numbers returns `False`.

### Implementation notes

For candidates near `Integer.MAX_VALUE`, `i*i` can overflow; the range loop can also overflow if it reaches the maximum integer without an earlier return. The source provides no maximum endpoint. The original implementation is retained.

[Back to index](#index)

---

## Program 5 - Array Multiplier

### Problem description

Given an array of length `n`, create `n` inner arrays. Each inner array contains `n` copies of the corresponding original element. Numbers should appear as numbers and strings as strings in the output.

### Input format

A single bracketed list containing integers or strings, as shown in the examples.

### Output format

Print a nested list in which every inner list has the same length as the input list and contains repeated copies of one original element.

### Constraints

- Input elements are numbers or strings (the input format specifies integers or strings).
- Each nested array has the same length as the original array.
- Preserve original data types.
- No maximum array length is specified.

### Examples

**Example 1**

Input:

```text
[12, 17, "DX"]
```

Output:

```text
[[12, 12, 12], [17, 17, 17], ["DX", "DX", "DX"]]
```

**Explanation:** The input contains three items, so each item is repeated three times.

**Example 2**

Input:

```text
[12, 13, "TT"]
```

Output:

```text
[[12, 12, 12], [13, 13, 13], ["TT", "TT", "TT"]]
```

**Explanation:** Three rows are created, one for each original item.

### Step-by-step approach

1. Read and trim the input line.
2. Remove the outer brackets and handle the empty list.
3. Split the inner text at commas and trim each token.
4. Create an outer list. For every token, create a row and add the token `n` times.
5. Print the nested list.

### Java solution

```java
import java.util.*;

public class Main{
    public static void main(String[] args){
        Scanner sc=new Scanner(System.in);
        if(!sc.hasNextLine()) return;

        String line=sc.nextLine().trim();
        String inner=line.substring(1,line.length()-1).trim();

        if(inner.isEmpty()){
            System.out.println("[]");
            return;
        }

        String[] items=inner.split(",");
        for(int i=0;i<items.length;i++){
            items[i] = items[i].trim();
        }
        List<List<String>> ans=makeNestedArray(items);
        System.out.println(ans);
        sc.close();
    }
    public static List<List<String>> makeNestedArray(String[] arr){
        int n= arr.length;
        List<List<String>> result=new ArrayList<>();

        for(int i=0;i<n;i++){
            List<String> row=new ArrayList<>();
            for(int j=0;j<n;j++){
                row.add(arr[i]);
            }
            result.add(row);
        }
        return result;
    }
}
```

### Code explanation

| Code | Purpose |
|---|---|
| `line.substring(1,line.length()-1)` | Removes the outer brackets. |
| `inner.split(",")` | Splits the text into individual tokens. |
| `List<List<String>>` | Represents the nested list as rows of string tokens. |
| `row.add(arr[i])` | Adds the same token repeatedly to the current row. |
| `result.add(row)` | Adds the completed row to the outer list. |
| `System.out.println(ans)` | Prints the nested list using Java list formatting. |

### Dry run

| Outer index | Token | Inner list |
|---:|---|---|
| 0 | `12` | `[12, 12, 12]` |
| 1 | `17` | `[17, 17, 17]` |
| 2 | `"DX"` | `["DX", "DX", "DX"]` |

All three rows are collected into the final nested list.

### Complexity analysis

- **Time complexity:** O(n²) list insertions for n elements. Including parsing and printing, O(L + n² + nL), where L is the input character count.
- **Space complexity:** O(n²) references for the nested list, plus O(L) input/token storage. Formatted output can require O(nL + n²) transient space.

### Edge cases

- `[]` prints `[]`.
- A single item produces one inner list containing that item.
- Mixed integers and quoted strings match the displayed examples.

### Implementation notes

The supplied Java code preserves the textual representation of simple tokens, not their actual runtime types: all items are stored as `String`. It matches the illustrated output, but is not a general JSON parser. Strings containing commas or escaped quotes may not be handled correctly. This distinction is documented rather than changing the original code.

[Back to index](#index)
