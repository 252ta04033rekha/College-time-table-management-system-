#include <stdio.h>
#include <string.h>

#define DAYS 6
#define PERIODS 6

struct Timetable {
    char subject[50];
    char faculty[50];
    char room[20];
};

struct Timetable timetable[DAYS][PERIODS];

char days[DAYS][15] = {
    "Monday",
    "Tuesday",
    "Wednesday",
    "Thursday",
    "Friday",
    "Saturday"
};

void addTimetable()
{
    int i, j;

    printf("\n===== ENTER COLLEGE TIMETABLE =====\n");

    for (i = 0; i < DAYS; i++) {
        printf("\n--- %s ---\n", days[i]);

        for (j = 0; j < PERIODS; j++) {
            printf("\nPeriod %d\n", j + 1);

            printf("Subject : ");
            scanf(" %[^\n]", timetable[i][j].subject);

            printf("Faculty : ");
            scanf(" %[^\n]", timetable[i][j].faculty);

            printf("Room No : ");
            scanf(" %[^\n]", timetable[i][j].room);
        }
    }

    printf("\nTimetable added successfully!\n");
}

void displayTimetable()
{
    int i, j;

    printf("\n================ COLLEGE TIMETABLE ================\n");

    for (i = 0; i < DAYS; i++) {
        printf("\n%s\n", days[i]);
        printf("----------------------------------------------------\n");

        for (j = 0; j < PERIODS; j++) {
            printf("Period %d : %-20s | Faculty: %-15s | Room: %s\n",
                   j + 1,
                   timetable[i][j].subject,
                   timetable[i][j].faculty,
                   timetable[i][j].room);
        }
    }
}

void searchDay()
{
    int day, j;

    printf("\nSelect Day:\n");

    for (int i = 0; i < DAYS; i++)
        printf("%d. %s\n", i + 1, days[i]);

    printf("Enter your choice: ");
    scanf("%d", &day);

    if (day < 1 || day > DAYS) {
        printf("Invalid day!\n");
        return;
    }

    printf("\n===== %s TIMETABLE =====\n", days[day - 1]);

    for (j = 0; j < PERIODS; j++) {
        printf("Period %d : %s | Faculty: %s | Room: %s\n",
               j + 1,
               timetable[day - 1][j].subject,
               timetable[day - 1][j].faculty,
               timetable[day - 1][j].room);
    }
}

int main()
{
    int choice;
    int timetableAdded = 0;

    while (1) {

        printf("\n\n========== COLLEGE TIMETABLE MANAGEMENT ==========\n");
        printf("1. Add Timetable\n");
        printf("2. Display Complete Timetable\n");
        printf("3. Search Timetable by Day\n");
        printf("4. Exit\n");
        printf("===================================================\n");

        printf("Enter your choice: ");
        scanf("%d", &choice);

        switch (choice) {

            case 1:
                addTimetable();
                timetableAdded = 1;
                break;

            case 2:
                if (timetableAdded)
                    displayTimetable();
                else
                    printf("\nPlease add the timetable first!\n");
                break;

            case 3:
                if (timetableAdded)
                    searchDay();
                else
                    printf("\nPlease add the timetable first!\n");
                break;

            case 4:
                printf("\nThank you for using the system!\n");
                return 0;

            default:
                printf("\nInvalid choice! Please try again.\n");
        }
    }

    return 0;
}
