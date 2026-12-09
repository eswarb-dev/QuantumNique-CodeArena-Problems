# LCode — Medium Problems

[Home](../README.md) · [Easy](./EASY.md) · **Medium** · [Hard](./HARD.md)

**Documented problems:** 2  
**Verified solved:** Not available  
**Language:** Java  
**Local validation:** 10/10 test cases passed (English-US locale).

## Index

| Program | Problem | Topics | Status |
| :--- | :--- | :--- | :--- |
| Program 6 | [Apply Discount to Prices](#program-6---apply-discount-to-prices) | Strings, parsing, formatting | Sample-tested |
| Program 9 | [Bitwise OR of Even Numbers in an Array](#program-9---bitwise-or-of-even-numbers-in-an-array) | Bitwise OR, parity, arrays | Sample-tested |

> Source: supplied CodeArena LCode Medium material. Original program numbers and Java code are preserved. Compressed sample inputs and HTML-encoded constraints are normalized. Program 9's incomplete input-format text is reconstructed from the supplied code and examples. Explanations, dry runs and additional edge cases are study aids. Local tests do not establish portal acceptance.

---

## Program 6 - Apply Discount to Prices

**Status:** Sample-tested locally; portal acceptance not verified.  
**Topics:** Strings, parsing, formatting

### Problem description

Given a sentence and a percentage discount, identify valid price words and apply the discount to them. A price begins with `$` followed only by digits. Format discounted prices with exactly two decimal places. Leave every other word unchanged. For example, `$100` is valid, but `100`, `$`, `$1e5`, `5$` and `$10$` are not.

### Input format

- Line 1: A sentence.
- Line 2: An integer `discount`, representing the percentage discount.

### Output format

Print the modified sentence with discounted prices and all other words preserved.

### Constraints

- `1 ≤ sentence.length() ≤ 100000`
- The sentence contains lowercase English letters, digits, spaces and `$`.
- No leading or trailing spaces; words are separated by exactly one space.
- Valid prices contain at most 10 digits and no leading zeroes.
- `0 ≤ discount ≤ 100`

### Example 1

**Input**

```text
there are $1 $2 and 5$ candies in the shop
50
```

**Output**

```text
there are $0.50 $1.00 and 5$ candies in the shop
```

**Explanation:** A 50% discount reduces `$1` to `$0.50` and `$2` to `$1.00`. `5$` is not a valid price because the dollar sign is at the end.

### Example 2

**Input**

```text
1 2 $3 4 $5 $6 7 8$ $9 $10$
100
```

**Output**

```text
1 2 $0.00 4 $0.00 $0.00 7 8$ $0.00 $10$
```

**Explanation:** A 100% discount makes every valid price zero. `8$` and `$10$` remain unchanged because their formats are invalid.

### Approach

1. Read the sentence and discount.
2. Split the sentence into words using the space character.
3. For each word, check whether it begins with `$` and contains at least one digit after it.
4. Check that every character after `$` is a digit.
5. Convert a valid price to `long` and calculate `price × (100 − discount) / 100`.
6. Format the discounted value to two decimal places and append it to the result. Otherwise, append the original word.
7. Print the reconstructed sentence.

**Why it works:** The character checks distinguish valid price tokens from ordinary words under the supplied constraints. Processing each word in order preserves the sentence structure.

### Java solution

```java
import java.util.*;

public class Main{
    public static void main(String[] args){
        Scanner sc=new Scanner(System.in);

        if(!sc.hasNextLine()) return;
        String sentence=sc.nextLine();
        int discount=sc.nextInt();

        String[] words=sentence.split(" ");
        StringBuilder result= new StringBuilder();

        for(int i=0;i<words.length;i++){
            if(i>0) result.append(" ");

            String word=words[i];
            boolean isValid=word.length()>=2 && word.charAt(0)=='$';

            for(int j=1;j<word.length() && isValid;j++){
                if(!Character.isDigit(word.charAt(j))){
                    isValid=false;
                }
            }
            if(isValid){
                long price=Long.parseLong(word.substring(1));
                double discounted=price*(100.0-discount)/100.0;
                result.append(String.format("$%.2f",discounted));
            }else{
                result.append(word);
            }
        }
        System.out.println(result.toString());
    }
}
```

### Code explanation

| Code | Purpose |
| :--- | :--- |
| `sc.nextLine()` | Reads the entire sentence, including spaces. |
| `sentence.split(" ")` | Separates the sentence into individual words. |
| `word.length() >= 2 && word.charAt(0) == '$'` | Checks for a dollar sign and at least one following character. |
| `Character.isDigit(word.charAt(j))` | Rejects any non-digit character after the dollar sign. |
| `Long.parseLong(word.substring(1))` | Extracts and converts the numeric portion; `long` supports ten-digit prices. |
| `price*(100.0-discount)/100.0` | Computes the price remaining after discount. |
| `String.format("$%.2f", discounted)` | Formats the price to two decimal places. |
| `StringBuilder result` | Builds the final sentence while preserving word order. |

### Dry run

For Example 1, `discount = 50`:

| Word | Valid price? | Calculation | Appended word |
| :--- | :--- | :--- | :--- |
| `there` | No | — | `there` |
| `are` | No | — | `are` |
| `$1` | Yes | 1 × 50 / 100 | `$0.50` |
| `$2` | Yes | 2 × 50 / 100 | `$1.00` |
| `and` | No | — | `and` |
| `5$` | No | — | `5$` |
| `candies in the shop` (four words) | No | — | `candies in the shop` |

The final sentence is `there are $0.50 $1.00 and 5$ candies in the shop`.

### Complexity

- **Time:** O(L), where L is the sentence length. Splitting, validating and rebuilding the sentence process O(L) characters; valid prices have at most 10 digits.
- **Space:** O(L) for the split words and constructed result.

### Edge cases

| Sentence | Discount | Expected output | Reason |
| :--- | ---: | :--- | :--- |
| `$123` | 0 | `$123.00` | No discount; still format to two decimal places. |
| `$ $1e5 5$ $10$ 100` | 50 | `$ $1e5 5$ $10$ 100` | No valid price tokens. |
| `$9999999999` | 1 | `$9899999999.01` | Ten-digit price requires `long`. |

Both supplied examples and three added edge cases passed local Java execution. **Implementation note:** The original code uses the default locale for `String.format`; locales with comma decimal separators may produce different output. For a future portability improvement, specify `Locale.US`. The supplied code is unchanged.

[Back to index](#index)

---

## Program 9 - Bitwise OR of Even Numbers in an Array

**Status:** Sample-tested locally; portal acceptance not verified.  
**Topics:** Bitwise OR, parity, arrays

### Problem description

Given an array of integers, calculate the bitwise OR of all even numbers. Ignore every odd number. If the array contains no even numbers, print `0`.

The bitwise OR operator (`|`) sets an output bit to 1 whenever at least one corresponding input bit is 1.

### Input format

- Line 1: Integer `n`, the number of elements.
- Line 2: `n` space-separated integers.

The first input line is inferred from the supplied Java solution and examples because the source input-format heading contains incomplete text.

### Output format

Print the bitwise OR of all even numbers.

### Constraints

- `1 ≤ n ≤ 100`
- `1 ≤ nums[i] ≤ 100`

### Example 1

**Input**

```text
3
7 9 11
```

**Output**

```text
0
```

**Explanation:** All elements are odd, so the result remains zero.

### Example 2

**Input**

```text
6
1 2 3 4 5 6
```

**Output**

```text
6
```

**Explanation:** The even elements are 2, 4 and 6. `2 | 4 | 6 = 6` because `010 | 100 | 110 = 110` in binary.

### Approach

1. Read `n` and initialize `result` to 0.
2. Read each number in the input.
3. If `num % 2 == 0`, the number is even; update `result = result | num`.
4. Ignore odd numbers.
5. Print the final result.

**Why it works:** After each iteration, `result` contains the OR of all even elements processed so far. Zero is the identity for OR, so if no even element appears the answer remains zero.

### Java solution

```java
import java.util.*;

public class Main{
    public static void main(String[] args){
        Scanner sc=new Scanner(System.in);
        int n=sc.nextInt();
        int result=0;

        for(int i=0;i<n;i++){
            int num=sc.nextInt();
            if(num%2==0){
                result=result|num;
            }
        }
        System.out.println(result);
        sc.close();
    }
}
```

### Code explanation

| Code | Purpose |
| :--- | :--- |
| `int n=sc.nextInt()` | Reads the number of elements. |
| `int result=0` | Initializes the OR accumulator. |
| `for(int i=0;i<n;i++)` | Processes every input number once. |
| `num%2==0` | Checks whether the number is even. |
| `result=result\|num` | Combines the current even number with the accumulated OR. |
| `System.out.println(result)` | Prints the answer. |

### Dry run

For Example 2:

| Number | Even? | Operation | Result (decimal) | Result (binary) |
| ---: | :--- | :--- | ---: | :--- |
| 1 | No | Skip | 0 | `000` |
| 2 | Yes | `0 \| 2` | 2 | `010` |
| 3 | No | Skip | 2 | `010` |
| 4 | Yes | `2 \| 4` | 6 | `110` |
| 5 | No | Skip | 6 | `110` |
| 6 | Yes | `6 \| 6` | 6 | `110` |

Final answer: `6`.

### Complexity

- **Time:** O(n), because every number is read once.
- **Auxiliary space:** O(1), because the solution uses only a few integer variables and does not store the array.

### Edge cases

| Input (lines separated by `/`) | Expected output | Reason |
| :--- | ---: | :--- |
| `1 / 8` | 8 | Only one even element. |
| `4 / 2 2 2 2` | 2 | Repeated OR with the same value does not change it. |
| `3 / 2 4 8` | 14 | Distinct set bits are combined. |

Both supplied examples and three added edge cases passed local Java execution.

[Back to index](#index)

---

<!--
MAINTAINER TEMPLATE — copy below, remove this comment wrapper, and fill with verified details.
Add an index row linking to the exact heading anchor; preserve the exact program number from the source TXT file; never renumber or fill gaps.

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
