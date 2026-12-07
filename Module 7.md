# C Programming – Structures, File Handling and Dynamic Memory Allocation

## EXP NO: 1 – C PROGRAM FOR ARRAY OF STRUCTURE TO CHECK ELIGIBILITY FOR THE VACCINE

### Aim:
To write a C program using an array of structures to check vaccine eligibility for persons above 6 years of age.

### Algorithm:
1. Declare a structure `eligible` with age and name.
2. Declare an array of structures.
3. Input the number of persons.
4. Input the age and name of each person.
5. If age is less than or equal to 6, print "Vaccine Eligibility: No".
6. Otherwise, print "Vaccine Eligibility: Yes".
7. Display the details of each person.
8. Return 0.

### Program:
```c
#include <stdio.h>

struct eligible
{
    int age;
    char n[50];
};

int main()
{
    int count;
    printf("Enter number of persons: ");
    scanf("%d", &count);

    struct eligible e[count];

    for(int i = 0; i < count; i++)
    {
        printf("Enter name and age: ");
        scanf("%49s %d", e[i].n, &e[i].age);
    }

    for(int i = 0; i < count; i++)
    {
        printf("\nName: %s\n", e[i].n);
        printf("Age: %d\n", e[i].age);
        if(e[i].age <= 6)
            printf("Vaccine Eligibility: No\n");
        else
            printf("Vaccine Eligibility: Yes\n");
    }

    return 0;
}
```

### Output:
```text
Enter number of persons: 2
Enter name and age: Ram 18
Enter name and age: Ravi 5

Name: Ram
Age: 18
Vaccine Eligibility: Yes

Name: Ravi
Age: 5
Vaccine Eligibility: No
```

### Result:
Thus, the program to check vaccine eligibility using an array of structures was implemented successfully.

---

## EXP NO: 2 – C PROGRAM FOR PASSING STRUCTURES AS FUNCTION ARGUMENTS AND RETURNING A STRUCTURE FROM A FUNCTION

### Aim:
To write a C program for passing a structure as a function argument and returning a structure from a function.

### Algorithm:
1. Define a structure `numbers` with members a, b and sum.
2. Declare a variable n of type numbers.
3. Prompt the user to enter values for a and b.
4. Input the values using scanf.
5. Call the add function with n as an argument.
6. Calculate the sum and return the structure.
7. Print the result returned by the add function.
8. Return 0.

### Program:
```c
#include <stdio.h>

struct numbers
{
    int a, b, sum;
};

struct numbers add(struct numbers n)
{
    n.sum = n.a + n.b;
    return n;
}

int main()
{
    struct numbers n;

    printf("Enter two numbers: ");
    scanf("%d %d", &n.a, &n.b);

    n = add(n);

    printf("Sum: %d\n", n.sum);

    return 0;
}
```

### Output:
```text
Enter two numbers: 10 20
Sum: 30
```

### Result:
Thus, the program for passing and returning structures using functions was implemented successfully.

---

## EXP NO: 3 – C PROGRAM TO READ A FILE NAME FROM USER AND WRITE THAT FILE USING FOPEN()

### Aim:
To write a C program to read a file name from the user and create the file using fopen().

### Algorithm:
1. Include the necessary header file stdio.h.
2. Begin the main function.
3. Declare a file pointer p and a character array name.
4. Prompt the user to enter a file name.
5. Read the file name using scanf.
6. Open the file using fopen() in write mode.
7. If opening fails, display an error message and return 1.
8. Print a message indicating successful file creation.
9. Close the file using fclose().
10. Return 0.

### Program:
```c
#include <stdio.h>

int main()
{
    FILE *p;
    char name[100];

    printf("Enter file name: ");
    scanf("%99s", name);

    p = fopen(name, "w");

    if(p == NULL)
    {
        printf("Error opening file\n");
        return 1;
    }

    printf("File %s created successfully\n", name);
    printf("File opened successfully\n");

    fclose(p);

    printf("File closed successfully\n");

    return 0;
}
```

