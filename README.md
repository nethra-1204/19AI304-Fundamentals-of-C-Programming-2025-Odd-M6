# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
## 11. Implementation of the concept of pointer to function.
## 12. Implementation of programs using structure and union.
## 13. Implementation of programs for different storage classes.
# Ex.No:26
  Develop a C program using static storage class in function with parameter and without return to display the incremental float values as indicated in the following output.
| Input | Output                                       |
|-------|----------------------------------------------|
| 1     | 101.25&nbsp;&nbsp;201.50&nbsp;&nbsp;301.75&nbsp;&nbsp;402.00&nbsp;&nbsp;502.75 |
# Date : 08/12/2026
# Aim:
To develop a C program using the static storage class in a function with a parameter and without a return value to display the required output.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  a. Declare an integer variable `input` to store the user’s number.  
  b. Inside the function `display(int n)`, declare a static float variable `base` and initialize it to 100.25.
### Step 4:
  Read an integer from the user and store it in `input`.
### Step 5:
  Call the function `display(input)` five times.
### Step 6:
  Inside the `display` function, for each call:  
  a. Calculate the sum of `base` and `n`.  
  b. Display the value.  
  c. Increase the value of `base` by 100.25.
### Step 7:
  Repeat Step 6 for all function calls.
### Step 8:
  Stop
# Program:

#include <stdio.h>

void display(float x)
{
    static float sum = 0.0;

    sum = sum + x;

    printf("%.2f\n", sum);
}

int main()
{
    float num;
    int i, n;

    printf("Enter the number of values: ");
    scanf("%d", &n);

    printf("Enter the float values:\n");

    for (i = 0; i < n; i++)
    {
        scanf("%f", &num);
        display(num);
    }

    return 0;
}

# Output:
<img width="382" height="318" alt="image" src="https://github.com/user-attachments/assets/ea04221a-4da8-40d5-96ba-c24e73324f47" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:27
  Implement a C program to perform arithmetic operations (addition, subtraction, multiplication, division) on two integers using function pointers. The user should input two numbers and select the desired operation from a menu.
# Date : 
# Aim:
  To implement a C program that uses function pointers to perform arithmetic operations (add, subtract, multiply, divide) on two integers based on user choice.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Declare four functions to perform arithmetic operations:  
  - `add(int a, int b)`  
  - `subtract(int a, int b)`  
  - `multiply(int a, int b)`  
  - `divide(int a, int b)`
### Step 4:
  Declare a function pointer `int (*operation)(int, int)` to point to any of the arithmetic functions.
### Step 5:
  Input two integers from the user (`num1` and `num2`).
### Step 6:
  Display a menu for the user to choose an operation:  
  - Add  
  - Subtract  
  - Multiply  
  - Divide
### Step 7:
  Read the user’s choice.
### Step 8:
  Use a switch statement to assign the function pointer `operation` to the appropriate function based on the user’s choice.  
  - **Step 8.1:** If the choice is 4 (divide), check if the second number is zero. If yes, display an error and terminate.  
  - **Step 8.2:** If the choice is invalid, display an error and terminate.
### Step 9:
  Call the function using the function pointer and store the result in a variable `result`.
### Step 10:
  Display the result.
### Step 11:
  Stop
# Program:

#include <stdio.h>

int add(int a, int b)
{
    return a + b;
}

int subtract(int a, int b)
{
    return a - b;
}

int multiply(int a, int b)
{
    return a * b;
}

int divide(int a, int b)
{
    return a / b;
}

int main()
{
    int a, b, choice, result;

    int (*fp)(int, int);

    printf("Enter two integers: ");
    scanf("%d %d", &a, &b);

    printf("\n1. Addition");
    printf("\n2. Subtraction");
    printf("\n3. Multiplication");
    printf("\n4. Division");

    printf("\nEnter your choice: ");
    scanf("%d", &choice);

    switch (choice)
    {
        case 1:
            fp = add;
            break;

        case 2:
            fp = subtract;
            break;

        case 3:
            fp = multiply;
            break;

        case 4:
            if (b == 0)
            {
                printf("Division by zero is not allowed.");
                return 0;
            }
            fp = divide;
            break;

        default:
            printf("Invalid choice!");
            return 0;
    }

    result = fp(a, b);

    printf("Result = %d", result);

    return 0;
}

# Output:
<img width="418" height="197" alt="image" src="https://github.com/user-attachments/assets/8f3b2743-de94-4378-8a84-ac946f1826a7" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.

# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:28
  Develop a C program to store details of n employees (employee number, name, and salary) using structures, and display the employee(s) with the highest salary.
# Date : 
# Aim:
  To develop and implement a C program that uses a structure to store employee details (employee number, name, and salary) and determine the employee(s) with the highest salary.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Define a structure `employee` with the following members:  
  - `eno` (employee number)  
  - `ename` (employee name)  
  - `salary` (employee salary)
### Step 4:
  Declare an array of structures to store details of multiple employees.
### Step 5:
  Input the number of employees, `n`.
### Step 6:
  For each employee (`i = 0` to `n-1`), do the following:  
  - **Step 6.1:** Input employee number.  
  - **Step 6.2:** Input employee name (allow spaces).  
  - **Step 6.3:** Input employee salary.  
  - **Step 6.4 (Optional):** Print the entered details for verification.
### Step 7:
  Initialize a variable `high` with the salary of the first employee.
### Step 8:
  For each employee (`i = 1` to `n-1`), do the following:  
  - **Step 8.1:** Compare employee salary with `high`.  
  - **Step 8.2:** If the salary is greater than `high`, update `high` with this salary.
