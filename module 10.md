# ADVANCED C PROGRAMMING – MODULE 10

## EXP NO: 16 – C PROGRAM TO SEARCH A GIVEN ELEMENT IN THE GIVEN LINKED LIST

### Aim:
To write a C program to search a given element in the given linked list.

### Algorithm:
1. Start the program.
2. Define the structure for a node containing character data and a next pointer.
3. Initialize the head pointer to NULL.
4. Insert elements into the linked list.
5. Define the search function to accept a character.
6. Traverse the linked list and compare each node's data with the given character.
7. If the element is found, print its position.
8. Otherwise, print "Element not found".
9. End the program.

### Program:
```c
#include <stdio.h>
#include <stdlib.h>

struct node
{
    char data;
    struct node *next;
} *head = NULL;

void insert(char x)
{
    struct node *newnode = malloc(sizeof(struct node));
    newnode->data = x;
    newnode->next = NULL;

    if(head == NULL)
        head = newnode;
    else
    {
        struct node *temp = head;

        while(temp->next != NULL)
            temp = temp->next;

        temp->next = newnode;
    }
}

void search(char x)
{
    struct node *temp = head;
    int pos = 1;

    while(temp != NULL)
    {
        if(temp->data == x)
        {
            printf("Element found at position %d\n", pos);
            return;
        }

        temp = temp->next;
        pos++;
    }

    printf("Element not found\n");
}

int main()
{
    char x;

    insert('A');
    insert('B');
    insert('C');
    insert('D');

    printf("Enter element to search: ");
    scanf(" %c", &x);

    search(x);

    return 0;
}
```

### Output:
```text
Enter element to search: C
Element found at position 3
```

### Result:
Thus, the program to search a given element in the given linked list is verified successfully.

---

## EXP NO: 17 – C PROGRAM TO INSERT A NODE IN A LINKED LIST

### Aim:
To write a C program to insert a node in a linked list.

### Algorithm:
1. Start the program.
2. Define the structure for a node containing character data and a next pointer.
3. Initialize the head pointer to NULL.
4. Allocate memory for a new node using malloc().
5. Assign the given data to the new node.
6. If the list is empty, assign the new node to head.
7. Otherwise, traverse the list until the last node.
8. Connect the last node to the new node.
9. Display the linked list.
10. End the program.

### Program:
```c
#include <stdio.h>
#include <stdlib.h>

struct node
{
    char data;
    struct node *next;
} *head = NULL;

void insert(char x)
{
    struct node *newnode = malloc(sizeof(struct node));

    newnode->data = x;
    newnode->next = NULL;

    if(head == NULL)
        head = newnode;
    else
    {
        struct node *temp = head;

        while(temp->next != NULL)
            temp = temp->next;

        temp->next = newnode;
    }
}

void display()
{
    struct node *temp = head;

    while(temp != NULL)
    {
        printf("%c ", temp->data);
        temp = temp->next;
    }
}

int main()
{
    insert('A');
    insert('B');
    insert('C');

    printf("Linked list: ");
    display();

    return 0;
}
```

### Output:
```text
Linked list: A B C
```

### Result:
Thus, the program to insert a node in a linked list is verified successfully.

---

## EXP NO: 18 – C PROGRAM TO TRAVERSE A DOUBLY LINKED LIST

### Aim:
To write a C program to traverse a doubly linked list.

### Algorithm:
1. Start the program.
2. Define a structure containing data, previous and next pointers.
3. Initialize the head pointer to NULL.
4. Create and insert nodes into the doubly linked list.
5. Initialize a temporary pointer to head.
6. Traverse the list using a while loop until the temporary pointer becomes NULL.
7. Print the data of the current node.
8. Move the temporary pointer to the next node.
9. End the program.

### Program:
```c
#include <stdio.h>
#include <stdlib.h>

struct node
{
    int data;
    struct node *prev;
    struct node *next;
} *head = NULL;

void insert(int x)
{
    struct node *newnode = malloc(sizeof(struct node));

    newnode->data = x;
    newnode->prev = NULL;
    newnode->next = NULL;

    if(head == NULL)
        head = newnode;
    else
    {
        struct node *temp = head;

        while(temp->next != NULL)
            temp = temp->next;

        temp->next = newnode;
        newnode->prev = temp;
    }
}

void display()
{
    struct node *temp = head;

    while(temp != NULL)
    {
        printf("%d ", temp->data);
        temp = temp->next;
    }
}

int main()
{
    insert(10);
    insert(20);
    insert(30);
    insert(40);

    printf("Doubly linked list: ");
    display();

    return 0;
}
```

