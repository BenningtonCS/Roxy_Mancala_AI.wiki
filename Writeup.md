Readout from random vs. random:
* Player 0 won 4786 times: 0.4786
* Player 1 won 4602 times: 0.4602
* It was a draw 612 times: 0.0612

Looks like I added an extra zero, but a larger sample size can't hurt I don't think.

Strategy draft: The AI will be written to prioritize moves which give the player extra moves. The scan should start from the pit closest to the store since a move of taking one from that pit would give you an extra move without having to worry about changing values in other pits. If no moves which grant extra moves are available, moves that can help set up a chain on the next turn should be the next level of prioritization. There's also the wrinkle of the opposite side capture, which I think should be the lowest priority since that seems like more of an endgame move, if not difficult to pull off early on. If all three levels fail, then a random legal pit will be chosen to play from.

Expert vs. Random:
* Player 0 won 6421 times: 0.6421
* Player 1 won 3131 times: 0.3131
* It was a draw 448 times: 0.0448

While the expert AI is winning more than the random, there are some quirks I notice in testing which I'm trying to smooth out. The move I expect to happen on the AI's first turn is not what it chooses, despite that being what the first return is meant to do. It appears to choose the pit furthest from the store on turn one every time.