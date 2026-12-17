# EXP NO: 6 – C PROGRAM TO PRINT THE LOWERCASE ENGLISH WORD CORRESPONDING TO THE NUMBER

## Aim:
To write a C program to print the lowercase English word corresponding to the number.

## Algorithm:
1. Start.
2. Declare an integer variable `n`.
3. Read the value of `n` from the user.
4. Use a switch statement to check the value of n.
5. Case 5: Print "seventy one".
6. Case 6: Print "seventy two".
7. Case 7 to 13: Print the corresponding English words from "seventy three" to "seventy nine".
8. Use the default case to print "Greater than 13".
9. Return 0 and end the program.

## Program:
```c
#include <stdio.h>

int main() {
    int n;

    printf("Enter a number: ");
    scanf("%d", &n);

    switch(n) {
        case 5: printf("seventy one");
                break;
        case 6: printf("seventy two");
                break;
        case 7: printf("seventy three");
                break;
        case 8: printf("seventy four");
                break;
        case 9: printf("seventy five");
                break;
        case 10: printf("seventy six");
                 break;
        case 11: printf("seventy seven");
                 break;
        case 12: printf("seventy eight");
                 break;
        case 13: printf("seventy nine");
                 break;
        default: printf("Greater than 13");
    }

    return 0;
}
```

## Output:
```text
Enter a number: 5
seventy one
```

## Result:
Thus, the program is verified successfully.

---

# EXP NO: 7 – C PROGRAM TO PRINT THE FREQUENCY OF EACH DIGIT FROM 0 TO 3

## Aim:
To write a C program to print the frequency of each digit from 0 to 3 in a given number.

## Algorithm:
1. Start.
2. Declare a character array `a[50]`.
3. Read the input number as a string.
4. Use an outer loop to check each digit from 0 to 3.
5. Initialize the counter `c` to 0.
6. Use an inner loop to check each character in the string.
7. If the character matches the current digit, increment the counter.
8. Print the frequency of each digit separated by spaces.
9. Return 0 and end the program.

## Program:
```c
#include <stdio.h>

int main() {
    char a[50];
    int i, j, c;

    printf("Enter a number: ");
    scanf("%s", a);

    for(i = 0; i <= 3; i++) {
        c = 0;

        for(j = 0; a[j] != '\0'; j++) {
            if(a[j] == i + '0') {
                c++;
            }
        }

        printf("%d ", c);
    }

    return 0;
}
```

## Output:
```text
Enter a number: 0123012301
3 3 2 2
```

## Result:
Thus, the program is verified successfully.

---

# EXP NO: 8 – C PROGRAM TO PRINT ALL PERMUTATIONS IN STRICT LEXICOGRAPHICAL ORDER

## Aim:
To write a C program to print all permutations of strings in strict lexicographical order using dynamic memory allocation.

## Algorithm:
1. Start.
2. Declare a character pointer `s` to store an array of strings and an integer variable `n`.
3. Read the number of strings from the user.
4. Dynamically allocate memory for the array of strings.
5. Dynamically allocate memory for each string and read the strings.
6. Sort the strings in lexicographical order.
7. Generate all permutations using recursion.
8. Print the permutations in lexicographical order.
9. Free the memory allocated for each string and the array.
10. Return 0 and end the program.

## Program:
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

void permute(char **s, int n, int level,
             int used[], char **result) {
    int i;

    if(level == n) {
        for(i = 0; i < n; i++) {
            printf("%s ", result[i]);
        }
        printf("\n");
        return;
    }

    for(i = 0; i < n; i++) {
        if(used[i] == 0) {
            if(i > 0 && strcmp(s[i], s[i-1]) == 0
               && used[i-1] == 0)
                continue;

            used[i] = 1;
            result[level] = s[i];

            permute(s, n, level + 1, used, result);

            used[i] = 0;
        }
    }
}

