
//AIM: Develop a C program to check whether a year is a leap year.
#include <stdio.h>
int main()
{
    int year;
    printf("26P61A05AR\n");
    printf("Enter a year: ");
    scanf("%d", &year);
    if ((year % 400 == 0) || (year % 4 == 0 && year % 100 != 0))
    {
        printf("%d is a leap year.\n", year);
    }
    else
    {
        printf("%d is not a leap year.\n", year);
    }
    return 0;
}
//Output:


//AIM: Develop C program to calculate Simple Interest.
#include <stdio.h>
int main()
{
    float principal, rate, time, simpleInterest;
    printf("26P61A05AR\n");
    printf("Enter Principal amount: ");
    scanf("%f", &principal);
    printf("Enter Rate of interest: ");
    scanf("%f", &rate);
    printf("Enter Time (years): ");
    scanf("%f", &time);
    simpleInterest = (principal * rate * time) / 100;
    printf("Simple Interest = %.2f\n", simpleInterest);
    return 0;
}
//Output:


//AIM: Develop C program on combination of addition and subtraction.
#include <stdio.h>
int main() {
    int a, b, addition, subtraction;
    printf("26P61A05AR\n");
    printf("Enter two numbers: ");
    scanf("%d %d", &a, &b);
    addition = a + b;
    subtraction = a - b;
    printf("Addition = %d\n", addition);
    printf("Subtraction = %d\n", subtraction);
    return 0;
}
//Output:


//AIM: Develop C program on swapping numbers.
#include <stdio.h>
int main() {
    int a, b, swap;
    printf("26P61A05AR\n");
    printf("Enter two numbers: ");
    scanf("%d %d", &a, &b);
    swap = a;
    a = b;
    b = swap;
    printf("After swapping: a = %d, b = %d\n", a, b);
    return 0;
}
//Output:


//AIM: Develop C program to print any value.
#include <stdio.h>
int main() {
    int value;
    printf("26P61A05AR\n");
    printf("Enter any value: ");
    scanf("%d", &value);
    printf("The value is: %d", value);
    return 0;
}
//Output:


//AIM: Develop a C program using switch to check whether a given character is a vowel or consonant.
#include <stdio.h>
int main()
{
    char ch;
    printf("26P61A05AR\n");
    printf("Enter a character: ");
    scanf("%c", &ch);
    switch (ch) {
        case 'a':
        case 'e':
        case 'i':
        case 'o':
        case 'u':
        case 'A':
        case 'E':
        case 'I':
        case 'O':
        case 'U':
            printf("%c is a vowel", ch);
            break;
        default:
            printf("%c is a consonant", ch);
    }
    return 0;
}
//Output:


//AIM: To develop a C program using a while loop to print roll numbers and show that roll number 5 is absent.
#include <stdio.h>
int main()
{
    printf("26P61A05AR\n");
    int roll = 1;
    while (roll <= 10)
    {
        if (roll == 5)
        {
            printf("Roll Number %d is Absent\n", roll);
        }
        else
        {
            printf("Roll Number %d is Present\n", roll);
        }
        roll++;
    }
    return 0;
}
//Output:


//AIM: To develop a C program using a for loop to print numbers from 1 to 5.
#include <stdio.h>
int main()
{
    printf("26P61A05AR\n");
    int i;
    for (i = 1; i <= 5; i++)
    {
        printf("%d\n", i);
    }
    return 0;
}
//Output:


//AIM: To develop a C program using a while loop to check whether a water tank is full.
#include <stdio.h>
int main()
{
    printf("26P61A05AR\n");
    int level = 0;
    while (level < 100)
    {
        level += 20;
        printf("Tank level: %d%%\n", level);
    }
    if (level == 100) {
        printf("Tank is FULL.\n");
    }
    return 0;
}
//Output:


//AIM: Develop C program to calculate the simple interest, compound interest and total amount.
#include <stdio.h>
#include <math.h>
int main()
{
    float principal, rate, time;
    float simpleInterest, compoundInterest;
    float simpleAmount, compoundAmount;
    printf("26P61A05AR\n");
    printf("Enter Principal amount: ");
    scanf("%f", &principal);
    printf("Enter Rate of interest: ");
    scanf("%f", &rate);
    printf("Enter Time in years: ");
    scanf("%f", &time);
    // Simple Interest
    simpleInterest = (principal * rate * time) / 100;
    simpleAmount = principal + simpleInterest;
    // Compound Interest
    compoundAmount = principal * pow((1 + rate / 100), time);
    compoundInterest = compoundAmount - principal;
    printf("\nSimple Interest = %.2f", simpleInterest);
    printf("\nSimple Total Amount = %.2f", simpleAmount);
    printf("\nCompound Interest = %.2f", compoundInterest);
    printf("\nCompound Total Amount = %.2f", compoundAmount);
    return 0;
}
//Output:


//AIM: Develop C program to check the number is positive or negative number.
#include <stdio.h>
int main()
{
    int n;
    printf("26P61A05AR\nEnter a number: ");
    scanf("%d", &n);
    if (n > 0)
        printf("Positive\n");
    else if (n < 0)
        printf("Negative\n");
    else
        printf("Zero\n");
    return 0;
}
//Output:


//AIM: Develop C program to find the largest number.
#include <stdio.h>
int main()
{
    int a, b;
    printf("26P61A05AR\nEnter two numbers: ");
    scanf("%d%d", &a, &b);
    if (a > b)
        printf("%d is larger\n", a);
    else if (b > a)
        printf("%d is larger\n", b);
    else
        printf("Both numbers are equal\n");
    return 0;
}
//Output:


//AIM: Demonstrating the nested-if (largest of three numbers).
#include <stdio.h>
int main()
{
    int a, b, c;
    printf("26P61A05AR\nEnter three numbers: ");
    scanf("%d%d%d", &a, &b, &c);
    if (a >= b && a >= c)
        printf("Largest = %d\n", a);
    else if (b >= a && b >= c)
        printf("Largest = %d\n", b);
    else
        printf("Largest = %d\n", c);
    return 0;
}
//Output:


//AIM: Demonstrating the else-if ladder (grading by marks).
#include <stdio.h>
int main()
{
    int marks;
    printf("26P61A05AR\nEnter marks (0-100): ");
    scanf("%d", &marks);
    if (marks < 0 || marks > 100)
        printf("Invalid marks\n");
    else if (marks >= 90)
        printf("Grade A\n");
    else if (marks >= 75)
        printf("Grade B\n");
    else if (marks >= 60)
        printf("Grade C\n");
    else if (marks >= 40)
        printf("Grade D\n");
    else
        printf("Fail\n");
    return 0;
}
//Output:


//AIM: To print the first n natural numbers using for loop.
#include <stdio.h>
int main()
{
    int n, i;
    printf("26P61A05AR\nEnter n: ");
    scanf("%d", &n);
    for (i = 1; i <= n; i++)
        printf("%d ", i);
    printf("\n");
    return 0;
}
//Output:


//AIM: To print a multiplication table of a given number.
#include <stdio.h>
int main()
{
    int n, i;
    printf("26P61A05AR\nEnter a number: ");
    scanf("%d", &n);
    for (i = 1; i <= 10; i++)
        printf("%d x %d = %d\n", n, i, n * i);
    return 0;
}
//Output:


//AIM: Develop a C program to check whether a given number is a prime number or not.
#include <stdio.h>
int main()
{
    int n, i, count = 0;
    printf("26P61A05AR\nEnter a number: ");
    scanf("%d", &n);
    for (i = 1; i <= n; i++)
    {
        if (n % i == 0)
        {
            count++;
        }
    }
    if (count == 2)
    {
        printf("%d is a Prime number", n);
    }
    else
    {
        printf("%d is Not a Prime number", n);
    }
    return 0;
}
//Output:


//AIM: Develop a C program to demonstrate goto.
#include <stdio.h>
int main()
{
    int n;
    printf("26P61A05AR\nEnter a number: ");
    scanf("%d", &n);
    if (n < 0)
        goto negative;
    printf("The number is positive");
    goto end;
negative:
    printf("The number is negative");
end:
    return 0;
}
//Output:


//AIM: Develop a C program to demonstrate continue.
#include <stdio.h>
int main()
{
    int i;
    printf("26P61A05AR\n");
    for (i = 1; i <= 10; i++)
    {
        if (i == 5)
        {
            continue;
        }
        printf("%d\n", i);
    }
    return 0;
}
//Output:


//AIM: Develop a C program to demonstrate do while loop.
#include <stdio.h>
int main()
{
    int i = 1;
    printf("26P61A05AR\n");
    do
    {
        printf("%d\n", i);
        i++;
    } while (i <= 10);
    return 0;
}
//Output:


//AIM: Develop a C program to find the sum of the individual digits of a number and check whether the given number is a palindrome or not.
#include <stdio.h>
int main()
{
    int n, temp, rem, sum = 0, rev = 0;
    printf("26P61A05AR\nEnter a number: ");
    scanf("%d", &n);
    temp = n;
    while (n > 0)
    {
        rem = n % 10;
        sum = sum + rem;
        rev = rev * 10 + rem;
        n = n / 10;
    }
    printf("Sum of individual digits = %d\n", sum);
    if (temp == rev)
    {
        printf("%d is a Palindrome", temp);
    }
    else
    {
        printf("%d is Not a Palindrome", temp);
    }
    return 0;
}
//Output:


//AIM: Develop a C program to find factorial of a given number.
#include <stdio.h>
int main()
{
    int n, i;
    long long fact = 1;
    printf("26P61A05AR\nEnter a number: ");
    scanf("%d", &n);
    for (i = 1; i <= n; i++)
    {
        fact = fact * i;
    }
    printf("Factorial of %d = %lld", n, fact);
    return 0;
}
//Output:


//AIM: To develop a C program to find the factorial of a given positive integer using recursion.
#include <stdio.h>
int factorial(int n)
{
    if (n == 0 || n == 1)
    {
        return 1;
    }
    else
    {
        return n * factorial(n - 1);
    }
}
int main()
{
    int n, result;
    printf("26P61A05AR\nEnter a positive integer: ");
    scanf("%d", &n);
    result = factorial(n);
    printf("Factorial of %d = %d", n, result);
    return 0;
}
//Output:


//AIM: To develop a C program to change temperature from Celsius to Fahrenheit.
#include <stdio.h>
int main()
{
    float celsius, fahrenheit;
    printf("26P61A05AR\nEnter temperature in Celsius: ");
    scanf("%f", &celsius);
    fahrenheit = (celsius * 9 / 5) + 32;
    printf("Temperature in Fahrenheit = %.2f", fahrenheit);
    return 0;
}
//Output:


//AIM: Develop a C program to find the sum of elements in a one-dimensional array.
#include <stdio.h>
int main()
{
    int a[5], i, sum = 0;
    printf("26P61A05AR\nEnter 5 elements:\n");
    for (i = 0; i < 5; i++)
    {
        scanf("%d", &a[i]);
    }
    for (i = 0; i < 5; i++)
    {
        sum = sum + a[i];
    }
    printf("Sum of array elements = %d", sum);
    return 0;
}
//Output:


//AIM: To develop a C program to perform addition of two matrices using a two-dimensional array.
#include <stdio.h>
int main() {
    int a[2][2], b[2][2], c[2][2];
    int i, j;
    printf("26P61A05AR\nEnter first matrix elements:\n");
    for (i = 0; i < 2; i++)
    {
        for (j = 0; j < 2; j++)
        {
            scanf("%d", &a[i][j]);
        }
    }
    printf("Enter second matrix elements:\n");
    for (i = 0; i < 2; i++)
    {
        for (j = 0; j < 2; j++)
        {
            scanf("%d", &b[i][j]);
        }
    }
    for (i = 0; i < 2; i++)
    {
        for (j = 0; j < 2; j++)
        {
            c[i][j] = a[i][j] + b[i][j];
        }
    }
    printf("Addition of two matrices:\n");
    for (i = 0; i < 2; i++)
    {
        for (j = 0; j < 2; j++)
        {
            printf("%d ", c[i][j]);
        }
        printf("\n");
    }
    return 0;
}
//Output:


//AIM: To simulate a countdown timer and to use the keyword return.
#include <stdio.h>
void Countdown(int n)
{
    if (n <= 0)
    {
        printf("Invalid input for time");
        return;
    }
    else
    {
        for (int i = 1; i <= n; i++)
        {
            printf("%d \n", i);
        }
        printf("Time's Up!!!");
    }
}
int main()
{
    int p;
    printf("26P61A05AR\n");
    printf(" Enter a number:");
    scanf("%d", &p);
    Countdown(p);
    return 0;
}
//Output:


//AIM: To determine whether any given number is palindrome or not.
#include <stdio.h>
int main() {
    int n, rev = 0, pal, r;
    printf("26P61A05AR\n");
before:
    printf("\n Enter n ");
    scanf("%d", &n);
    pal = n;
    if (n >= 0 && n <= 9) {
        printf(" Please enter valid input");
        goto before;
    }
    else {
        while (n != 0)
        {
            r = n % 10;
            rev = rev * 10 + r;
            n = n / 10;
        }
    }
    if (pal == rev)
        printf("%d is Palindrome number", pal);
    else
        printf("%d is not a palindrome number", pal);
    return 0;
}
//Output:


//AIM: To determine ON and OFF switch in semiconductors and to use return 0; return 1;.
#include <stdio.h>
int ExtVol(int v, int p)
{
    if (v > p)
    {
        return 1;
    }
    else {
        return 0;
    }
}
int main()
{
    int volt, potent, output;
    printf("26P61A05AR\n");
    printf("Set the potential barrier:\n");
    scanf("%d", &potent);
    printf("To overcome this barrier set External Voltage:\n");
    scanf("%d", &volt);
    output = ExtVol(volt, potent);
    if (output == 1) {
        printf(" Current is flowing, Bulb ON");
    }
    else {
        printf("Current is blocked, Bulb OFF");
    }
    return 0;
}
//Output:


//AIM: To find the largest among 4 numbers.
#include <stdio.h>
int main()
{
    int a, b, c, d;
    printf("26P61A05AR\n");
    printf("Enter four numbers:");
    scanf("%d %d %d %d", &a, &b, &c, &d);
    if ((a > b && a > c) && a > d)
    {
        printf("%d is largest", a);
    }
    else if ((b > a && b > c) && b > d)
    {
        printf("%d is largest", b);
    }
    else if ((c > a && c > b) && c > d)
    {
        printf("%d is largest", c);
    }
    else {
        printf("%d is largest", d);
    }
    return 0;
}
//Output:


//AIM: To write a program using the concepts of the increment operator.
#include <stdio.h>
int main()
{
    int a, y;
    printf("26P61A05AR\n");
    printf("Enter a value:");
    scanf("%d", &a);
    printf(" Initial value=%d\n", a);
    y = a++;
    printf("After y=a++ y=%d a=%d\n", y, a); // y=a; a=a+1
    a = 10;
    y = ++a; // resetting the value of a
    printf("after y=++a y=%d a=%d\n", y, a); // a=a+1; y=a
    return 0;
}
//Output:


//AIM: To determine whether a given number is even or odd using the TERNARY (conditional) operator.
#include <stdio.h>
int main()
{
    int num;
    printf("26P61A05AR\n");
    printf("Enter a number:\n");
    scanf("%d", &num);
    (num % 2 != 0) ? printf("%d is Odd", num) : printf("%d is Even", num);
    return 0;
}
//Output:


//AIM: To demonstrate call by value, showing actual and formal parameters.
#include <stdio.h>
void change(int x) // formal parameter
{
    x = 100; // local variable
    printf("Inside function: x = %d\n", x);
}
int main(void)
{
    int a = 10; // local variable
    change(a);
    printf("26P61A05AR\n");
    printf("Inside main: a = %d\n", a); // actual parameter, calling the function
    return 0;
}
//Output:


//AIM: To use assignment (shorthand) operators: product of a given number and the next 9 consecutive numbers.
#include <stdio.h>
int main()
{
    int n, p = 1;
    printf("26P61A05AR\n");
    printf(" Enter a number:\n");
    scanf("%d", &n);
    for (int i = n; i < n + 10; i++)
        p *= i; /* product of 10 consecutive numbers starting from n */
    printf("Product of 10 consecutive numbers starting from selected number = %d", p);
    return 0;
}
//Output:


//AIM: To use the concept of multidimensional arrays.
#include <stdio.h>
int main()
{
    int a[3][4] = {{1, 2, 3, 4}, {5, 6, 7, 8}, {9, 10, 11, 12}};
    int i, j, sum = 0;
    printf("26P61A05AR\n");
    // calculating sum and displaying all elements
    for (i = 0; i < 3; i++)
    {
        for (j = 0; j < 4; j++)
        {
            printf("%d\t", a[i][j]);
            sum = sum + a[i][j];
        }
    }
    printf("\nSum of all elements in array=%d", sum);
    return 0;
}
//Output:


//AIM: To develop a C program to demonstrate the Fibonacci series.
#include <stdio.h>
int main()
{
    int n, f1, f2, f3;
    printf("enter a number 26P61A05AR:");
    scanf("%d", &n);
    f1 = 0;
    f2 = 1;
    printf("%d\t%d\t", f1, f2);
    f3 = f1 + f2;
    while (f3 <= n)
    {
        printf("%d\t", f3);
        f1 = f2;
        f2 = f3;
        f3 = f1 + f2;
    }
    return 0;
}
//Output:


//AIM: Write a C program to display welcome to C.
#include <stdio.h>
int main()
{
    printf("26P61A05AR welcome to c");
    return 0;
}
//Output:


//AIM: Write a C program using binary expression.
#include <stdio.h>
int main()
{
    int a, b;
    printf("26P61A05AR\nenter two numbers:");
    scanf("%d%d", &a, &b);
    if (a == b)
        printf("a is equal to b");
    else
        printf("a is not equal to b");
    return 0;
}
//Output:


//AIM: To find maximum and minimum of three numbers.
#include <stdio.h>
int main()
{
    int a, b, c, max, min;
    printf("26P61A05AR\nenter three values: ");
    scanf("%d%d%d", &a, &b, &c);
    if (a >= b && a >= c)
        max = a;
    else if (b >= a && b >= c)
        max = b;
    else
        max = c;
    if (a <= b && a <= c)
        min = a;
    else if (b <= a && b <= c)
        min = b;
    else
        min = c;
    printf("\nmaximum number=%d", max);
    printf("\nminimum number=%d", min);
    return 0;
}
//Output:


//AIM: To perform arithmetic operations using switch case.
#include <stdio.h>
int main()
{
    int a, b;
    char choice;
    printf("26P61A05AR\nenter first number:");
    scanf("%d", &a);
    printf("enter second number:");
    scanf("%d", &b);
    printf("enter operator(+,-,*):");
    scanf(" %c", &choice);
    switch (choice)
    {
        case '+': printf("addition = %d", a + b); break;
        case '-': printf("subtraction = %d", a - b); break;
        case '*': printf("multiplication = %d", a * b); break;
        default: printf("invalid operator");
    }
    return 0;
}
//Output:


//AIM: Write a C program using nested if condition.
#include <stdio.h>
int main()
{
    int age, hasdegree;
    printf("26P61A05AR\nplease enter your age: ");
    scanf("%d", &age);
    printf("enter the number of degrees you have:");
    scanf("%d", &hasdegree);
    if (age >= 18)
    {
        printf("age criteria passed\n");
        if (hasdegree >= 1)
            printf("you are selected for the job\n");
        else
            printf("you must have a degree to be selected\n");
    }
    else
        printf("age criteria failed\n");
    return 0;
}
//Output:


//AIM: Write a C program to perform all arithmetic operations.
#include <stdio.h>
int main()
{
    int a, b;
    int sum, sub, mul, mod;
    float div;
    printf("26P61A05AR\nenter the values for a and b:\n");
    scanf("%d %d", &a, &b);
    sum = a + b;
    sub = a - b;
    mul = a * b;
    mod = a % b;
    div = (float)a / b;
    printf("addition=%d\n", sum);
    printf("subtraction=%d\n", sub);
    printf("multiplication=%d\n", mul);
    printf("modulus=%d\n", mod);
    printf("division=%.2f\n", div);
    return 0;
}
//Output:


//AIM: Write a C program using logical binary expressions.
#include <stdio.h>
int main()
{
    int a, b;
    printf("26P61A05AR\nenter a value of a(0 or 1):");
    scanf("%d", &a);
    printf("enter a value of b(0 or 1):");
    scanf("%d", &b);
    printf("a&&b=%d\n", a && b);
    printf("a||b=%d\n", a || b);
    return 0;
}
//Output:


//AIM: Write a C program for ordering food using do-while loop.
#include <stdio.h>
int main()
{
    int choice;
    printf("26P61A05AR");
    do
    {
        printf("\n1.pizza");
        printf("\n2.burger");
        printf("\n3.exit");
        printf("\nEnter a choice: ");
        scanf("%d", &choice);
    } while (choice != 3);
    printf("thank you");
    return 0;
}
//Output:


//AIM: Write a program that declares class awarded for a given percentage of marks (<40%=failed, 40% to <60%=second class, 60% to <70%=first class, >=70%=distinction).
#include <stdio.h>
int main()
{
    float percentage;
    printf("26P61A05AR enter the percentage:\n");
    scanf("%f", &percentage);
    if (percentage < 40)
        printf("failed\n");
    else if (percentage < 60)
        printf("second class\n");
    else if (percentage < 70)
        printf("first class\n");
    else
        printf("distinction\n");
    return 0;
}
//Output:


//AIM: Write a program using function without parameters and no return value.
#include <stdio.h>
void add(void); // function declaration
int main(void)
{
    add(); // function calling statement
    return 0;
}
void add(void) // called function
{
    int a, b, sum;
    printf("26P61A05AR enter a and b values:");
    scanf("%d %d", &a, &b);
    sum = a + b;
    printf("the sum is %d\n", sum);
}
//Output:


//AIM: Write a program with parameters without return value.
#include <stdio.h>
void add(int m, int n); // function declaration
int main(void)
{
    int m, n;
    printf("26P61A05AR enter values for m and n:");
    scanf("%d %d", &m, &n);
    add(m, n); // function call
    return 0;
}
void add(int a, int b) // called function
{
    int sum;
    sum = a + b;
    printf("sum is %d\n", sum);
}
//Output:


//AIM: Write a program using one-dimensional arrays.
#include <stdio.h>
int main()
{
    int a[5] = {10, 20, 30, 40, 50};
    int i;
    printf("26P61A05AR\narray elements are :\n");
    for (i = 0; i < 5; i++)
    {
        printf("%d\n", a[i]);
    }
    return 0;
}
//Output:


//AIM: Write a program for local and global variable.
#include <stdio.h>
int a = 10;
int main()
{
    int a = 5;
    printf("26P61A05AR the value of a is %d", a);
    return 0;
}
//Output:


//AIM: Write a C program to find the largest element in an array.
#include <stdio.h>
int main()
{
    int i, n, a[10], big;
    printf("26P61A05AR\nenter number of array elements\n");
    scanf("%d", &n);
    printf("enter array elements\n");
    for (i = 0; i < n; i++)
    {
        scanf("%d", &a[i]);
    }
    big = a[0];
    for (i = 0; i < n; i++)
    {
        if (a[i] > big)
            big = a[i];
    }
    printf("the biggest element in an array is %d\n", big);
    return 0;
}
//Output:


//AIM: Write a program to display right-angled star triangle pattern.
#include <stdio.h>
int main()
{
    int i, j;
    printf("26P61A05AR\n");
    for (i = 1; i <= 5; i++)
    {
        for (j = 1; j <= i; j++)
        {
            printf("*");
        }
        printf("\n");
    }
    return 0;
}
//Output:


//AIM: Write a program to display pattern with numbers.
#include <stdio.h>
int main()
{
    int i, j;
    printf("26P61A05AR\n");
    for (i = 1; i <= 5; i++)
    {
        for (j = 1; j <= i; j++)
        {
            printf("%d", i);
        }
        printf("\n");
    }
    return 0;
}
//Output:


//AIM: Write a program to display inverted star triangle pattern.
#include <stdio.h>
int main()
{
    int i, j;
    printf("26P61A05AR\n");
    for (i = 1; i <= 5; i++)
    {
        for (j = 5; j >= i; j--)
        {
            printf("*");
        }
        printf("\n");
    }
    return 0;
}
//Output:


//AIM: Write a program using pointers.
#include <stdio.h>
int main()
{
    int i = 10;
    int *ptr;
    ptr = &i;
    printf("26P61A05AR %d\n", i);
    printf("%p\n", ptr);
    printf("%p\n", &ptr);
    printf("%p\n", *(&ptr));
    return 0;
}
//Output:


//AIM: Write a program to understand the concept of pointers and variable addresses.
#include <stdio.h>
int main()
{
    int i = 100;
    int *ptr;
    ptr = &i;
    printf("26P61A05AR %d\n", i);
    printf("%p\n", ptr);
    printf("%p\n", &i);
    printf("%p\n", &ptr);
    printf("%p\n", *(&ptr));
    return 0;
}
//Output:


//AIM: Write a C program to find the roots of a quadratic equation.
#include <stdio.h>
#include <math.h>
int main()
{
    float a, b, c;
    float root1, root2, discriminant, realpart, imaginarypart;
    printf("26P61A05AR enter values of a,b and c:");
    scanf("%f %f %f", &a, &b, &c);
    discriminant = b * b - 4 * a * c;
    if (a == 0)
        printf("invalid quadratic equation");
    else
    {
        if (discriminant > 0)
        {
            root1 = (-b + sqrt(discriminant)) / (2 * a);
            root2 = (-b - sqrt(discriminant)) / (2 * a);
            printf("two distinct real roots are :\n");
            printf("root1=%.2f\n", root1);
            printf("root2=%.2f\n", root2);
        }
        else if (discriminant == 0)
        {
            root1 = -b / (2 * a);
            printf("two equal real roots are:\n");
            printf("root1=root2=%.2f\n", root1);
        }
        else
        {
            realpart = -b / (2 * a);
            imaginarypart = sqrt(-discriminant) / (2 * a);
            printf("complex roots are:\n");
            printf("root1=%.2f+%.2fi\n", realpart, imaginarypart);
            printf("root2=%.2f-%.2fi\n", realpart, imaginarypart);
        }
    }
    return 0;
}
//Output:


//AIM: Write a C program to display array elements in reverse order using pointers.
#include <stdio.h>
int main()
{
    int a[5], i;
    int *p;
    printf("26P61A05AR enter 5 array elements :\n");
    for (i = 0; i < 5; i++)
    {
        scanf("%d", &a[i]);
    }
    p = &a[4];
    printf("array elements in reverse order :\n");
    for (i = 4; i >= 0; i--)
    {
        printf("%d\t", *p);
        p--;
    }
    return 0;
}
//Output:


//AIM: Write a program to perform multiplication of two matrices.
#include <stdio.h>
int main()
{
    int a[5][5], b[5][5], c[5][5];
    int i, j, k;
    int arows, acolumns, brows, bcolumns;
    int sum = 0;
    printf("26P61A05AR\nenter the rows and columns of the matrix a:");
    scanf("%d %d", &arows, &acolumns);
    printf("enter the elements of matrix a:\n");
    for (i = 0; i < arows; i++)
        for (j = 0; j < acolumns; j++)
            scanf("%d", &a[i][j]);
    printf("enter the rows and columns of matrix b :\n");
    scanf("%d %d", &brows, &bcolumns);
    if (brows != acolumns)
        printf("we cannot multiply the matrices a and b");
    else
    {
        printf("enter the elements of matrix b :\n");
        for (i = 0; i < brows; i++)
            for (j = 0; j < bcolumns; j++)
                scanf("%d", &b[i][j]);
        for (i = 0; i < arows; i++)
        {
            for (j = 0; j < bcolumns; j++)
            {
                for (k = 0; k < brows; k++)
                    sum += a[i][k] * b[k][j];
                c[i][j] = sum;
                sum = 0;
            }
        }
        printf("resultant matrix:\n");
        for (i = 0; i < arows; i++)
        {
            for (j = 0; j < bcolumns; j++)
                printf("%d\t", c[i][j]);
            printf("\n");
        }
    }
    return 0;
}
//Output:


//AIM: Write a C program using strings to print characters individually.
#include <stdio.h>
int main()
{
    char name[10] = "SOWMYA";
    printf("26P61A05AR\n");
    printf("%c\n", name[0]);
    printf("%c\n", name[1]);
    printf("%c\n", name[2]);
    printf("%c\n", name[3]);
    printf("%c\n", name[4]);
    printf("%c\n", name[5]);
    return 0;
}
//Output:


//AIM: Write a C program using strings with a for loop.
#include <stdio.h>
int main()
{
    char name[7] = "SOWMYA";
    int i;
    printf("26P61A05AR\n");
    for (i = 0; i < 6; i++)
        printf("%c\n", name[i]);
    return 0;
}
//Output:


//AIM: Write a C program to print a string using %s format specifier.
#include <stdio.h>
int main()
{
    char name[7] = "SOWMYA";
    printf("26P61A05AR\n");
    printf("%s\n", name);
    return 0;
}
//Output:


