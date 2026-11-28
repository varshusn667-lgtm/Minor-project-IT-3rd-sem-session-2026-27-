#include <stdio.h>
#include <stdlib.h>
#include <time.h>

int main() {
    int userChoice, compChoice;
    int userScore = 0, compScore = 0;

    // Seed the random number generator with current system time
    srand(time(0));

    printf("==========================================\n");
    printf("   WELCOME TO ROCK PAPER SCISSORS GAME    \n");
    printf("==========================================\n");

    while (1) {
        printf("\nChoose an option:\n");
        printf("1. Rock\n2. Paper\n3. Scissors\n0. Exit Game\n");
        printf("Enter your choice: ");
        scanf("%d", &userChoice);

        if (userChoice == 0) {
            break;
        }

        if (userChoice < 1 || userChoice > 3) {
            printf("Invalid input! Please select between 1 and 3.\n");
            continue;
        }

        // Generate random choice for computer (1 to 3)
        compChoice = (rand() % 3) + 1;

        printf("You chose: %s\n", (userChoice == 1) ? "Rock" : (userChoice == 2) ? "Paper" : "Scissors");
        printf("Computer chose: %s\n", (compChoice == 1) ? "Rock" : (compChoice == 2) ? "Paper" : "Scissors");

        // Determine the winner
        if (userChoice == compChoice) {
            printf("Result: It's a DRAW!\n");
        } 
        else if ((userChoice == 1 && compChoice == 3) || 
                 (userChoice == 2 && compChoice == 1) || 
                 (userChoice == 3 && compChoice == 2)) {
            printf("Result: YOU WIN this round!\n");
            userScore++;
        } 
        else {
            printf("Result: COMPUTER WINS this round!\n");
            compScore++;
        }

        printf("Current Score -> You: %d | Computer: %d\n", userScore, compScore);
    }

    printf("\n==========================================\n");
    printf("               FINAL SCORE                \n");
    printf("        You: %d  |  Computer: %d          \n", userScore, compScore);
    printf("==========================================\n");
    printf("Thank you for playing!\n");

    return 0;
}
