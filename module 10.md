# EXP NO: 16 – C PROGRAM TO SEARCH A GIVEN ELEMENT IN THE GIVEN LINKED LIST

## Aim:
To write a C program to search a given element in the given linked list.

## Algorithm:
1. Include the necessary header files.
2. Define a structure for a node containing character data and a pointer to the next node.
3. Define a search function to find a specific character in the linked list.
4. Initialize the head of the linked list.
5. Create nodes and insert character values into the linked list.
6. Read the character to be searched.
7. Traverse the linked list and compare each node's data with the search element.
8. If the element is found, print "Element found".
9. Otherwise, print "Element not found".
10. Return 0.

## Program:
```c
#include <stdio.h>
#include <stdlib.h>

struct Node {
    char data;
    struct Node *next;
};

void search(struct Node *head, char key) {
    int pos = 1;

    while(head != NULL) {
        if(head->data == key) {
            printf("Element found at position %d", pos);
            return;
        }

        head = head->next;
        pos++;
    }

    printf("Element not found");
}

int main() {
    struct Node *head, *second, *third;
    char key;

    head = malloc(sizeof(struct Node));
    second = malloc(sizeof(struct Node));
    third = malloc(sizeof(struct Node));

    head->data = 'A';
    head->next = second;

    second->data = 'B';
    second->next = third;

    third->data = 'C';
    third->next = NULL;

    printf("Enter element to search: ");
    scanf(" %c", &key);

    search(head, key);

    free(head);
    free(second);
    free(third);

    return 0;
}
```

## Output:
```text
Enter element to search: B
Element found at position 2
```

## Result:
Thus, the program to search a given element in the given linked list is verified successfully.

---

# EXP NO: 17 – PROGRAM TO INSERT A NODE IN A LINKED LIST

## Aim:
To write a C program to insert a node in a linked list.

## Algorithm:
1. Include the necessary header files.
2. Define a structure for a node containing character data and a pointer to the next node.
3. Define an insert function to insert a new node at the end of the linked list.
4. Create a new node using dynamic memory allocation.
5. Store the given character in the new node.
6. If the list is empty, make the new node the head.
7. Otherwise, traverse the list to the last node.
8. Connect the last node to the new node.
9. Display the linked list.
10. Return 0.

## Program:
```c
#include <stdio.h>
#include <stdlib.h>

struct Node {
    char data;
    struct Node *next;
};

struct Node *head = NULL;

void insert(char ch) {
    struct Node *newNode, *temp;

    newNode = malloc(sizeof(struct Node));

    newNode->data = ch;
    newNode->next = NULL;

    if(head == NULL) {
        head = newNode;
    }
    else {
        temp = head;

        while(temp->next != NULL) {
            temp = temp->next;
        }

        temp->next = newNode;
    }
}

void display() {
    struct Node *temp = head;

    while(temp != NULL) {
        printf("%c ", temp->data);
        temp = temp->next;
    }
}

int main() {
    char ch;
    int n, i;

    printf("Enter number of nodes: ");
    scanf("%d", &n);

    for(i = 0; i < n; i++) {
        printf("Enter character: ");
        scanf(" %c", &ch);
        insert(ch);
    }

    printf("Linked List: ");
    display();

    return 0;
}
```

## Output:
```text
Enter number of nodes: 3
Enter character: A
Enter character: B
Enter character: C
Linked List: A B C
```

## Result:
Thus, the program to insert a node in a linked list is verified successfully.

---

# EXP NO: 18 – C PROGRAM TO TRAVERSE A DOUBLY LINKED LIST

## Aim:
To write a C program to traverse a doubly linked list.

## Algorithm:
1. Include the necessary header files.
2. Define a structure containing data, a previous pointer and a next pointer.
3. Create nodes and connect them to form a doubly linked list.
4. Initialize a temporary pointer to the head of the list.
5. Use a while loop to traverse the list until temp becomes NULL.
6. Print the data of the current node.
7. Move to the next node using temp = temp->next.
8. Return 0.

## Program:
```c
#include <stdio.h>
#include <stdlib.h>

struct Node {
    int data;
    struct Node *prev;
    struct Node *next;
};

int main() {
    struct Node *head, *second, *third, *temp;

    head = malloc(sizeof(struct Node));
    second = malloc(sizeof(struct Node));
    third = malloc(sizeof(struct Node));

    head->data = 10;
    head->prev = NULL;
    head->next = second;

    second->data = 20;
    second->prev = head;
    second->next = third;

    third->data = 30;
    third->prev = second;
    third->next = NULL;

    temp = head;

    printf("Doubly Linked List: ");

    while(temp != NULL) {
        printf("%d ", temp->data);
        temp = temp->next;
    }

    free(head);
    free(second);
    free(third);

    return 0;
}
```