### Output:
```text
Doubly linked list: 10 20 30 40
```

### Result:
Thus, the program to traverse a doubly linked list is verified successfully.

---

## EXP NO: 19 – C PROGRAM TO INSERT AN ELEMENT IN DOUBLY LINKED LIST

### Aim:
To write a C program to insert an element in a doubly linked list.

### Algorithm:
1. Start the program.
2. Define the structure for a doubly linked list node.
3. Allocate memory for a new node using malloc().
4. Assign the given value to the new node.
5. Initialize the previous and next pointers to NULL.
6. If the list is empty, assign the new node to head.
7. Otherwise, traverse the list to find the last node.
8. Set the last node's next pointer to the new node.
9. Set the new node's previous pointer to the last node.
10. Display the updated linked list.
11. End the program.

### Program:
```c
#include <stdio.h>
#include <stdlib.h>

struct node
{
    int data;
    struct node *prev;
    struct node *next;
} *head = NULL;

void insert(int x)
{
    struct node *newnode = malloc(sizeof(struct node));

    newnode->data = x;
    newnode->prev = NULL;
    newnode->next = NULL;

    if(head == NULL)
        head = newnode;
    else
    {
        struct node *temp = head;

        while(temp->next != NULL)
            temp = temp->next;

        newnode->prev = temp;
        temp->next = newnode;
    }
}

void display()
{
    struct node *temp = head;

    while(temp != NULL)
    {
        printf("%d ", temp->data);
        temp = temp->next;
    }

    printf("\n");
}

int main()
{
    int x;

    insert(10);
    insert(20);
    insert(30);

    printf("Before insertion: ");
    display();

    printf("Enter element to insert: ");
    scanf("%d", &x);

    insert(x);

    printf("After insertion: ");
    display();

    return 0;
}
```

### Output:
```text
Before insertion: 10 20 30
Enter element to insert: 40
After insertion: 10 20 30 40
```

### Result:
Thus, the program to insert an element in a doubly linked list is verified successfully.

---

## EXP NO: 20 – C FUNCTION TO DELETE A GIVEN ELEMENT IN THE GIVEN LINKED LIST

### Aim:
To write a C function that deletes a given element from a linked list.

### Algorithm:
1. Start the program.
2. Define the structure for a linked list node.
3. Check whether the linked list is empty.
4. If the list is empty, print "List is empty".
5. If the head node contains the given element, update head to the next node and free the deleted node.
6. Otherwise, traverse the linked list using current and previous pointers.
7. If the element is found, update the previous node's next pointer.
8. Free the memory allocated to the deleted node.
9. If the element is not found, print "Element not found".
10. Display the updated linked list.
11. End the program.

### Program:
```c
#include <stdio.h>
#include <stdlib.h>

struct node
{
    int data;
    struct node *next;
} *head = NULL;

void insert(int x)
{
    struct node *newnode = malloc(sizeof(struct node));

    newnode->data = x;
    newnode->next = NULL;

    if(head == NULL)
        head = newnode;
    else
    {
        struct node *temp = head;

        while(temp->next != NULL)
            temp = temp->next;

        temp->next = newnode;
    }
}

void delete(int x)
{
    struct node *temp = head;
    struct node *prev = NULL;

    if(head == NULL)
    {
        printf("List is empty\n");
        return;
    }

    while(temp != NULL && temp->data != x)
    {
        prev = temp;
        temp = temp->next;
    }

    if(temp == NULL)
    {
        printf("Element not found\n");
        return;
    }

    if(prev == NULL)
        head = temp->next;
    else
        prev->next = temp->next;

    free(temp);
}

void display()
{
    struct node *temp = head;

    while(temp != NULL)
    {
        printf("%d ", temp->data);
        temp = temp->next;
    }

    printf("\n");
}

int main()
{
    int x;

    insert(10);
    insert(20);
    insert(30);
    insert(40);

    printf("Before deletion: ");
    display();

    printf("Enter element to delete: ");
    scanf("%d", &x);

    delete(x);

    printf("After deletion: ");
    display();

    return 0;
}
```

### Output:
```text
Before deletion: 10 20 30 40
Enter element to delete: 30
After deletion: 10 20 40
```

### Result:
Thus, the function that deletes a given element from a linked list is verified successfully.
