# ADVANCED C PROGRAMMING – MODULE 12

## EXP NO: 26 – C PROGRAM TO DISPLAY STACK ELEMENTS USING LINKED LIST

### Aim:
To write a C program to display stack elements using a linked list.

### Algorithm:
1. Start the program.
2. Define a structure Node containing integer data and a next pointer.
3. Declare a global pointer head and initialize it to NULL.
4. Insert elements into the stack using the push function.
5. Define the display function.
6. Initialize a temporary pointer p to head.
7. Traverse the linked list using a while loop.
8. Print the data of the current node.
9. Move to the next node using the next pointer.
10. End the program.

### Program:
```c
#include <stdio.h>
#include <stdlib.h>

struct Node
{
    int data;
    struct Node *next;
} *head = NULL;

void push(int x)
{
    struct Node *p = malloc(sizeof(struct Node));
    p->data = x;
    p->next = head;
    head = p;
}

void display()
{
    struct Node *p = head;

    while(p != NULL)
    {
        printf("%d\n", p->data);
        p = p->next;
    }
}

int main()
{
    push(10);
    push(20);
    push(30);

    printf("Stack elements:\n");
    display();

    return 0;
}
```

### Output:
```text
Stack elements:
30
20
10
```

### Result:
Thus, the program to display stack elements using a linked list is verified successfully.

---

## EXP NO: 27 – C PROGRAM TO POP AN ELEMENT FROM THE GIVEN STACK USING LINKED LIST

### Aim:
To write a C program to pop an element from the given stack using a linked list.

### Algorithm:
1. Start the program.
2. Define the structure for a stack node.
3. Initialize the head pointer to NULL.
4. Insert elements using the push function.
5. Define the pop function.
6. Check whether head is NULL.
7. If the stack is empty, print "Stack is empty".
8. Otherwise, store head in a temporary pointer.
9. Update head to point to the next node.
10. Free the memory allocated to the deleted node.
11. Display the remaining stack elements.
12. End the program.

### Program:
```c
#include <stdio.h>
#include <stdlib.h>

struct Node
{
    int data;
    struct Node *next;
} *head = NULL;

void push(int x)
{
    struct Node *p = malloc(sizeof(struct Node));
    p->data = x;
    p->next = head;
    head = p;
}

void pop()
{
    if(head == NULL)
        printf("Stack is empty\n");
    else
    {
        struct Node *p = head;
        printf("Popped element: %d\n", p->data);

        head = head->next;
        free(p);
    }
}

void display()
{
    struct Node *p = head;

    while(p != NULL)
    {
        printf("%d\n", p->data);
        p = p->next;
    }
}

int main()
{
    push(10);
    push(20);
    push(30);

    printf("Before pop:\n");
    display();

    pop();

    printf("After pop:\n");
    display();

    return 0;
}
```

### Output:
```text
Before pop:
30
20
10
Popped element: 30
After pop:
20
10
```

### Result:
Thus, the program to pop an element from the given stack using a linked list is verified successfully.

---

## EXP NO: 28 – C PROGRAM TO DISPLAY QUEUE ELEMENTS USING LINKED LIST

### Aim:
To write a C program to display queue elements using a linked list.

### Algorithm:
1. Start the program.
2. Define a structure Node containing integer data and a next pointer.
3. Initialize front and rear pointers to NULL.
4. Insert elements into the queue.
5. Define the display function.
6. Check whether the queue is empty.
7. Initialize a temporary pointer to front.
8. Traverse the linked list and print each element.
9. Move the temporary pointer to the next node.
10. End the program.

### Program:
```c
#include <stdio.h>
#include <stdlib.h>

struct Node
{
    int data;
    struct Node *next;
} *front = NULL, *rear = NULL;

void enqueue(int x)
{
    struct Node *p = malloc(sizeof(struct Node));
    p->data = x;
    p->next = NULL;

    if(front == NULL)
        front = rear = p;
    else
    {
        rear->next = p;
        rear = p;
    }
}

void display()
{
    struct Node *p = front;

    if(front == NULL)
        printf("Queue is empty\n");
    else
    {
        while(p != NULL)
        {
            printf("%d\n", p->data);
            p = p->next;
        }
    }
}

int main()
{
    enqueue(10);
    enqueue(20);
    enqueue(30);

    printf("Queue elements:\n");
    display();

    return 0;
}
```

### Output:
```text
Queue elements:
10
20
30
```

### Result:
Thus, the program to display queue elements using a linked list is verified successfully.

---

## EXP NO: 29 – C PROGRAM TO INSERT ELEMENTS IN QUEUE USING LINKED LIST

### Aim:
To write a C program to insert elements in a queue using a linked list.

### Algorithm:
1. Start the program.
2. Define a structure Node containing data and a next pointer.
3. Initialize front and rear pointers to NULL.
4. Define the enqueue function.
5. Allocate memory for a new node using malloc().
6. Assign the given value to the new node and initialize its next pointer to NULL.
7. If the queue is empty, assign the new node to both front and rear.
8. Otherwise, connect the current rear node to the new node.
9. Update rear to point to the new node.
10. Display the queue elements.
11. End the program.

### Program:
```c
#include <stdio.h>
#include <stdlib.h>

struct Node
{
    int data;
    struct Node *next;
} *front = NULL, *rear = NULL;

void enqueue(int x)
{
    struct Node *p = malloc(sizeof(struct Node));
    p->data = x;
    p->next = NULL;

    if(front == NULL)
        front = rear = p;
    else
    {
        rear->next = p;
        rear = p;
    }
}

void display()
{
    struct Node *p = front;

    while(p != NULL)
    {
        printf("%d\n", p->data);
        p = p->next;
    }
}

int main()
{
    int x;

    enqueue(10);
    enqueue(20);
    enqueue(30);

    printf("Enter element to insert: ");
    scanf("%d", &x);

    enqueue(x);

    printf("Queue elements:\n");
    display();

    return 0;
}
```

### Output:
```text
Enter element to insert: 40
Queue elements:
10
20
30
40
```

### Result:
Thus, the program to insert elements in a queue using a linked list is verified successfully.

---

## EXP NO: 30 – C FUNCTION TO FIND THE PEEK OF QUEUE USING LINKED LIST

### Aim:
To write a C function to retrieve the front element of a queue implemented using a linked list.

### Algorithm:
1. Start the program.
2. Define a structure Node containing floating-point data and a next pointer.
3. Initialize front and rear pointers to NULL.
4. Insert elements into the queue using the enqueue function.
5. Define the peek function.
6. Check whether front is NULL.
7. If the queue is empty, print "Queue is empty".
8. Otherwise, access and display the data stored in the front node.
9. End the program.

### Program:
```c
#include <stdio.h>
#include <stdlib.h>

struct Node
{
    float data;
    struct Node *next;
} *front = NULL, *rear = NULL;

void enqueue(float x)
{
    struct Node *p = malloc(sizeof(struct Node));
    p->data = x;
    p->next = NULL;

    if(front == NULL)
        front = rear = p;
    else
    {
        rear->next = p;
        rear = p;
    }
}

void peek()
{
    if(front == NULL)
        printf("Queue is empty\n");
    else
        printf("Peek: %.2f\n", front->data);
}

int main()
{
    enqueue(10.11);
    enqueue(20.22);
    enqueue(30.33);

    peek();

    return 0;
}
```

### Output:
```text
Peek: 10.11
```

### Result:
Thus, the program to retrieve the peek (the front element) of a queue implemented using a linked list is verified successfully.
