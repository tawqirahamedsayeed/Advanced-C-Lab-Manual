# EXP NO: 26 – C PROGRAM TO DISPLAY STACK ELEMENTS USING LINKED LIST

## Aim
To write a C program to display stack elements using a linked list.

## Algorithm
1. Define a structure `Node` with `data` and `next` members.
2. Declare a global pointer `head` and initialize it to `NULL`.
3. Create stack nodes and connect them using the `next` pointer.
4. Define a `display()` function.
5. Traverse the linked list using a pointer `p`.
6. Print each node's data until `p` becomes `NULL`.

## Program
```c
#include <stdio.h>
#include <stdlib.h>

struct Node
{
    int data;
    struct Node *next;
};

struct Node *head = NULL;

void display()
{
    struct Node *p = head;

    if (p == NULL)
    {
        printf("Stack is empty.");
        return;
    }

    printf("Stack elements: ");

    while (p != NULL)
    {
        printf("%d ", p->data);
        p = p->next;
    }
}

int main()
{
    struct Node *a, *b, *c;

    a = malloc(sizeof(struct Node));
    b = malloc(sizeof(struct Node));
    c = malloc(sizeof(struct Node));

    a->data = 10;
    a->next = b;

    b->data = 20;
    b->next = c;

    c->data = 30;
    c->next = NULL;

    head = c;
    c->next = b;
    b->next = a;
    a->next = NULL;

    display();

    free(a);
    free(b);
    free(c);

    return 0;
}
```

## Output
```text
Stack elements: 30 20 10
```

## Result
Thus, the program to display stack elements using a linked list is verified successfully.

---

# EXP NO: 27 – C PROGRAM TO POP AN ELEMENT FROM THE GIVEN STACK USING LINKED LIST

## Aim
To write a C program to pop an element from the given stack using a linked list.

## Algorithm
1. Define a structure `Node` with data and next members.
2. Initialize the `head` pointer to `NULL`.
3. Check whether the stack is empty.
4. If `head` is `NULL`, print "Stack is empty."
5. Otherwise, store the current head in a temporary pointer.
6. Move `head` to the next node.
7. Free the deleted node and display the popped element.

## Program
```c
#include <stdio.h>
#include <stdlib.h>

struct Node
{
    int data;
    struct Node *next;
};

struct Node *head = NULL;

void pop()
{
    struct Node *temp;

    if (head == NULL)
    {
        printf("Stack is empty.");
    }
    else
    {
        temp = head;
        printf("Popped element: %d", head->data);
        head = head->next;
        free(temp);
    }
}

int main()
{
    struct Node *a, *b, *c;

    a = malloc(sizeof(struct Node));
    b = malloc(sizeof(struct Node));
    c = malloc(sizeof(struct Node));

    a->data = 10;
    a->next = b;

    b->data = 20;
    b->next = c;

    c->data = 30;
    c->next = NULL;

    head = c;
    c->next = b;
    b->next = a;
    a->next = NULL;

    pop();

    return 0;
}
```

## Output
```text
Popped element: 30
```

## Result
Thus, the program to pop an element from the given stack using a linked list is verified successfully.

---

# EXP NO: 28 – C PROGRAM TO DISPLAY QUEUE ELEMENTS USING LINKED LIST

## Aim
To write a C program to display queue elements using a linked list.

## Algorithm
1. Define a structure `Node` with data and next members.
2. Declare pointers `front` and `rear`.
3. Initialize both pointers to `NULL`.
4. Check whether the queue is empty.
5. If the queue is empty, print "Queue is empty."
6. Otherwise, traverse from `front` to the last node.
7. Print the data of each node.

## Program
```c
#include <stdio.h>
#include <stdlib.h>

struct Node
{
    int data;
    struct Node *next;
};

struct Node *front = NULL;
struct Node *rear = NULL;

void display()
{
    struct Node *p = front;

    if (front == NULL)
    {
        printf("Queue is empty.");
        return;
    }

    printf("Queue elements: ");

    while (p != NULL)
    {
        printf("%d ", p->data);
        p = p->next;
    }
}

int main()
{
    struct Node *a, *b, *c;

    a = malloc(sizeof(struct Node));
    b = malloc(sizeof(struct Node));
    c = malloc(sizeof(struct Node));

    a->data = 10;
    a->next = b;

    b->data = 20;
    b->next = c;

    c->data = 30;
    c->next = NULL;

    front = a;
    rear = c;

    display();

    free(a);
    free(b);
    free(c);

    return 0;
}
```

## Output
```text
Queue elements: 10 20 30
```

## Result
Thus, the program to display queue elements using a linked list is verified successfully.

---

# EXP NO: 29 – C PROGRAM TO INSERT ELEMENTS IN QUEUE USING LINKED LIST

## Aim
To write a C program to insert elements in a queue using a linked list.

## Algorithm
1. Define a structure `Node` with data and next members.
2. Declare pointers `front` and `rear` and initialize them to `NULL`.
3. Allocate memory for a new node.
4. Store the given value in the new node.
5. Set the next pointer of the new node to `NULL`.
6. If the queue is empty, set both `front` and `rear` to the new node.
7. Otherwise, connect the current rear node to the new node and update `rear`.
8. Display the queue elements.

## Program
```c
#include <stdio.h>
#include <stdlib.h>

struct Node
{
    int data;
    struct Node *next;
};

struct Node *front = NULL;
struct Node *rear = NULL;

void enqueue(int value)
{
    struct Node *p;

    p = malloc(sizeof(struct Node));

    if (p == NULL)
    {
        printf("Memory allocation failed.");
        return;
    }

    p->data = value;
    p->next = NULL;

    if (front == NULL)
    {
        front = rear = p;
    }
    else
    {
        rear->next = p;
        rear = p;
    }
}

void display()
{
    struct Node *p = front;

    printf("Queue elements: ");

    while (p != NULL)
    {
        printf("%d ", p->data);
        p = p->next;
    }
}

int main()
{
    enqueue(10);
    enqueue(20);
    enqueue(30);

    display();

    return 0;
}
```

## Output
```text
Queue elements: 10 20 30
```

## Result
Thus, the program to insert elements in a queue using a linked list is verified successfully.

---

# EXP NO: 30 – C FUNCTION TO FIND THE PEEK OF QUEUE USING LINKED LIST

## Aim
To write a C function to retrieve the peek (front element) of a queue implemented using a linked list.

## Algorithm
1. Define a structure `Node` with data and next members.
2. Declare a pointer `front` to represent the front of the queue.
3. Define a function `peek()`.
4. Check whether `front` is `NULL`.
5. If the queue is empty, display "Queue is empty."
6. Otherwise, return the data stored in the front node.
7. Display the returned value.

## Program
```c
#include <stdio.h>
#include <stdlib.h>

struct Node
{
    int data;
    struct Node *next;
};

struct Node *front = NULL;

int peek()
{
    if (front == NULL)
    {
        printf("Queue is empty.");
        return -1;
    }

    return front->data;
}

int main()
{
    struct Node *a, *b, *c;

    a = malloc(sizeof(struct Node));
    b = malloc(sizeof(struct Node));
    c = malloc(sizeof(struct Node));

    a->data = 10;
    a->next = b;

    b->data = 20;
    b->next = c;

    c->data = 30;
    c->next = NULL;

    front = a;

    printf("Front element: %d", peek());

    free(a);
    free(b);
    free(c);

    return 0;
}
```

## Output
```text
Front element: 10
```

## Result
Thus, the program to retrieve the peek (front element) of a queue implemented using a linked list is verified successfully.