### Step 9:
  Print the details of employee(s) whose salary matches `high`:  
  - **Step 9.1:** Loop through all employees.  
  - **Step 9.2:** If employee salary equals `high`, print employee number, name, and salary.
### Step 10:
  Stop
# Program:

#include <stdio.h>

struct employee
{
    int empno;
    char name[50];
    float salary;
};

int main()
{
    struct employee emp[100];
    int n, i;
    float max;

    printf("Enter the number of employees: ");
    scanf("%d", &n);

    if (n <= 0 || n > 100)
    {
        printf("Invalid number of employees!");
        return 0;
    }

    for (i = 0; i < n; i++)
    {
        printf("\nEnter details of employee %d:\n", i + 1);

        printf("Employee Number: ");
        scanf("%d", &emp[i].empno);

        printf("Name: ");
        scanf(" %49[^\n]", emp[i].name);

        printf("Salary: ");
        scanf("%f", &emp[i].salary);
    }

    max = emp[0].salary;

    // Find the highest salary
    for (i = 1; i < n; i++)
    {
        if (emp[i].salary > max)
        {
            max = emp[i].salary;
        }
    }

    printf("\nEmployee(s) with highest salary:\n");

    // Display employees with highest salary
    for (i = 0; i < n; i++)
    {
        if (emp[i].salary == max)
        {
            printf("\nEmployee Number: %d", emp[i].empno);
            printf("\nName: %s", emp[i].name);
            printf("\nSalary: %.2f\n", emp[i].salary);
        }
    }

    return 0;
}

# Output:
<img width="498" height="610" alt="image" src="https://github.com/user-attachments/assets/4a7355d7-3ff4-44b9-80f8-aef4dd353138" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:29
  Create the C program to calculate the present age of a person by passing structure as a reference.
# Date : 
# Aim:
  To create a C program that uses a structure to store the current date and birth date, and to calculate the person’s present age in years, months, and days by passing the structure as a reference.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Define a structure named `date` with members to store:  
  - Current date (`c_date`, `c_month`, `c_year`)  
  - Birth date (`b_date`, `b_month`, `b_year`)  
  - Calculated age (`cal_date`, `cal_month`, `cal_year`)
### Step 4:
  Initialize a structure variable with the current date and birth date values.
### Step 5:
  Pass the structure variable to a function `findAge()` by reference.
### Step 6:
  Inside `findAge()`:  
  - a. Declare an integer array `month[]` to store the number of days in each month.  
  - b. If the birth date is greater than the current date:  
     - Add the number of days of the previous month to the current date.  
     - Decrease the current month by 1.  
  - c. If the birth month is greater than the current month:  
     - Decrease the current year by 1.  
     - Add 12 to the current month.  
  - d. Calculate the age in days, months, and years by subtracting the corresponding birth values from the current values.
### Step 7:
  Return the structure pointer containing the calculated age.
### Step 8:
  Display the calculated age (years, months, and days) in the `main` function.
### Step 9:
  Stop
# Program:

#include <stdio.h>

struct Date
{
    int day;
    int month;
    int year;
};

// Function to calculate age using structure pointers
void calculateAge(struct Date *current, struct Date *birth)
{
    int days, months, years;

    days = current->day - birth->day;
    months = current->month - birth->month;
    years = current->year - birth->year;

    // Adjust days
    if (days < 0)
    {
        months--;
        days += 30;
    }

    // Adjust months
    if (months < 0)
    {
        years--;
        months += 12;
    }

    printf("\nPresent Age:");
    printf("\nYears  : %d", years);
    printf("\nMonths : %d", months);
    printf("\nDays   : %d", days);
}

int main()
{
    struct Date current, birth;

    printf("Enter current date (DD MM YYYY): ");
    scanf("%d %d %d", &current.day,
          &current.month, &current.year);

    printf("Enter date of birth (DD MM YYYY): ");
    scanf("%d %d %d", &birth.day,
          &birth.month, &birth.year);

    calculateAge(&current, &birth);

    return 0;
}

# Output:
<img width="551" height="247" alt="image" src="https://github.com/user-attachments/assets/29e8c047-d079-4f11-ad6f-e898ca93a352" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:30
  Build a C program to demonstrate the use of a pointer to a union. Store an integer value in a union, access it using a union pointer, and display it as both an integer and a character.
# Date : 
# Aim:
  To build a program in C that uses a pointer to a union to store an integer value and display it in both integer and character format.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Define a union `abc` with the following members:  
  - `int a`  
  - `char b`
### Step 4:
  Declare a union variable `var` of type `abc`.
### Step 5:
  Declare a pointer `ptr` of type `union abc*`.
### Step 6:
  Assign the address of `var` to `ptr`.
### Step 7:
  Store an integer value (e.g., 90) in `var.a`.
### Step 8:
  Access and print the value of `a` using the pointer `ptr` in integer format.
### Step 9:
  Access and print the same value using the pointer `ptr` in character format.
### Step 10:
  Stop
# Program:

#include <stdio.h>

union Data
{
    int num;
};

int main()
{
    union Data d;
    union Data *ptr;

    ptr = &d;

    printf("Enter an integer: ");
    scanf("%d", &ptr->num);

    printf("\nInteger value = %d", ptr->num);

    printf("\nCharacter value = %c", (char)ptr->num);

    return 0;
}

# Output:
<img width="340" height="187" alt="image" src="https://github.com/user-attachments/assets/a3275c1d-3789-4e86-a570-e254ae40ea20" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


