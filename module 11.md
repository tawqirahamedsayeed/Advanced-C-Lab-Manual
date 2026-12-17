# EXP NO: 21 – C PROGRAM TO CREATE A FUNCTION TO FIND THE GREATEST NUMBER

## Aim
To write a C program to create a function to find the greatest number among four integers.

## Algorithm
1. Include the header file `stdio.h`.
2. Declare a function `max_of_four()` that accepts four integers.
3. Compare the four numbers using `if` and `else if` statements.
4. Read four integers from the user.
5. Call the function and display the greatest number.

## Program
```c
#include <stdio.h>

int max_of_four(int a, int b, int c, int d)
{
    if (a >= b && a >= c && a >= d)
        return a;
    else if (b >= a && b >= c && b >= d)
        return b;
    else if (c >= a && c >= b && c >= d)
        return c;
    else
        return d;
}

int main()
{
    int n1, n2, n3, n4, greater;

    printf("Enter four numbers: ");
    scanf("%d %d %d %d", &n1, &n2, &n3, &n4);

    greater = max_of_four(n1, n2, n3, n4);

    printf("Greatest number = %d", greater);

    return 0;
}
```

## Output
```text
Enter four numbers: 10 25 15 20
Greatest number = 25
```

## Result
Thus, the program to create a function to find the greatest number is verified successfully.

---

# EXP NO: 22 – C PROGRAM TO PRINT THE MAXIMUM VALUES FOR THE AND, OR AND XOR COMPARISONS

## Aim
To write a C program to print the maximum values for the AND, OR and XOR comparisons.

## Algorithm
1. Define a function `calculate_the_max()` that accepts two integers `n` and `k`.
2. Initialize variables `a`, `o`, and `x` to zero.
3. Use nested loops to generate pairs of numbers from 1 to n.
4. Calculate the AND, OR and XOR results for each pair.
5. Check whether each result is less than k.
6. Update the maximum values.
7. Print the maximum AND, OR and XOR values.

## Program
```c
#include <stdio.h>

void calculate_the_max(int n, int k)
{
    int a = 0, o = 0, x = 0;

    for (int i = 1; i <= n; i++)
    {
        for (int j = i + 1; j <= n; j++)
        {
            if ((i & j) < k && (i & j) > a)
                a = i & j;

            if ((i | j) < k && (i | j) > o)
                o = i | j;

            if ((i ^ j) < k && (i ^ j) > x)
                x = i ^ j;
        }
    }

    printf("%d\n%d\n%d\n", a, o, x);
}

int main()
{
    int n, k;

    scanf("%d %d", &n, &k);

    calculate_the_max(n, k);

    return 0;
}
```

## Output
```text
5 4
2
3
3
```

## Result
Thus, the program to print the maximum values for the AND, OR and XOR comparisons is verified successfully.

---

# EXP NO: 23 – C PROGRAM TO WRITE THE LOGIC FOR THE REQUESTS

## Aim
To write a C program to implement the logic for managing books on shelves using queries.

## Algorithm
1. Declare variables `noshel` and `noque` to store the number of shelves and queries.
2. Read the number of shelves and queries.
3. Declare a 2D array to store the number of pages of books on each shelf.
4. Declare an array to store the number of books on each shelf.
5. Process each query using a loop.
6. For query type 1, add a book to the specified shelf.
7. For query type 2, display the number of pages of a specified book.
8. For query type 3, display the number of books on a specified shelf.

## Program
```c
#include <stdio.h>

int main()
{
    int noshel, noque;

    scanf("%d %d", &noshel, &noque);

    int shelarr[100][100];
    int nobookarr[100] = {0};

    for (int i = 0; i < noque; i++)
    {
        int type, x, y;

        scanf("%d %d", &type, &x);

        if (type == 1)
        {
            scanf("%d", &y);

            shelarr[x][nobookarr[x]] = y;
            nobookarr[x]++;
        }
        else if (type == 2)
        {
            scanf("%d", &y);

            printf("%d\n", shelarr[x][y]);
        }
        else if (type == 3)
        {
            printf("%d\n", nobookarr[x]);
        }
    }

    return 0;
}
```

## Output
```text
5 5
1 0 15
1 0 20
1 1 30
2 0 1
3 0
20
2
```

## Result
Thus, the program to implement the logic for managing books on shelves using queries is verified successfully.

---

# EXP NO: 24 – C PROGRAM TO PRINT THE SUM OF THE INTEGERS IN THE ARRAY

## Aim
To write a C program to print the sum of the integers in an array.

## Algorithm
1. Declare a variable `n` to store the number of integers.
2. Read the value of `n`.
3. Declare an array to store the integers.
4. Initialize the variable `sum` to zero.
5. Use a loop to read each integer.
6. Add each integer to `sum`.
7. Print the final sum.

## Program
```c
#include <stdio.h>

int main()
{
    int n, sum = 0;

    printf("Enter the number of elements: ");
    scanf("%d", &n);

    int a[n];

    printf("Enter the elements: ");

    for (int i = 0; i < n; i++)
    {
        scanf("%d", &a[i]);
        sum = sum + a[i];
    }

    printf("Sum = %d", sum);

    return 0;
}
```

## Output
```text
Enter the number of elements: 5
Enter the elements: 10 20 30 40 50
Sum = 150
```

## Result
Thus, the program to print the sum of the integers in an array is verified successfully.

---

# EXP NO: 25 – C PROGRAM TO COUNT THE NUMBER OF WORDS IN A SENTENCE

## Aim
To write a C program that counts the number of words in a given sentence.

## Algorithm
1. Include the header files `stdio.h` and `ctype.h`.
2. Declare a character array to store the sentence.
3. Read the sentence using `fgets()`.
4. Initialize the word counter to zero.
5. Traverse each character in the sentence.
6. If the current character is not a whitespace and the previous character is a whitespace or the beginning of the sentence, increment the counter.
7. Display the total number of words.

## Program
```c
#include <stdio.h>
#include <ctype.h>

int main()
{
    char str[200];
    int count = 0;

    printf("Enter a sentence: ");
    fgets(str, sizeof(str), stdin);

    for (int i = 0; str[i] != '\0'; i++)
    {
        if (!isspace(str[i]) &&
            (i == 0 || isspace(str[i - 1])))
        {
            count++;
        }
    }

    printf("Number of words = %d", count);

    return 0;
}
```

## Output
```text
Enter a sentence: C programming is very easy
Number of words = 5
```

## Result
Thus, the program to count the number of words in a given sentence is verified successfully.
