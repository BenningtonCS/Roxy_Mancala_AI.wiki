To be honest, most of the code is copied from the video tutorials. The main difference between this minimax and the one for tic-tac-toe is the way the board is scored. Instead of taking the winner of a particular board, the difference in score is taken between the player and the opponent. Because a bigger difference generally means more points for the player and fewer for the opponent, taking the difference in score should incentivize getting as many points as possible and preventing the opponent from scoring. In testing, minimax beats a random player approximately 93% of the time, and beats the expert player approximately 89% of the time.

## Terminal output
### Minimax vs. Random
* Player 0 won 9287 times: 0.9287
* Player 1 won 511 times: 0.0511
* It was a draw 202 times: 0.0202
### Minimax vs. Expert
* Player 0 won 8874 times: 0.8874
* Player 1 won 865 times: 0.0865
* It was a draw 261 times: 0.0261
### Minimax vs. Minimax
* Player 0 won 4468 times: 0.4468
* Player 1 won 4598 times: 0.4598
* It was a draw 934 times: 0.0934