### Output:
```text
Enter file name: sample.txt
File sample.txt created successfully
File opened successfully
File closed successfully
```

### Result:
Thus, the program to create a file using fopen() was implemented successfully.

---

## EXP NO: 4 – PROGRAM TO READ A FILE NAME FROM USER, WRITE THAT FILE AND INSERT TEXT INTO THAT FILE

### Aim:
To write a C program to create a file and insert text into that file.

### Algorithm:
1. Include the necessary header file stdio.h.
2. Begin the main function.
3. Declare a file pointer p, character arrays name and text, and an integer num.
4. Input the file name and number of strings.
5. Open the file using fopen() in write mode.
6. If opening fails, print an error message and return 1.
7. Print a message indicating successful file opening.
8. Use a loop to input strings from the user.
9. Write each string into the file using fputs().
10. Close the file using fclose().
11. Print a message indicating successful data insertion.
12. Return 0.

### Program:
```c
#include <stdio.h>

int main()
{
    FILE *p;
    char name[100], text[200];
    int num;

    printf("Enter file name: ");
    scanf("%99s", name);

    printf("Enter number of strings: ");
    scanf("%d", &num);

    getchar();

    p = fopen(name, "w");

    if(p == NULL)
    {
        printf("Error opening file\n");
        return 1;
    }

    printf("File opened successfully\n");
    for(int i = 0; i < num; i++)
    {
        printf("Enter string %d: ", i + 1);
        fgets(text, sizeof(text), stdin);
        fputs(text, p);
    }

    fclose(p);

    printf("Data added successfully\n");

    return 0;
}
```

### Output:
```text
Enter file name: sample.txt
Enter number of strings: 3
File opened successfully
Enter string 1: Hello World
Enter string 2: C Programming
Enter string 3: File Handling
Data added successfully
```

### File Content (sample.txt):
```text
Hello World
C Programming
File Handling
```

### Result:
Thus, the program to create a file and insert text into it was implemented successfully.

---

## EXP NO: 5 – C PROGRAM TO DISPLAY STUDENT DETAILS USING STRUCTURE

### Aim:
To write a C program to dynamically allocate memory to store and display subject names and marks using structures.

### Algorithm:
1. Define a structure containing subject name and marks.
2. Input the number of subjects n.
3. Dynamically allocate memory for n subjects using malloc().
4. If memory allocation fails, display an error message and exit.
5. Use a for loop to input the name and marks of each subject.
6. Store the details in the dynamically allocated memory.
7. Use another for loop to display the subject details.
8. Release the allocated memory using free().
9. Return 0.

### Program:
```c
#include <stdio.h>
#include <stdlib.h>

struct subject
{
    char name[50];
    int marks;
};

int main()
{
    int n;
    struct subject *s;

    printf("Enter number of subjects: ");
    scanf("%d", &n);

    if(n <= 0)
        return 1;

    s = malloc(n * sizeof(struct subject));

    if(s == NULL)
    {
        printf("Memory allocation failed\n");
        return 1;
    }

    for(int i = 0; i < n; i++)
    {
        printf("Enter subject name and marks: ");
        scanf("%49s %d", s[i].name, &s[i].marks);
    }

    printf("\nSubject Details:\n");

    for(int i = 0; i < n; i++)
    {
        printf("Subject: %s\n", s[i].name);
        printf("Marks: %d\n", s[i].marks);
    }

    free(s);

    return 0;
}
```

### Output:
```text
Enter number of subjects: 3
Enter subject name and marks: Mathematics 95
Enter subject name and marks: English 85
Enter subject name and marks: Programming 98

Subject Details:
Subject: Mathematics
Marks: 95
Subject: English
Marks: 85
Subject: Programming
Marks: 98
```

### Result:
Thus, the program to store and display student subject details using structures and dynamic memory allocation was implemented successfully.
