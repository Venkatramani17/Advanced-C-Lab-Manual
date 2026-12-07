# ADVANCED C PROGRAMMING – MODULE 11

## EXP NO: 21 – C PROGRAM TO CREATE A FUNCTION TO FIND THE GREATEST NUMBER

### Aim:
To write a C program to create a function to find the greatest number.

### Algorithm:
1. Include the necessary header file stdio.h.
2. Define a function max_of_four that accepts four integers.
3. Use if and else if statements to compare the four numbers.
4. Return the greatest number.
5. Declare variables n1, n2, n3, n4 and greater.
6. Read four integers using scanf.
7. Call the max_of_four function and store the result in greater.
8. Display the greatest number.
9. End the program.

### Program:
```c
#include <stdio.h>

int max_of_four(int a, int b, int c, int d)
{
    if(a >= b && a >= c && a >= d)
        return a;
    else if(b >= a && b >= c && b >= d)
        return b;
    else if(c >= a && c >= b && c >= d)
        return c;
    else
        return d;
}

int main()
{
    int n1, n2, n3, n4, greater;

    scanf("%d %d %d %d", &n1, &n2, &n3, &n4);

    greater = max_of_four(n1, n2, n3, n4);

    printf("%d", greater);

    return 0;
}
```

### Output:
```text
10 40 20 30
40
```

### Result:
Thus, the program to create a function to find the greatest number is verified successfully.

---

## EXP NO: 22 – C PROGRAM TO PRINT THE MAXIMUM VALUES FOR THE AND, OR AND XOR COMPARISONS

### Aim:
To write a C program to print the maximum values for the AND, OR and XOR comparisons.

### Algorithm:
1. Start the program.
2. Define a function calculate_the_max that accepts two integers n and k.
3. Initialize variables a, o and x to zero.
4. Use nested loops to iterate through all pairs of integers from 1 to n.
5. Perform bitwise AND, OR and XOR operations on each pair.
6. Update the maximum values if the results are less than k and greater than the previously stored values.
7. Print the maximum AND, OR and XOR values.
8. Read n and k from the user in the main function.
9. Call the calculate_the_max function.
10. End the program.

### Program:
```c
#include <stdio.h>

void calculate_the_max(int n, int k)
{
    int a = 0, o = 0, x = 0;

    for(int i = 1; i <= n; i++)
    {
        for(int j = i + 1; j <= n; j++)
        {
            if((i & j) < k && (i & j) > a)
                a = i & j;

            if((i | j) < k && (i | j) > o)
                o = i | j;

            if((i ^ j) < k && (i ^ j) > x)
                x = i ^ j;
        }
    }

    printf("%d\n%d\n%d", a, o, x);
}

int main()
{
    int n, k;

    scanf("%d %d", &n, &k);

    calculate_the_max(n, k);

    return 0;
}
```

### Output:
```text
5 4
2
3
3
```

### Result:
Thus, the program to print the maximum values for the AND, OR and XOR comparisons is verified successfully.

---

## EXP NO: 23 – C PROGRAM TO WRITE THE LOGIC FOR THE REQUESTS

### Aim:
To write a C program to process requests for managing books on shelves using dynamic arrays.

### Algorithm:
1. Start the program.
2. Declare variables noshel and noque to store the number of shelves and queries.
3. Read the number of shelves and queries from the user.
4. Dynamically allocate memory for shelarr to store books on each shelf.
5. Allocate memory for nobookarr to store the number of books on each shelf.
6. Iterate through the queries using a loop.
7. For query type 1, insert a book with the specified number of pages into the given shelf.
8. For query type 2, print the number of pages in the specified book.
9. For query type 3, print the total number of books on the specified shelf.
10. Free all dynamically allocated memory.
11. End the program.

### Program:
```c
#include <stdio.h>
#include <stdlib.h>

int main()
{
    int noshel, noque;
    int type, x, y;

    scanf("%d %d", &noshel, &noque);

    int **shelarr = calloc(noshel, sizeof(int *));
    int *nobookarr = calloc(noshel, sizeof(int));

    for(int i = 0; i < noque; i++)
    {
        scanf("%d", &type);

        if(type == 1)
        {
            scanf("%d %d", &x, &y);

            int k = nobookarr[x];

            shelarr[x] = realloc(shelarr[x],
                                 (k + 1) * sizeof(int));

            shelarr[x][k] = y;
            nobookarr[x]++;
        }
        else if(type == 2)
        {
            scanf("%d %d", &x, &y);

            printf("%d\n", shelarr[x][y]);
        }
        else if(type == 3)
        {
            scanf("%d", &x);

            printf("%d\n", nobookarr[x]);
        }
    }

    for(int i = 0; i < noshel; i++)
        free(shelarr[i]);

    free(shelarr);
    free(nobookarr);

    return 0;
}
```

### Output:

**Input:**
```text
5
5
1 0 15
1 0 20
1 2 78
2 2 0
3 0
```

**Output:**
```text
78
2
```

### Result:
Thus, the program to write the logic for the requests is verified successfully.

---

## EXP NO: 24 – C PROGRAM TO PRINT THE SUM OF THE INTEGERS IN THE ARRAY

### Aim:
To write a C program to print the sum of the integers in an array.

### Algorithm:
1. Start the program.
2. Declare an integer variable n.
3. Read the number of elements using scanf.
4. Declare an integer array a of size n.
5. Initialize the variable sum to zero.
6. Use a for loop to read each element of the array.
7. Add each element to sum.
8. Print the final sum using printf.
9. End the program.

### Program:
```c
#include <stdio.h>

int main()
{
    int n, sum = 0;

    scanf("%d", &n);

    int a[n];

    for(int i = 0; i < n; i++)
    {
        scanf("%d", &a[i]);
        sum += a[i];
    }

    printf("%d", sum);

    return 0;
}
```

### Output:
```text
5
10 20 30 40 50
150
```

### Result:
Thus, the program to print the sum of the integers in an array is verified successfully.

---

## EXP NO: 25 – C PROGRAM TO COUNT THE NUMBER OF WORDS IN A SENTENCE

### Aim:
To write a C program that counts the number of words in a given sentence.

### Algorithm:
1. Start the program.
2. Declare a character array to store the sentence.
3. Read the sentence using fgets().
4. Initialize the word counter and flag to zero.
5. Traverse each character of the sentence using a loop.
6. Check whether the character is alphanumeric.
7. If the character marks the beginning of a new word, increment the counter and set the flag to 1.
8. If a space or punctuation mark is encountered, reset the flag to zero.
9. Display the total number of words.
10. End the program.

### Program:
```c
#include <stdio.h>
#include <ctype.h>

int main()
{
    char str[500];
    int count = 0, flag = 0;

    printf("Enter a sentence: ");
    fgets(str, sizeof(str), stdin);

    for(int i = 0; str[i] != '\0'; i++)
    {
        if(isalnum((unsigned char)str[i]))
        {
            if(flag == 0)
            {
                count++;
                flag = 1;
            }
        }
        else
            flag = 0;
    }

    printf("Number of words: %d", count);

    return 0;
}
```

### Output:
```text
Enter a sentence: Welcome to C programming.
Number of words: 4
```

### Result:
Thus, the program that counts the number of words in a given sentence is verified successfully.
