#include <stdio.h>
#include <string.h>

#define MAX 100   // Maximum number of employees

// Structure to store employee details
struct Employee {
    int id;
    char name[50];
    float basicSalary;
    float hra;
    float da;
    float grossSalary;
};

// Function Prototypes
void addEmployee(struct Employee *emp);
void calculateGross(struct Employee *emp);
void displayEmployees(struct Employee emp[], int count);

int main() {
    struct Employee emp[MAX];
    int choice, count = 0;

    while (1) {
        printf("\n===== Employee Salary Calculator =====\n");
        printf("1. Add Employee\n");
        printf("2. Display Employees\n");
        printf("3. Exit\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);

        if (choice == 1) {
            if (count >= MAX) {
                printf("Cannot add more employees!\n");
                continue;   // skipping rest of loop
            }

            addEmployee(&emp[count]);
            calculateGross(&emp[count]);
            count++;
        }

        else if (choice == 2) {
            displayEmployees(emp, count);
        }

        else if (choice == 3) {
            printf("Exiting program...\n");
            break;
        }

        else {
            printf("Invalid option! Please try again.\n");
            continue;
        }
    }

    return 0;
}

// Function to add employee details
void addEmployee(struct Employee *emp) {
    printf("\nEnter Employee ID: ");
    scanf("%d", &emp->id);

    printf("Enter Employee Name: ");
    scanf("%s", emp->name);      // string handling

    printf("Enter Basic Salary: ");
    scanf("%f", &emp->basicSalary);

    // Calculating HRA and DA
    emp->hra = emp->basicSalary * 0.20;  // 20% HRA
    emp->da = emp->basicSalary * 0.10;   // 10% DA
}

// Function to calculate gross salary using pointer
void calculateGross(struct Employee *emp) {
    emp->grossSalary = emp->basicSalary + emp->hra + emp->da;
}

// Function to display employees
void displayEmployees(struct Employee emp[], int count) {
    int i;

    if (count == 0) {
        printf("\nNo employee records found!\n");
        return;
    }

    printf("\n===== Employee Details =====\n");
    for (i = 0; i < count; i++) {
        printf("\nEmployee %d\n", i + 1);
        printf("ID: %d\n", emp[i].id);
        printf("Name: %s\n", emp[i].name);
        printf("Basic Salary: %.2f\n", emp[i].basicSalary);
        printf("HRA: %.2f\n", emp[i].hra);
        printf("DA: %.2f\n", emp[i].da);
        printf("Gross Salary: %.2f\n", emp[i].grossSalary);
    }
}
