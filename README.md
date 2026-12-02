# Module-11

# Name: Joshna.M
# Reference Number: 212225230118

# EXP NO: 21 – C Program to Create a Function to Find the Greatest Number
# Aim
To write a C program to create a function to find the greatest number among four integers.

# Algorithm
1. Include the header file stdio.h.
2. Define a function max_of_four() that accepts four integers.
3. Compare the four numbers using if-else statements.
4. Return the greatest number.
5. Declare variables n1, n2, n3, n4, and greater.
6. Read four integers from the user.
7. Call the function and display the greatest number.
8. Stop.
   
# Program
```
#include <stdio.h>
int max_of_four(int a, int b, int c, int d)
{
    int max = a;
    if(b > max)
        max = b;
    if(c > max)
        max = c;
    if(d > max)
        max = d;
    return max;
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
# Output:

<img width="794" height="208" alt="image" src="https://github.com/user-attachments/assets/86af09a2-d8d3-4917-b78c-dc8b7d372fc4" />

# Result
Thus, the program to create a function to find the greatest number is verified successfully.

# EXP NO: 22 – C Program to Print the Maximum Values for AND, OR and XOR Comparisons
#Aim
To write a C program to print the maximum values for AND, OR and XOR comparisons.

# Algorithm
1. Start.
2. Define a function calculate_the_max() with parameters n and k.
3. Declare variables a, o, and x and initialize them to zero.
4. Use nested loops to generate pairs of numbers from 1 to n.
5. Calculate the AND, OR, and XOR values for each pair.
6. Check whether each result is less than k.
7. Update the maximum values.
8. Print the maximum AND, OR, and XOR values.
9. Stop.
    
# Program
```
#include <stdio.h>
void calculate_the_max(int n, int k)
{
    int a = 0, o = 0, x = 0;
    int i, j;
    for(i = 1; i <= n; i++)
    {
        for(j = i + 1; j <= n; j++)
        {
            if((i & j) < k && (i & j) > a)
                a = i & j;
            if((i | j) < k && (i | j) > o)
                o = i | j;
            if((i ^ j) < k && (i ^ j) > x)
                x = i ^ j;
        }
    }
    printf("%d\n", a);
    printf("%d\n", o);
    printf("%d\n", x);
}
int main()
{
    int n, k;
    scanf("%d %d", &n, &k);
    calculate_the_max(n, k);
    return 0;
}
```
# Output

<img width="775" height="264" alt="Screenshot 2026-12-02 081111" src="https://github.com/user-attachments/assets/5b15aabf-ae57-48fd-9c99-fb6bdad610d3" />

# Result
Thus, the program to print the maximum values for AND, OR and XOR comparisons is verified successfully.

# EXP NO: 23 – C Program to Write the Logic for the Requests
# Aim
To write a C program to implement the logic for handling book-related requests on shelves.

# Algorithm
1. Start.
2. Declare variables noshel and noque.
3. Read the number of shelves and queries.
4. Declare a 2D array to store the books and an array to store the number of books on each shelf.
5. Initialize the number of books on every shelf to zero.
6. Read and process each query:
   - Query type 1: Add a book to a particular shelf.
   - Query type 2: Display the number of pages of a particular book.
   - Query type 3: Display the number of books on a particular shelf.
7. Print the required results.
8. Stop.
   
# Program
```
#include <stdio.h>
int main()
{
    int noshel, noque;
    int shelarr[100][1000] = {0};
    int nobookarr[100] = {0};
    int i, type, x, y, z;

    scanf("%d", &noshel);
    scanf("%d", &noque);

    for(i = 0; i < noque; i++)
    {
        scanf("%d", &type);

        if(type == 1)
        {
            scanf("%d %d %d", &x, &y, &z);

            shelarr[x][nobookarr[x]] = z;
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

    return 0;
}
```
# Output

<img width="826" height="422" alt="image" src="https://github.com/user-attachments/assets/115b2b15-986c-4d0c-aee6-d392ce59969e" />

# Result
Thus, the program to write the logic for the requests is verified successfully.

# EXP NO: 24 – C Program to Print the Sum of the Integers in the Array
# Aim
To write a C program to print the sum of the integers in an array.

# Algorithm
1. Start.
2. Declare an integer variable n.
3. Read the number of elements.
4. Declare an array a of size n.
5. Initialize sum to zero.
6. Use a for loop to read the array elements.
7. Add each element to the sum.
8. Print the final sum.
9. Stop.
    
# Program:
```
#include <stdio.h>

int main()
{
    int n, i, sum = 0;

    scanf("%d", &n);

    int a[n];

    for(i = 0; i < n; i++)
    {
        scanf("%d", &a[i]);
        sum = sum + a[i];
    }

    printf("%d", sum);

    return 0;
}
```
# Output

<img width="778" height="218" alt="image" src="https://github.com/user-attachments/assets/5644e82b-bdb7-45ff-930c-87dbd214acf3" />

# Result
Thus, the program to print the sum of the integers in the array is verified successfully.

# EXP NO: 25 – C Program to Count the Number of Words in a Sentence
# Aim:
To write a C program that counts the number of words in a given sentence.

# Algorithm:
1. Start.
2. Declare a character array str[200].
3. Initialize the word counter count to zero.
4. Read a sentence using fgets().
5. Traverse each character in the sentence.
6. Check whether the current character is not a space and the previous character is a space or the beginning of the sentence.
7. If the condition is true, increment the word count.
8. Print the total number of words.
9. Stop.
    
# Program
```
#include <stdio.h>
#include <ctype.h>

int main()
{
    char str[200];
    int i, count = 0;

    fgets(str, sizeof(str), stdin);

    for(i = 0; str[i] != '\0'; i++)
    {
        if(!isspace((unsigned char)str[i]) &&
           (i == 0 || isspace((unsigned char)str[i-1])))
        {
            count++;
        }
    }

    printf("Number of words = %d", count);

    return 0;
}
```
# Output

<img width="741" height="276" alt="image" src="https://github.com/user-attachments/assets/9c9fa1ce-378f-44c4-8fc7-c3948954d711" />

# Result
Thus, the program that counts the number of words in a given sentence is verified successfully.
