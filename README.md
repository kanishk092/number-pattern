#include <stdio.h>

#define MAX_ROWS 9

int readRows(void);
void rightTriangle(int n);
void invertedTriangle(int n);
void floydTriangle(int n);
void numberPyramid(int n);

int readRows(void)
{
    int n;

    printf("Enter number of rows (1-9): ");
    if (scanf("%d", &n) != 1 || n < 1 || n > MAX_ROWS) {
        printf("Error: rows must be between 1 and 9.\n");
        return 0;
    }
    return n;
}

void rightTriangle(int n)
{
    int i, j;

    for (i = 1; i <= n; i++) {
        for (j = 1; j <= i; j++)
            printf("%d ", j);
        printf("\n");
    }
}

void invertedTriangle(int n)
{
    int i, j;

    for (i = n; i >= 1; i--) {
        for (j = 1; j <= i; j++)
            printf("%d ", j);
        printf("\n");
    }
}

void floydTriangle(int n)
{
    int i, j, num = 1;

    for (i = 1; i <= n; i++) {
        for (j = 1; j <= i; j++) {
            printf("%-3d", num);
            num++;
        }
        printf("\n");
    }
}

void numberPyramid(int n)
{
    int i, j;

    for (i = 1; i <= n; i++) {
        for (j = 1; j <= n - i; j++)
            printf("  ");
        for (j = 1; j <= i; j++)
            printf("%d ", j);
        for (j = i - 1; j >= 1; j--)
            printf("%d ", j);
        printf("\n");
    }
}

int main(void)
{
    int choice, n;

    do {
        printf("\n===== NUMBER PATTERN GENERATOR =====\n");
        printf("1. Right triangle\n");
        printf("2. Inverted triangle\n");
        printf("3. Floyd's triangle\n");
        printf("4. Number pyramid\n");
        printf("5. Exit\n");
        printf("Enter your choice: ");

        if (scanf("%d", &choice) != 1)
            break;

        if (choice >= 1 && choice <= 4) {
            n = readRows();
            if (n == 0)
                continue;
        }

        switch (choice) {
            case 1: rightTriangle(n); break;
            case 2: invertedTriangle(n); break;
            case 3: floydTriangle(n); break;
            case 4: numberPyramid(n); break;
            case 5: printf("Thank you.\n"); break;
            default: printf("Invalid choice. Try again.\n");
        }
    } while (choice != 5);

    return 0;
}
