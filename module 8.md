# ADVANCED C PROGRAMMING – MODULE 8

## EXP NO: 6 – C PROGRAM TO PRINT THE LOWERCASE ENGLISH WORD CORRESPONDING TO THE NUMBER

### Aim:
To write a C program to print the lowercase English word corresponding to the number.

### Algorithm:
1. Start the program.
2. Declare an integer variable n.
3. Read the value of n from the user.
4. Use a switch statement to check the number.
5. Print the corresponding lowercase English word for numbers from 5 to 13.
6. Otherwise, print an appropriate message.
7. End the program.

### Program:
```c
#include <stdio.h>

int main()
{
    int n;
    scanf("%d", &n);

    switch(n)
    {
        case 5: printf("seventy one"); break;
        case 6: printf("seventy two"); break;
        case 7: printf("seventy three"); break;
        case 8: printf("seventy four"); break;
        case 9: printf("seventy five"); break;
        case 10: printf("seventy six"); break;
        case 11: printf("seventy seven"); break;
        case 12: printf("seventy eight"); break;
        case 13: printf("seventy nine"); break;
        default:
            if(n > 13)
                printf("Greater than 13");
            else
                printf("Less than 5");
    }

    return 0;
}
```

### Output:
```text
7
seventy three
```

### Result:
Thus, the program is verified successfully.

---

## EXP NO: 7 – C PROGRAM TO PRINT TEN SPACE-SEPARATED INTEGERS DENOTING THE FREQUENCY OF EACH DIGIT

### Aim:
To write a C program to print ten space-separated integers in a single line denoting the frequency of each digit from 0 to 9.

### Algorithm:
1. Start the program.
2. Declare a character array a[50].
3. Read the string from the user.
4. Use an outer loop to iterate through digits from 0 to 9.
5. Initialize the counter c to 0.
6. Use an inner loop to traverse the string and count occurrences of the current digit.
7. Print the count followed by a space.
8. Repeat for all digits.
9. End the program.

### Program:
```c
#include <stdio.h>

int main()
{
    char a[50];
    int c;

    scanf("%49s", a);

    for(int h = 0; h <= 9; h++)
    {
        c = 0;

        for(int i = 0; a[i] != '\0'; i++)
        {
            if(a[i] == h + '0')
                c++;
        }

        printf("%d", c);

        if(h < 9)
            printf(" ");
    }

    return 0;
}
```

### Output:
```text
a11472o5t6
0 2 1 0 1 1 1 1 0 0
```

### Result:
Thus, the program is verified successfully.

---

## EXP NO: 8 – C PROGRAM TO PRINT ALL PERMUTATIONS IN STRICT LEXICOGRAPHICAL ORDER

### Aim:
To write a C program to print all permutations of the given strings in strict lexicographical order.

### Algorithm:
1. Start the program.
2. Declare a pointer to an array of strings s and an integer n.
3. Read the number of strings from the user.
4. Dynamically allocate memory for n strings.
5. Read each string from the user.
6. Sort the strings in ascending lexicographical order.
7. Print the current permutation.
8. Find the next lexicographical permutation by swapping and reversing the required elements.
9. Repeat until no further permutations exist.
10. Free the allocated memory.
11. End the program.

### Program:
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

void swap(char **a, char **b)
{
    char *temp = *a;
    *a = *b;
    *b = temp;
}

int next_permutation(int n, char **s)
{
    int i = n - 2;

    while(i >= 0 && strcmp(s[i], s[i + 1]) >= 0)
        i--;

    if(i < 0)
        return 0;

    int j = n - 1;

    while(strcmp(s[j], s[i]) <= 0)
        j--;

    swap(&s[i], &s[j]);

    int left = i + 1;
    int right = n - 1;

    while(left < right)
    {
        swap(&s[left], &s[right]);
        left++;
        right--;
    }

    return 1;
}

int main()
{
    int n;
    scanf("%d", &n);

    if(n <= 0)
        return 1;

    char **s = malloc(n * sizeof(char *));

    if(s == NULL)
        return 1;

    for(int i = 0; i < n; i++)
    {
        s[i] = malloc(100 * sizeof(char));

        if(s[i] == NULL)
        {
            for(int j = 0; j < i; j++)
                free(s[j]);

            free(s);
            return 1;
        }

        scanf("%99s", s[i]);
    }

    for(int i = 0; i < n - 1; i++)
    {
        for(int j = i + 1; j < n; j++)
        {
            if(strcmp(s[i], s[j]) > 0)
                swap(&s[i], &s[j]);
        }
    }

    do
    {
        for(int i = 0; i < n; i++)
        {
            printf("%s", s[i]);

            if(i < n - 1)
                printf(" ");
        }

        printf("\n");

    } while(next_permutation(n, s));

    for(int i = 0; i < n; i++)
        free(s[i]);

    free(s);

    return 0;
}
```

### Output:
```text
3
a
b
c
a b c
a c b
b a c
b c a
c a b
c b a
```

### Result:
Thus, the program is verified successfully.

---

## EXP NO: 9 – C PROGRAM TO PRINT A PATTERN OF NUMBERS FROM 1 TO N

### Aim:
To write a C program to print a concentric square pattern of numbers from 1 to n.

### Algorithm:
1. Start the program.
2. Declare integer variables n, i, j, min and len.
3. Read the value of n from the user.
4. Calculate the length of the square using len = 2 * n - 1.
5. Use nested loops to traverse the rows and columns.
6. Calculate the minimum distance from the current position to all four borders.
7. Print the value n - min.
8. Print a newline after each row.
9. End the program.

### Program:
```c
#include <stdio.h>

int main()
{
    int n, i, j, min, len;

    scanf("%d", &n);

    len = 2 * n - 1;

    for(i = 0; i < len; i++)
    {
        for(j = 0; j < len; j++)
        {
            min = i;

            if(j < min)
                min = j;

            if(len - 1 - i < min)
                min = len - 1 - i;

            if(len - 1 - j < min)
                min = len - 1 - j;

            printf("%d", n - min);

            if(j < len - 1)
                printf(" ");
        }

        printf("\n");
    }

    return 0;
}
```

### Output:
```text
4
4 4 4 4 4 4 4
4 3 3 3 3 3 4
4 3 2 2 2 3 4
4 3 2 1 2 3 4
4 3 2 2 2 3 4
4 3 3 3 3 3 4
4 4 4 4 4 4 4
```

### Result:
Thus, the program is verified successfully.

---

## EXP NO: 10 – C PROGRAM TO FIND THE SQUARE OF A NUMBER USING A FUNCTION WITHOUT ARGUMENTS WITH RETURN TYPE

### Aim:
To write a C program to calculate the square of a number using a function without arguments and with a return type.

### Algorithm:
1. Start the program.
2. Define a function square() without arguments and with an integer return type.
3. Declare an integer variable inside the function.
4. Read the number from the user.
5. Calculate the square by multiplying the number by itself.
6. Return the squared value.
7. Call the square() function from the main function.
8. Display the returned result.
9. End the program.

### Program:
```c
#include <stdio.h>

int square(void)
{
    int n;

    printf("Enter a number: ");
    scanf("%d", &n);

    return n * n;
}

int main()
{
    int result;

    result = square();

    printf("Square: %d\n", result);

    return 0;
}
```

### Output:
```text
Enter a number: 5
Square: 25
```

### Result:
Thus, the program is verified successfully.
