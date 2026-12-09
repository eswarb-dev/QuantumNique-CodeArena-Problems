# EBit — EASY

[Back to Main README](../README.md)

**Platform:** EBit  
**Difficulty:** Easy  
**Language:** Java  
**Documented programs:** 4

Program numbers are preserved from the supplied source. Input/output formats not explicitly stated are inferred from the examples and the supplied Java code. Explanations, dry runs, complexity estimates and edge cases are study annotations; they are not additional portal constraints.

## Index

| Program | Problem |
|---|---|
| Program 1 | [Find the Discount](#program-1---find-the-discount) |
| Program 2 | [50-30-20 Strategy](#program-2---50-30-20-strategy) |
| Program 3 | [Add a Consecutive List of Numbers](#program-3---add-a-consecutive-list-of-numbers) |
| Program 4 | [Add the Index](#program-4---add-the-index) |

---

## Program 1 - Find the Discount

### Problem description

Calculate the final price after applying a percentage discount to the original price. Round the result to two decimal places.

### Input format

Two space-separated integers: the original price and the discount percentage.

### Output format

Print the discounted price, rounded to two decimal places. The supplied solution omits unnecessary trailing zeroes, matching the example.

### Constraints

- Both inputs are integers.
- The answer should be rounded to two decimal places.
- No numerical input bounds are specified.

### Examples

**Example 1**

Input:

```text
100 75
```

Output:

```text
25
```

**Explanation:** 75% of 100 is 75. Subtracting 75 from 100 gives 25.

### Step-by-step approach

1. Read the original price and discount percentage.
2. Convert the percentage to a decimal using `discount / 100.0`.
3. Subtract the discount amount from the original price.
4. Round to two decimal places and format the result.

### Java solution

```java
import java.util.Scanner;
import java.text.DecimalFormat;
public class Main {
    public static double dis(int price,int discount){
        double finalprice=price - ( price *(discount/100.0));
        return Math.round(finalprice*100.0)/100.0;
    }

    public static void main(String [] args){
        Scanner sc = new Scanner(System.in);
        if (sc.hasNextInt()){
            int price=sc.nextInt();
            int discount=sc.nextInt();
            double result=dis(price,discount);

            DecimalFormat df=new DecimalFormat("#.##");
            System.out.print(df.format(result));
        }
        sc.close();
    }

}
```

### Code explanation

| Code | Purpose |
|---|---|
| `dis(price, discount)` | Calculates the final price. |
| `price * (discount / 100.0)` | Computes the discount amount using floating-point division. |
| `Math.round(finalprice*100.0)/100.0` | Rounds the price to two decimal places. |
| `DecimalFormat("#.##")` | Prints up to two decimal places without unnecessary trailing zeroes. |

### Dry run

| Step | Value |
|---|---:|
| Original price | 100 |
| Discount percentage | 75 |
| Discount amount | 75 |
| Final price | 25 |
| Printed result | 25 |

### Complexity analysis

- **Time complexity:** O(1)
- **Space complexity:** O(1)

### Edge cases

- Zero discount leaves the original price unchanged.
- A 100% discount gives zero.
- Fractional results are rounded to two decimal places.

### Implementation notes

The supplied `DecimalFormat` uses the JVM's default locale; on locales using a decimal comma, fractional output may differ from the expected format. No price or discount range was provided.

[Back to index](#index)

---

## Program 2 - 50-30-20 Strategy

### Problem description

Divide after-tax income into three categories using the 50-30-20 budgeting strategy: 50% for needs, 30% for wants, and 20% for savings or debt repayment.

### Input format

One integer `ati` representing after-tax income.

### Output format

Print the three values in the order Needs Wants Savings, separated by spaces.

### Constraints

- The source specifies the input/output order but does not give numerical bounds or a rounding rule for fractional allocations.

### Examples

**Example 1**

Input:

```text
13450
```

Output:

```text
6725 4035 2690
```

**Explanation:** 50%, 30% and 20% of 13,450 are 6,725, 4,035 and 2,690.

**Example 2**

Input:

```text
10000
```

Output:

```text
5000 3000 2000
```

**Explanation:** The corresponding allocations are 5,000, 3,000 and 2,000.

### Step-by-step approach

1. Read the income.
2. Multiply the income by `0.50`, `0.30` and `0.20`.
3. Convert each result to an integer as in the supplied Java code.
4. Print the allocations in the required order.

### Java solution

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int ati=sc.nextInt();
        int needs=(int)(ati*0.50);
        int wants=(int)(ati*0.30);
        int savings=(int)(ati*.20);

        System.out.print(needs + " " + wants + " " + savings);
        }
    }
```

### Code explanation

| Code | Purpose |
|---|---|
| `ati` | Stores the after-tax income. |
| `(int)(ati*0.50)` | Calculates the needs allocation. |
| `(int)(ati*0.30)` | Calculates the wants allocation. |
| `(int)(ati*.20)` | Calculates the savings allocation. |
| `System.out.print(...)` | Prints the three integer values separated by spaces. |

### Dry run

| Category | Calculation | Result |
|---|---|---:|
| Needs | 13450 × 0.50 | 6725 |
| Wants | 13450 × 0.30 | 4035 |
| Savings | 13450 × 0.20 | 2690 |

### Complexity analysis

- **Time complexity:** O(1)
- **Space complexity:** O(1)

### Edge cases

- Zero income produces `0 0 0` in the supplied code.
- Income divisible by 10 produces whole-number allocations for ordinary nonnegative inputs.
- For income such as 101, integer casts discard fractional parts.

### Implementation notes

The source mentions returning a dictionary, but its explicit output format requires three space-separated values. The original code follows that format. Fractional allocations are truncated by the integer casts; for some incomes their sum is smaller than the original income. The source does not specify how to allocate the remainder.

[Back to index](#index)

---

## Program 3 - Add a Consecutive List of Numbers

### Problem description

Find the sum of all consecutive integers from 1 up to and including the given last number `n`.

### Input format

One integer `n`, the last number in the consecutive sequence.

### Output format

Print the sum of the integers from 1 to `n`.

### Constraints

- Only valid inputs will be provided.
- The source does not specify a numerical range for `n`.

### Examples

**Example 1**

Input:

```text
3
```

Output:

```text
6
```

**Explanation:** 1 + 2 + 3 = 6.

**Example 2**

Input:

```text
10
```

Output:

```text
55
```

**Explanation:** 1 + 2 + ... + 10 = 55.

### Step-by-step approach

1. Read `n`.
2. Use the arithmetic series formula `n * (n + 1) / 2`.
3. Print the calculated sum. No loop is required.

### Java solution

```java
import java.util.Scanner;
public class Main {
    public static void main(String[] args) {
        Scanner sc=new Scanner(System.in);
        int n=sc.nextInt();

        int total=n * (n+1)/2;

        System.out.print(total);
      
    }
}
```

### Code explanation

| Code | Purpose |
|---|---|
| `sc.nextInt()` | Reads the final number. |
| `n * (n + 1) / 2` | Computes the sum of consecutive integers. |
| `total` | Stores the result. |
| `System.out.print(total)` | Prints the sum. |

### Dry run

| Step | Value |
|---|---:|
| n | 10 |
| n + 1 | 11 |
| n × (n + 1) | 110 |
| 110 / 2 | 55 |

### Complexity analysis

- **Time complexity:** O(1)
- **Space complexity:** O(1)

### Edge cases

- `n = 1` gives 1.
- The formula gives 0 for `n = 0`, although the source does not confirm zero is a valid input.
- Large values may overflow Java `int` during multiplication.

### Implementation notes

The original `int` multiplication can overflow from `n = 46341` for nonnegative inputs, even if the final sum fits in an `int`. A wider intermediate type would be needed for larger ranges; the provided code is retained unchanged.

[Back to index](#index)

---

## Program 4 - Add the Index

### Problem description

Add each element's zero-based index to its value and print the updated list. The first element receives 0, the second receives 1, and so on.

### Input format

One line of comma-separated integers, without surrounding square brackets, as shown in the source examples.

### Output format

Print the updated array in bracketed, comma-separated form, with spaces after commas.

### Constraints

- The list contains only numbers.
- The provided Java solution parses integers; no size or numerical bounds are specified.

### Examples

**Example 1**

Input:

```text
-25,-15,3
```

Output:

```text
[-25, -14, 5]
```

**Explanation:** Add indices 0, 1 and 2 to the three values.

**Example 2**

Input:

```text
0,0,0,0,0
```

Output:

```text
[0, 1, 2, 3, 4]
```

**Explanation:** Every element starts at zero, so each new value equals its index.

### Step-by-step approach

1. Read and trim the input line.
2. If the line is empty, print `[]`.
3. Split the line at commas.
4. Parse each token and add its zero-based index.
5. Print the array using `Arrays.toString`.

### Java solution

```java
import java.util.Scanner;
import java.util.Arrays;
public class Main{
    public static void main(String[] args){
        Scanner sc=new Scanner(System.in);

        String line=sc.nextLine().trim();
        if(line.isEmpty()){
            System.out.println("[]");
            return;
        }
        String[] parts=line.split(",");
        int[] result=new int[parts.length];

        for(int i=0;i<parts.length;i++){
            result[i]=Integer.parseInt(parts[i].trim())+i;
        }
        System.out.println(Arrays.toString(result));
        sc.close();
    }
}
```

### Code explanation

| Code | Purpose |
|---|---|
| `line.split(",")` | Separates the input values. |
| `new int[parts.length]` | Allocates the result array. |
| `Integer.parseInt(parts[i].trim()) + i` | Converts each token and adds its index. |
| `Arrays.toString(result)` | Formats the result in brackets. |

### Dry run

| Index | Original value | Calculation | New value |
|---:|---:|---|---:|
| 0 | -25 | -25 + 0 | -25 |
| 1 | -15 | -15 + 1 | -14 |
| 2 | 3 | 3 + 2 | 5 |

### Complexity analysis

- **Time complexity:** O(L), where L is the input character count; O(n) for bounded-size integer tokens.
- **Space complexity:** O(L + n) for tokens, result and formatted output; O(n) for bounded-size integer tokens.

### Edge cases

- An empty input line prints `[]`.
- A single number is unchanged.
- Negative values and whitespace around commas are handled.

### Implementation notes

The source does not specify whether decimal numbers or extremely large integers are allowed. The original implementation accepts Java `int` values only, and addition may overflow at the upper integer boundary.

[Back to index](#index)
