# EXP NO: 11 – C PROGRAM TO DISPLAY STACK ELEMENTS USING AN ARRAY

## Aim:
To write a C program to display stack elements using an array.

## Algorithm:
1. Include the necessary header file `stdio.h`.
2. Declare a global stack array and an integer variable `top`.
3. Initialize `top` to -1.
4. Define the display function to check whether the stack is empty.
5. If the stack is empty, print "Stack is empty".
6. Otherwise, use a loop to display all stack elements from top to bottom.
7. In the main function, insert elements into the stack.
8. Call the display function.
9. Return 0.

## Program:
```c
#include <stdio.h>

int stack[100], top = -1;

void display() {
    int i;

    if(top == -1) {
        printf("Stack is empty");
    }
    else {
        printf("Stack elements:\n");

        for(i = top; i >= 0; i--) {
            printf("%d\n", stack[i]);
        }
    }
}

int main() {
    stack[++top] = 10;
    stack[++top] = 20;
    stack[++top] = 30;

    display();

    return 0;
}
```

## Output:
```text
Stack elements:
30
20
10
```

## Result:
Thus, the program to display stack elements using an array is verified successfully.

---

# EXP NO: 12 – PROGRAM TO PUSH THE GIVEN ELEMENT INTO A STACK USING ARRAY

## Aim:
To create a C program to push the given element into a stack using an array.

## Algorithm:
1. Declare a global array `stack`, integer variable `top` and stack size.
2. Initialize `top` to -1.
3. Define the push function to insert a floating-point number into the stack.
4. Check whether the stack is full.
5. If the stack is full, print "Stack Overflow".
6. Otherwise, increment top and insert the given element.
7. Read the element from the user.
8. Call the push function and display the stack.
9. Return 0.

## Program:
```c
#include <stdio.h>

float stack[100];
int top = -1;

void push(float n) {
    if(top == 99) {
        printf("Stack Overflow\n");
    }
    else {
        top++;
        stack[top] = n;
        printf("Element pushed successfully\n");
    }
}

int main() {
    float n;
    int i;

    printf("Enter element to push: ");
    scanf("%f", &n);

    push(n);

    printf("Stack elements:\n");

    for(i = top; i >= 0; i--) {
        printf("%.2f\n", stack[i]);
    }

    return 0;
}
```

## Output:
```text
Enter element to push: 25.5
Element pushed successfully
Stack elements:
25.50
```

## Result:
Thus, the program to push the given element into a stack using an array is verified successfully.

---

# EXP NO: 13 – C PROGRAM TO DISPLAY QUEUE ELEMENTS USING ARRAY

## Aim:
To write a C program to display queue elements using an array.

## Algorithm:
1. Include the necessary header file `stdio.h`.
2. Declare a global queue array, front and rear variables.
3. Initialize front and rear to -1.
4. Define the display function.
5. Check whether the queue is empty.
6. If empty, print "Queue is empty".
7. Otherwise, use a loop to display all queue elements from front to rear.
8. Insert some elements into the queue.
9. Call the display function.
10. Return 0.

## Program:
```c
#include <stdio.h>

int queue[100];
int front = -1, rear = -1;

void display() {
    int i;

    if(front == -1) {
        printf("Queue is empty");
    }
    else {
        printf("Queue elements:\n");

        for(i = front; i <= rear; i++) {
            printf("%d\n", queue[i]);
        }
    }
}

int main() {
    queue[++rear] = 10;
    front = 0;

    queue[++rear] = 20;
    queue[++rear] = 30;

    display();

    return 0;
}
```

## Output:
```text
Queue elements:
10
20
30
```

## Result:
Thus, the program to display queue elements using an array is verified successfully.

---

# EXP NO: 14 – C PROGRAM TO INSERT ELEMENTS IN QUEUE USING ARRAY

## Aim:
To write a C program to insert elements in a queue using an array.

## Algorithm:
1. Declare a global array `queue`, front and rear variables.
2. Initialize front and rear to -1.
3. Define the enqueue function to insert a floating-point number.
4. Check whether the queue is full.
5. If the queue is full, print "Queue Overflow".
6. Otherwise, check whether the queue is empty.
7. If empty, initialize front to 0.
8. Increment rear and insert the given element.
9. Read the element from the user.
10. Call the enqueue function and display the queue.
11. Return 0.

## Program:
```c
#include <stdio.h>

float queue[100];
int front = -1, rear = -1;

void enqueue(float n) {
    if(rear == 99) {
        printf("Queue Overflow\n");
    }
    else {
        if(front == -1) {
            front = 0;
        }

        rear++;
        queue[rear] = n;

        printf("Element inserted successfully\n");
    }
}

int main() {
    float n;
    int i;

    printf("Enter element: ");
    scanf("%f", &n);

    enqueue(n);

    printf("Queue elements:\n");

    for(i = front; i <= rear; i++) {
        printf("%.2f\n", queue[i]);
    }

    return 0;
}
```

## Output:
```text
Enter element: 15.5
Element inserted successfully
Queue elements:
15.50
```

## Result:
Thus, the program to insert elements in a queue using an array is verified successfully.

---

# EXP NO: 15 – C FUNCTION TO DELETE ELEMENTS IN QUEUE USING ARRAY

## Aim:
To create a function in C that deletes an element from a queue implemented using an array.

## Algorithm:
1. Declare a queue array and initialize front and rear to -1.
2. Define the delete function.
3. Check whether the queue is empty.
4. If empty, print "Queue is empty".
5. Otherwise, display the front element.
6. Increment the front pointer by 1.
7. If front becomes greater than rear, reset both front and rear to -1.
8. In the main function, insert some elements into the queue.
9. Call the delete function.
10. Return 0.

## Program:
```c
#include <stdio.h>

int queue[100];
int front = -1, rear = -1;

void delete() {
    if(front == -1) {
        printf("Queue is empty\n");
    }
    else {
        printf("Deleted element: %d\n", queue[front]);

        front++;

        if(front > rear) {
            front = -1;
            rear = -1;
        }
    }
}

int main() {
    queue[++rear] = 10;
    front = 0;

    queue[++rear] = 20;
    queue[++rear] = 30;

    printf("Queue before deletion:\n");

    for(int i = front; i <= rear; i++) {
        printf("%d ", queue[i]);
    }

    printf("\n");

    delete();

    printf("Queue after deletion:\n");

    if(front == -1) {
        printf("Queue is empty");
    }
    else {
        for(int i = front; i <= rear; i++) {
            printf("%d ", queue[i]);
        }
    }

    return 0;
}
```

## Output:
```text
Queue before deletion:
10 20 30

Deleted element: 10

Queue after deletion:
20 30
```

## Result:
Thus, the function that deletes an element from a queue implemented using an array is verified successfully.