int main() {
    char **s, **result, *temp;
    int n, i, j;
    int *used;

    printf("Enter number of strings: ");
    scanf("%d", &n);

    s = malloc(n * sizeof(char *));
    result = malloc(n * sizeof(char *));
    used = calloc(n, sizeof(int));

    if(s == NULL || result == NULL || used == NULL) {
        printf("Memory allocation failed");
        return 1;
    }

    for(i = 0; i < n; i++) {
        s[i] = malloc(100 * sizeof(char));

        if(s[i] == NULL) {
            printf("Memory allocation failed");
            return 1;
        }

        printf("Enter string: ");
        scanf("%99s", s[i]);
    }

    for(i = 0; i < n-1; i++) {
        for(j = i+1; j < n; j++) {
            if(strcmp(s[i], s[j]) > 0) {
                temp = s[i];
                s[i] = s[j];
                s[j] = temp;
            }
        }
    }

    printf("Permutations:\n");
    permute(s, n, 0, used, result);

    for(i = 0; i < n; i++) {
        free(s[i]);
    }

    free(s);
    free(result);
    free(used);

    return 0;
}
```

## Output:
```text
Enter number of strings: 3
Enter string: apple
Enter string: banana
Enter string: cherry

Permutations:
apple banana cherry
apple cherry banana
banana apple cherry
banana cherry apple
cherry apple banana
cherry banana apple
```

## Result:
Thus, the program is verified successfully.

---

# EXP NO: 9 – C PROGRAM TO PRINT A PATTERN OF NUMBERS FROM 1 TO N

## Aim:
To write a C program to print a pattern of numbers from 1 to n as shown below.

## Algorithm:
1. Start.
2. Declare integer variables `n`, `i`, `j`, `len` and `min`.
3. Read the value of n from the user.
4. Calculate the length of the square matrix using `len = n * 2 - 1`.
5. Use nested loops to generate the pattern.
6. Calculate `min` as the minimum distance from the four borders.
7. Print `n - min` for each position.
8. Repeat until the pattern is completed.
9. Return 0 and end the program.

## Program:
```c
#include <stdio.h>

int main() {
    int n, i, j, len, min;

    printf("Enter n: ");
    scanf("%d", &n);

    len = n * 2 - 1;

    for(i = 0; i < len; i++) {
        for(j = 0; j < len; j++) {

            min = i;

            if(j < min)
                min = j;

            if(len - 1 - i < min)
                min = len - 1 - i;

            if(len - 1 - j < min)
                min = len - 1 - j;

            printf("%d ", n - min);
        }

        printf("\n");
    }

    return 0;
}
```

## Output:
```text
Enter n: 4
4 4 4 4 4 4 4
4 3 3 3 3 3 4
4 3 2 2 2 3 4
4 3 2 1 2 3 4
4 3 2 2 2 3 4
4 3 3 3 3 3 4
4 4 4 4 4 4 4
```

## Result:
Thus, the program is verified successfully.

---

# EXP NO: 10 – C PROGRAM TO FIND THE SQUARE OF A NUMBER USING FUNCTION WITHOUT ARGUMENTS WITH RETURN TYPE

## Aim:
To write a C program that calculates the square of a number using a function that does not take any arguments but returns the square of the number.

## Algorithm:
1. Start.
2. Define a function `square()` without arguments and with integer return type.
3. Declare an integer variable `n` inside the function.
4. Ask the user to enter a number.
5. Calculate the square by multiplying the number by itself.
6. Return the squared value from the function.
7. In the main function, call the `square()` function.
8. Display the returned result.
9. Return 0 and end the program.

## Program:
```c
#include <stdio.h>

int square() {
    int n;

    printf("Enter a number: ");
    scanf("%d", &n);

    return n * n;
}

int main() {
    int result;

    result = square();

    printf("Square = %d", result);

    return 0;
}
```

## Output:
```text
Enter a number: 5
Square = 25
```

## Result:
Thus, the program is verified successfully.
