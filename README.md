//*********************************************************// PROJECT TITLE = ROCK PAPER SCISSOR GAME //***************************************************//



#include <stdio.h>
#include <stdlib.h>
#include <time.h>

int main() {
    char you, computer;
    int userScore = 0, computerScore = 0;
    int round = 1;
    int randNum;

    srand(time(0)); // randomize computer choice

    while (round <= 3) {
        randNum = rand() % 3;
        if (randNum == 0) computer = 'r';
        else if (randNum == 1) computer = 'p';
        else computer = 's';

        printf("Round %d - Enter r for Rock, p for Paper, s for Scissors: ", round);
        scanf(" %c", &you);

        printf("You chose: %c, Computer chose: %c\n", you, computer);

        if (you == computer) {
            printf("It's a tie.\n");
        } else if ((you == 'r' && computer == 's') || 
                   (you == 'p' && computer == 'r') || 
                   (you == 's' && computer == 'p')) {
            printf("You win this round!\n");
            userScore++;
        } else {
            printf("Computer wins this round.\n");
            computerScore++;
        }

        round++;
    }

    printf("\nFinal Scores: You %d - Computer %d\n", userScore, computerScore);
    if (userScore > computerScore) {
        printf("Congrats! You won the best of 3 game.\n");
    } else if (computerScore > userScore) {
        printf("Sorry! Computer won the best of 3 game.\n");
    } else {
        printf("The game is a draw.\n");
    }

    return 0;
}