## Output:
```text
Doubly Linked List: 10 20 30
```

## Result:
Thus, the program to traverse a doubly linked list is verified successfully.

---

# EXP NO: 19 – C PROGRAM TO INSERT AN ELEMENT IN DOUBLY LINKED LIST

## Aim:
To write a C program to insert an element in a doubly linked list.

## Algorithm:
1. Include the necessary header files.
2. Define a structure containing data, prev and next pointers.
3. Create a new node and allocate memory for it.
4. Set the data of the new node.
5. If the list is empty, make the new node the head.
6. Otherwise, traverse the list to find the last node.
7. Set the new node's prev pointer to the last node.
8. Update the last node's next pointer to the new node.
9. Display the doubly linked list.
10. Return 0.

## Program:
```c
#include <stdio.h>
#include <stdlib.h>

struct Node {
    int data;
    struct Node *prev;
    struct Node *next;
};

struct Node *head = NULL;

void insert(int value) {
    struct Node *newNode, *temp;

    newNode = malloc(sizeof(struct Node));

    newNode->data = value;
    newNode->next = NULL;

    if(head == NULL) {
        newNode->prev = NULL;
        head = newNode;
    }
    else {
        temp = head;

        while(temp->next != NULL) {
            temp = temp->next;
        }

        temp->next = newNode;
        newNode->prev = temp;
    }
}

void display() {
    struct Node *temp = head;

    while(temp != NULL) {
        printf("%d ", temp->data);
        temp = temp->next;
    }
}

int main() {
    int n, i, value;

    printf("Enter number of elements: ");
    scanf("%d", &n);

    for(i = 0; i < n; i++) {
        printf("Enter element: ");
        scanf("%d", &value);
        insert(value);
    }

    printf("Doubly Linked List: ");
    display();

    return 0;
}
```

## Output:
```text
Enter number of elements: 3
Enter element: 10
Enter element: 20
Enter element: 30
Doubly Linked List: 10 20 30
```

## Result:
Thus, the program to insert an element in a doubly linked list is verified successfully.

---

# EXP NO: 20 – C FUNCTION TO DELETE A GIVEN ELEMENT IN THE GIVEN LINKED LIST

## Aim:
To write a C function that deletes a given element from a linked list.

## Algorithm:
1. Include the necessary header files.
2. Define a structure for a node containing integer data and a pointer to the next node.
3. Define a delete function to remove the given element.
4. Check whether the linked list is empty.
5. If empty, print "List is empty".
6. Otherwise, traverse the linked list to find the element.
7. If the element is in the first node, update head to the next node and free the first node.
8. Otherwise, update the previous node's next pointer to skip the node to be deleted.
9. Free the deleted node.
10. If the element is not found, print "Element not found".
11. Display the remaining linked list.
12. Return 0.

## Program:
```c
#include <stdio.h>
#include <stdlib.h>

struct Node {
    int data;
    struct Node *next;
};

struct Node *head = NULL;

void insert(int value) {
    struct Node *newNode, *temp;

    newNode = malloc(sizeof(struct Node));

    newNode->data = value;
    newNode->next = NULL;

    if(head == NULL) {
        head = newNode;
    }
    else {
        temp = head;

        while(temp->next != NULL) {
            temp = temp->next;
        }

        temp->next = newNode;
    }
}

void delete(int key) {
    struct Node *temp, *prev;

    temp = head;

    if(head == NULL) {
        printf("List is empty");
        return;
    }

    if(temp->data == key) {
        head = temp->next;
        free(temp);
        printf("Element deleted successfully\n");
        return;
    }

    while(temp != NULL && temp->data != key) {
        prev = temp;
        temp = temp->next;
    }

    if(temp == NULL) {
        printf("Element not found\n");
        return;
    }

    prev->next = temp->next;
    free(temp);

    printf("Element deleted successfully\n");
}

void display() {
    struct Node *temp = head;

    while(temp != NULL) {
        printf("%d ", temp->data);
        temp = temp->next;
    }
}

int main() {
    int n, i, value, key;

    printf("Enter number of elements: ");
    scanf("%d", &n);

    for(i = 0; i < n; i++) {
        printf("Enter element: ");
        scanf("%d", &value);
        insert(value);
    }

    printf("Enter element to delete: ");
    scanf("%d", &key);

    delete(key);

    printf("Linked List: ");
    display();

    return 0;
}
```

## Output:
```text
Enter number of elements: 3
Enter element: 10
Enter element: 20
Enter element: 30
Enter element to delete: 20
Element deleted successfully
Linked List: 10 30
```

## Result:
Thus, the function that deletes a given element from a linked list is verified successfully.
