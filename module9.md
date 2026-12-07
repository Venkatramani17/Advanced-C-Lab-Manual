# ADVANCED C PROGRAMMING – MODULE 9

## EXP NO: 11 – C PROGRAM TO DISPLAY STACK ELEMENTS USING AN ARRAY

### Aim:
To write a C program to display stack elements using an array.

### Algorithm:
1. Include the necessary header file stdio.h.
2. Declare global variables for the stack and top index.
3. Define the display function.
4. Check whether the stack is empty.
5. Traverse the stack from top to bottom.
6. Print each element of the stack.
7. Call the display function from the main function.
8. End the program.

### Program:
```c
#include <stdio.h>

int stack[100], top = -1;

void display()
{
    if(top == -1)
        printf("Stack is empty\n");
    else
    {
        for(int i = top; i >= 0; i--)
            printf("%d\n", stack[i]);
    }
}

int main()
{
    int n;
    printf("Enter number of elements: ");
    scanf("%d", &n);

    printf("Enter stack elements: ");
    for(int i = 0; i < n; i++)
        scanf("%d", &stack[++top]);

    printf("Stack elements:\n");
    display();

    return 0;
}
```

### Output:
```text
Enter number of elements: 3
Enter stack elements: 10 20 30
Stack elements:
30
20
10
```

### Result:
Thus, the program to display stack elements using an array is verified successfully.

---

## EXP NO: 12 – C PROGRAM TO PUSH THE GIVEN ELEMENT INTO A STACK USING ARRAY

### Aim:
To write a C program to push the given element into a stack using an array.

### Algorithm:
1. Start the program.
2. Declare global variables for the stack, size and top index.
3. Define the push function to accept a floating-point number.
4. Check whether the stack is full.
5. If the stack is full, print "Stack Overflow".
6. Otherwise, increment top and insert the element.
7. Call the push function from the main function.
8. Display the stack elements.
9. End the program.

### Program:
```c
#include <stdio.h>

int size = 100, top = -1;
float stack[100];

void push(float x)
{
    if(top == size - 1)
        printf("Stack Overflow\n");
    else
        stack[++top] = x;
}

void display()
{
    for(int i = top; i >= 0; i--)
        printf("%.2f\n", stack[i]);
}

int main()
{
    int n;
    float x;

    printf("Enter number of elements: ");
    scanf("%d", &n);

    printf("Enter elements: ");
    for(int i = 0; i < n; i++)
    {
        scanf("%f", &x);
        push(x);
    }

    printf("Stack elements:\n");
    display();

    return 0;
}
```

### Output:
```text
Enter number of elements: 3
Enter elements: 10.11 20.22 30.33
Stack elements:
30.33
20.22
10.11
```

### Result:
Thus, the program to push the given element into a stack using an array is verified successfully.

---

## EXP NO: 13 – C PROGRAM TO DISPLAY QUEUE ELEMENTS USING ARRAY

### Aim:
To write a C program to display queue elements using an array.

### Algorithm:
1. Start the program.
2. Declare global variables for the queue, front and rear.
3. Define the display function.
4. Check whether the queue is empty.
5. If the queue is empty, print "Queue is empty".
6. Otherwise, traverse the queue from front to rear.
7. Print each element of the queue.
8. Call the display function from the main function.
9. End the program.

### Program:
```c
#include <stdio.h>

int queue[100], front = -1, rear = -1;

void display()
{
    if(front == -1)
        printf("Queue is empty\n");
    else
    {
        for(int i = front; i <= rear; i++)
            printf("%d\n", queue[i]);
    }
}

int main()
{
    int n;

    printf("Enter number of elements: ");
    scanf("%d", &n);

    printf("Enter queue elements: ");
    for(int i = 0; i < n; i++)
    {
        if(front == -1)
            front = 0;

        scanf("%d", &queue[++rear]);
    }

    printf("Queue elements:\n");
    display();

    return 0;
}
```

### Output:
```text
Enter number of elements: 3
Enter queue elements: 10 20 30
Queue elements:
10
20
30
```

### Result:
Thus, the program to display queue elements using an array is verified successfully.

---

## EXP NO: 14 – C PROGRAM TO INSERT ELEMENTS IN QUEUE USING ARRAY

### Aim:
To write a C program to insert elements in a queue using an array.

### Algorithm:
1. Start the program.
2. Declare global variables for the queue, size, front and rear.
3. Define the enqueue function to accept a floating-point number.
4. Check whether the queue is full.
5. If the queue is full, print "Queue Overflow".
6. If the queue is empty, initialize front to 0.
7. Increment rear and insert the element.
8. Call the enqueue function from the main function.
9. Display the queue elements.
10. End the program.

### Program:
```c
#include <stdio.h>

int size = 100, front = -1, rear = -1;
float queue[100];

void enqueue(float x)
{
    if(rear == size - 1)
        printf("Queue Overflow\n");
    else
    {
        if(front == -1)
            front = 0;

        queue[++rear] = x;
    }
}

void display()
{
    if(front == -1)
        printf("Queue is empty\n");
    else
    {
        for(int i = front; i <= rear; i++)
            printf("%.2f\n", queue[i]);
    }
}

int main()
{
    int n;
    float x;

    printf("Enter number of elements: ");
    scanf("%d", &n);

    printf("Enter elements: ");
    for(int i = 0; i < n; i++)
    {
        scanf("%f", &x);
        enqueue(x);
    }

    printf("Queue elements:\n");
    display();

    return 0;
}
```

### Output:
```text
Enter number of elements: 3
Enter elements: 10.11 20.22 30.33
Queue elements:
10.11
20.22
30.33
```

### Result:
Thus, the program to insert elements in a queue using an array is verified successfully.

---

## EXP NO: 15 – C FUNCTION TO DELETE ELEMENTS IN QUEUE USING ARRAY

### Aim:
To write a C function to delete an element from a queue implemented using an array.

### Algorithm:
1. Start the program.
2. Declare global variables for the queue, front and rear.
3. Define the dequeue function.
4. Check whether front is equal to -1.
5. If the queue is empty, print "Queue Underflow".
6. Otherwise, delete the element at the front index.
7. Increment front by 1.
8. If front becomes greater than rear, reset both front and rear to -1.
9. Display the remaining queue elements.
10. End the program.

### Program:
```c
#include <stdio.h>

int queue[100], front = -1, rear = -1;

void enqueue(int x)
{
    if(rear == 99)
        printf("Queue Overflow\n");
    else
    {
        if(front == -1)
            front = 0;

        queue[++rear] = x;
    }
}

void dequeue()
{
    if(front == -1)
        printf("Queue Underflow\n");
    else
    {
        printf("Deleted element: %d\n", queue[front]);
        front++;

        if(front > rear)
            front = rear = -1;
    }
}

void display()
{
    if(front == -1)
        printf("Queue is empty\n");
    else
    {
        for(int i = front; i <= rear; i++)
            printf("%d\n", queue[i]);
    }
}

int main()
{
    int n, x;

    printf("Enter number of elements: ");
    scanf("%d", &n);

    printf("Enter elements: ");
    for(int i = 0; i < n; i++)
    {
        scanf("%d", &x);
        enqueue(x);
    }

    printf("Queue before deletion:\n");
    display();

    dequeue();

    printf("Queue after deletion:\n");
    display();

    return 0;
}
```

### Output:
```text
Enter number of elements: 4
Enter elements: 10 20 30 40
Queue before deletion:
10
20
30
40
Deleted element: 10
Queue after deletion:
20
30
40
```

### Result:
Thus, the function that deletes an element from a queue implemented using an array is verified successfully.