//AIM: Write a program to read a string using fgets().
#include <stdio.h>
int main()
{
    char name[50];
    printf("26P61A05AR enter your full name :");
    fgets(name, sizeof(name), stdin);
    printf("your name is : %s", name);
    return 0;
}
//Output:


//AIM: Write a program to display number of vowels, consonants and numbers in a given string.
#include <stdio.h>
int main()
{
    char str[100];
    int i, vowels = 0, consonants = 0, num = 0;
    printf("26P61A05AR\nenter a string:");
    fgets(str, sizeof(str), stdin);
    for (i = 0; str[i] != '\0'; i++)
    {
        if (str[i]=='a'||str[i]=='e'||str[i]=='i'||str[i]=='o'||str[i]=='u'||
            str[i]=='A'||str[i]=='E'||str[i]=='I'||str[i]=='O'||str[i]=='U')
            vowels++;
        else if ((str[i] >= 'a' && str[i] <= 'z') || (str[i] >= 'A' && str[i] <= 'Z'))
            consonants++;
        else if (str[i] >= '0' && str[i] <= '9')
            num++;
    }
    printf("vowels=%d\n", vowels);
    printf("consonants = %d\n", consonants);
    printf("num=%d\n", num);
    return 0;
}
//Output:


//AIM: Write a program to check whether a given string is palindrome or not.
#include <stdio.h>
#include <string.h>
int palindrome(char str[])
{
    int i, len;
    len = strlen(str);
    for (i = 0; i < len / 2; i++)
    {
        if (str[i] != str[len - i - 1])
            return 0;
    }
    return 1;
}
int main()
{
    char str[100];
    printf("26P61A05AR\nEnter a string: ");
    scanf("%99s", str);
    if (palindrome(str))
        printf("%s is a Palindrome", str);
    else
        printf("%s is not a Palindrome", str);
    return 0;
}
//Output:


//AIM: Write a program to insert a substring into a main string at a given position.
#include <stdio.h>
#include <string.h>
void insert(char str[], char sub[], int pos)
{
    int len1 = strlen(str), len2 = strlen(sub);
    for (int i = len1; i >= pos; i--)
        str[i + len2] = str[i];
    for (int i = 0; i < len2; i++)
        str[pos + i] = sub[i];
}
int main()
{
    char str[100], sub[50];
    int pos;
    printf("26P61A05AR\nEnter main string: ");
    scanf("%49s", str);
    printf("Enter substring: ");
    scanf("%49s", sub);
    printf("Enter position: ");
    scanf("%d", &pos);
    if (pos < 0 || pos > strlen(str) || strlen(str) + strlen(sub) >= 100)
    {
        printf("Invalid position");
        return 0;
    }
    insert(str, sub, pos);
    printf("String after insertion: %s", str);
    return 0;
}
//Output:


//AIM: Write a program to delete characters from a given string.
#include <stdio.h>
#include <string.h>
void deleteChars(char str[], int pos, int n)
{
    int i;
    for (i = pos; str[i + n] != '\0'; i++)
        str[i] = str[i + n];
    str[i] = '\0';
}
int main()
{
    char str[100];
    int pos, n, len;
    printf("26P61A05AR\nEnter a string: ");
    scanf("%99s", str);
    printf("Enter position: ");
    scanf("%d", &pos);
    printf("Enter number of characters to delete: ");
    scanf("%d", &n);
    len = strlen(str);
    if (pos < 0 || pos >= len || n < 0 || pos + n > len)
    {
        printf("Invalid position or number of characters");
        return 0;
    }
    deleteChars(str, pos, n);
    printf("String after deletion: %s", str);
    return 0;
}
//Output:


//AIM: Write a program to display the number of lines, words and characters in a text.
#include <stdio.h>
int main()
{
    char text[1000];
    int i, lines = 0, words = 0, characters = 0, inWord = 0;
    printf("26P61A05AR\nEnter text (press Enter to finish):\n");
    fgets(text, sizeof(text), stdin);
    for (i = 0; text[i] != '\0'; i++)
    {
        if (text[i] != '\n')
            characters++;
        if (text[i] == '\n')
            lines++;
        if (text[i] == ' ' || text[i] == '\n' || text[i] == '\t')
            inWord = 0;
        else if (inWord == 0)
        {
            words++;
            inWord = 1;
        }
    }
    if (characters > 0 && text[i - 1] != '\n')
        lines++;
    printf("\nNumber of lines = %d", lines);
    printf("\nNumber of words = %d", words);
    printf("\nNumber of characters = %d", characters);
    return 0;
}
//Output:


//AIM: Write a program to display student details using structure datatype.
#include <stdio.h>
struct student
{
    int rollno;
    char name[30];
    float marks;
};
int main()
{
    struct student s1 = {101, "sowmya", 95.5};
    printf("26P61A05AR\nstudent details\n");
    printf("roll number = %d\n", s1.rollno);
    printf("name = %s\n", s1.name);
    printf("marks = %.2f\n", s1.marks);
    return 0;
}
//Output:


