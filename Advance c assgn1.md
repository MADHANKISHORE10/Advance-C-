**Assignment 1:                                                                                     MADHAN KISHORE R**



1\.

\#include <stdio.h>

\#include <string.h>

\#define MAX\_DAYS 7

\#define MAX\_TASKS 3

\#define TASK\_LENGTH 50

// Structure for one day

struct Day

{

&#x20;   char dayName\[20];

&#x20;   char tasks\[MAX\_TASKS]\[TASK\_LENGTH];

&#x20;   int taskCount;

};

int main()

{

&#x20;   struct Day week\[MAX\_DAYS] = {

&#x20;       {"Monday", {}, 0},

&#x20;       {"Tuesday", {}, 0},

&#x20;       {"Wednesday", {}, 0},

&#x20;       {"Thursday", {}, 0},

&#x20;       {"Friday", {}, 0},

&#x20;       {"Saturday", {}, 0},

&#x20;       {"Sunday", {}, 0}

&#x20;   };

&#x20;   int dayChoice, numTasks, i, j;

&#x20;   // Input tasks for each day

&#x20;   for(i = 0; i < MAX\_DAYS; i++)

&#x20;   {

&#x20;       printf("\\nEnter number of tasks for %s (Max 3): ",

&#x20;              week\[i].dayName);



&#x20;       scanf("%d", \&numTasks);

&#x20;       // Limit tasks to maximum 3

&#x20;       if(numTasks > MAX\_TASKS)

&#x20;       {

&#x20;           numTasks = MAX\_TASKS;

&#x20;       }

&#x20;       week\[i].taskCount = numTasks;

&#x20;       getchar(); // Clear newline from buffer

&#x20;       // Input each task

&#x20;       for(j = 0; j < numTasks; j++)

&#x20;       {

&#x20;           printf("Enter task %d: ", j + 1);

&#x20;           fgets(week\[i].tasks\[j], TASK\_LENGTH, stdin);

&#x20;           // Remove newline character

&#x20;           week\[i].tasks\[j]\[strcspn(week\[i].tasks\[j], "\\n")] = '\\0';

&#x20;       }

&#x20;   }

&#x20;   // Display all tasks grouped by day

&#x20;   printf("\\n\\n===== WEEKLY CALENDAR =====\\n");

&#x20;   for(i = 0; i < MAX\_DAYS; i++)

&#x20;   {

&#x20;       printf("\\n%s:\\n", week\[i].dayName);

&#x20;       if(week\[i].taskCount == 0)

&#x20;       {

&#x20;           printf("No tasks\\n");

&#x20;       }

&#x20;       else

&#x20;       {

&#x20;           for(j = 0; j < week\[i].taskCount; j++)

&#x20;           {

&#x20;               printf("%d. %s\\n", j + 1, week\[i].tasks\[j]);

&#x20;           }

&#x20;       }

&#x20;   }

&#x20;   return 0;

}



Example Output:



Enter number of tasks for Monday (Max 3): 2

Enter task 1: Go to gym

Enter task 2: Complete Assignment 1\\



Enter number of tasks for Tuesday (Max 3): 3

Enter task 1: Go to gym

Enter task 2: Covering confluence

Enter task 3: Bike service



Enter number of tasks for Wednesday (Max 3): 2

Enter task 1: Buy grocery

Enter task 2: Washing clothes



Enter number of tasks for Thursday (Max 3): 1

Enter task 1: Work on build server



Enter number of tasks for Friday (Max 3): 1

Enter task 1: go to gym



Enter number of tasks for Saturday (Max 3): 2

Enter task 1: Go to temple

Enter task 2: Buy essentials



Enter number of tasks for Sunday (Max 3): 1

Enter task 1: sleep



2\.

\#include <stdio.h>

\#include <stdlib.h>



void rearrangeEvenOdd(int \*arr, int size)

{

&#x20;   int \*temp = (int \*)malloc(size \* sizeof(int));

&#x20;   if(temp == NULL)

&#x20;   {

&#x20;       printf("Memory allocation failed\\n");

&#x20;       return;

&#x20;   }

&#x20;   int \*ptr = arr;

&#x20;   int \*tempPtr = temp;

&#x20;   int i;

&#x20;   /\* Copy even numbers first \*/

&#x20;   for(i = 0; i < size; i++)

&#x20;   {

&#x20;       if((\*(ptr + i) % 2) == 0)

&#x20;       {

&#x20;           \*tempPtr = \*(ptr + i);

&#x20;           tempPtr++;

&#x20;       }

&#x20;   }

&#x20;   /\* Copy odd numbers next \*/

&#x20;   for(i = 0; i < size; i++)

&#x20;   {

&#x20;       if((\*(ptr + i) % 2) != 0)

&#x20;       {

&#x20;           \*tempPtr = \*(ptr + i);

&#x20;           tempPtr++;

&#x20;       }

&#x20;   }

&#x20;   /\* Copy back to original array \*/

&#x20;   for(i = 0; i < size; i++)

&#x20;   {

&#x20;       \*(arr + i) = \*(temp + i);

&#x20;   }

&#x20;   free(temp);

}



int main()

{

&#x20;   int size;

&#x20;   printf("Enter the size:");

&#x20;   scanf("%d",\&size);

&#x20;   int arr\[size];

&#x20;   for(int i=0;i<size;i++)

&#x20;   {

&#x20;       printf("arr\[%d]:",i);

&#x20;       scanf("%d",\&arr\[i]);

&#x20;   }

&#x20;   rearrangeEvenOdd(arr, size);

&#x20;   printf("Rearranged Array:\\n");

&#x20;   int \*p = arr;

&#x20;   for(int i = 0; i < size; i++)

&#x20;   {

&#x20;       printf("%d ", \*(p + i));

&#x20;   }

&#x20;   return 0;

}



Example Output:



Enter the size:8

arr\[0]:3

arr\[1]:2

arr\[2]:6

arr\[3]:4

arr\[4]:0

arr\[5]:7

arr\[6]:5

arr\[7]:8

Rearranged Array:

2 6 4 0 8 3 7 5 



3\.

\#include <stdio.h>



int searchMatrix(int n, int matrix\[n]\[n], int key)

{

&#x20;   int row = 0;

&#x20;   int col = n - 1;

&#x20;   while(row < n \&\& col >= 0)

&#x20;   {

&#x20;       if(matrix\[row]\[col] == key)

&#x20;       {

&#x20;           return 1;

&#x20;       }

&#x20;       else if(matrix\[row]\[col] > key)

&#x20;       {

&#x20;           col--;

&#x20;       }

&#x20;       else

&#x20;       {

&#x20;           row++;

&#x20;       }

&#x20;   }

&#x20;   return 0;

}



int main()

{

&#x20;   int matrix\[4]\[4] =

&#x20;   {

&#x20;       {10, 20, 30, 40},

&#x20;       {15, 25, 35, 45},

&#x20;       {27, 29, 37, 48},

&#x20;       {32, 33, 39, 50}

&#x20;   };

&#x20;   int key;

&#x20;   printf("Enter key to search: ");

&#x20;   scanf("%d", \&key);

&#x20;   if(searchMatrix(4, matrix, key))

&#x20;   {

&#x20;       printf("Key Found\\n");

&#x20;   }

&#x20;   else

&#x20;   {

&#x20;       printf("Key Not Found\\n");

&#x20;   }

&#x20;   return 0;

}



Example Output:

Enter key to search: 32

Key Found