//AIM: Write a program to find the length of a string using strlen().
#include <stdio.h>
#include <string.h>
int main()
{
    char gmail[] = "26P61A05AR@vbithyd.ac.in";
    printf("string:%s\n", gmail);
    printf("string length:%lu\n", strlen(gmail));
    return 0;
}
//Output:


//AIM: Write a program to copy a string into another string using strcpy().
#include <stdio.h>
#include <string.h>
int main()
{
    char original[100] = "examination";
    char copied[25];
    strcpy(copied, original);
    printf("26P61A05AR\ncopied string : %s\n", copied);
    return 0;
}
//Output:


//AIM: Write a program to combine two strings using strcat().
#include <stdio.h>
#include <string.h>
int main()
{
    char first[100] = "programming for";
    char second[50] = " problem solving";
    strcat(first, second);
    printf("26P61A05AR\ncombined string: %s\n", first);
    return 0;
}
//Output:


//AIM: Write a program to compare two strings using strcmp().
#include <stdio.h>
#include <string.h>
int main()
{
    char a[100], b[100];
    int result;
    printf("26P61A05AR\nenter first string :");
    scanf("%s", a);
    printf("enter second string :");
    scanf("%s", b);
    result = strcmp(a, b);
    if (result == 0)
        printf("the two strings are equal\n");
    else
        printf("the strings are not equal\n");
    return 0;
}
//Output:


//AIM: Write a program to sort elements using bubble sort.
#include <stdio.h>
int main()
{
    int a[100], n, i, j, temp;
    printf("26P61A05AR\nEnter number of elements: ");
    scanf("%d", &n);
    printf("Enter elements:\n");
    for (i = 0; i < n; i++)
        scanf("%d", &a[i]);
    for (i = 0; i < n - 1; i++)
    {
        for (j = 0; j < n - i - 1; j++)
        {
            if (a[j] > a[j + 1])
            {
                temp = a[j];
                a[j] = a[j + 1];
                a[j + 1] = temp;
            }
        }
    }
    printf("Sorted array:\n");
    for (i = 0; i < n; i++)
        printf("%d ", a[i]);
    return 0;
}
//Output:


//AIM: Write a program to sort elements using insertion sort.
#include <stdio.h>
int main()
{
    int a[100], n, i, j, key;
    printf("26P61A05AR\nEnter number of elements: ");
    scanf("%d", &n);
    printf("Enter elements:\n");
    for (i = 0; i < n; i++)
        scanf("%d", &a[i]);
    for (i = 1; i < n; i++)
    {
        key = a[i];
        j = i - 1;
        while (j >= 0 && a[j] > key)
        {
            a[j + 1] = a[j];
            j--;
        }
        a[j + 1] = key;
    }
    printf("Sorted array:\n");
    for (i = 0; i < n; i++)
        printf("%d ", a[i]);
    return 0;
}
//Output:


//AIM: Write a program to sort elements using selection sort.
#include <stdio.h>
int main()
{
    int a[100], n, i, j, min, temp;
    printf("26P61A05AR\nEnter number of elements: ");
    scanf("%d", &n);
    printf("Enter elements:\n");
    for (i = 0; i < n; i++)
        scanf("%d", &a[i]);
    for (i = 0; i < n - 1; i++)
    {
        min = i;
        for (j = i + 1; j < n; j++)
        {
            if (a[j] < a[min])
                min = j;
        }
        temp = a[i];
        a[i] = a[min];
        a[min] = temp;
    }
    printf("Sorted elements:\n");
    for (i = 0; i < n; i++)
        printf("%d ", a[i]);
    return 0;
}
//Output:


//AIM: Write a program to find an element using linear search.
#include <stdio.h>
int main()
{
    int a[100], n, key, i, found = 0;
    printf("26P61A05AR\nEnter the number of elements: ");
    scanf("%d", &n);
    printf("Enter the array elements: ");
    for (i = 0; i < n; i++)
        scanf("%d", &a[i]);
    printf("Enter the element to search: ");
    scanf("%d", &key);
    for (i = 0; i < n; i++)
    {
        if (a[i] == key)
        {
            printf("Element found at position %d", i + 1);
            found = 1;
            break;
        }
    }
    if (found == 0)
        printf("Element not found");
    return 0;
}
//Output:


//AIM: Write a program to find the position of an element using binary search.
#include <stdio.h>
int main()
{
    int a[100], n, key, i;
    int low, high, mid, found = 0;
    printf("26P61A05AR\nEnter the number of elements: ");
    scanf("%d", &n);
    printf("Enter the array elements in ascending order: ");
    for (i = 0; i < n; i++)
        scanf("%d", &a[i]);
    printf("Enter the element to search: ");
    scanf("%d", &key);
    low = 0;
    high = n - 1;
    while (low <= high)
    {
        mid = (low + high) / 2;
        if (a[mid] == key)
        {
            printf("Element found at position %d", mid + 1);
            found = 1;
            break;
        }
        else if (key > a[mid])
            low = mid + 1;
        else
            high = mid - 1;
    }
    if (found == 0)
        printf("Element not found");
    return 0;
}
//Output:



