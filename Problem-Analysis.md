# Analysis of the problem

The Reversi game needs to implement an autonomous agent that can play and compete in a tournament for the game Reversi.

During the course of the project, we used three agents to implement the Reversi game, namely Blind or Heuristic Search Algorithms, Monte Carlo Tree Search with e-greedy method, and Reinforcement Learning with classical Q-learning. After comparison, we finally decided to use Heuristic Search Algorithms.


## Comments per topic

First, breadth-first search is a simple and easy-to-implement search strategy. And if the problem has a solution, a breadth-first search will give a solution. Compared to deep learning, blind search algorithms do not require pre-training time, so they can get actual feedback faster when optimizing their logic.

And for Monte Carlo tree search，MCTS provides a better approach than traditional tree search. MCTS does not require any knowledge of a given domain strategy or specific practices to make sound decisions. The algorithm can terminate at any time and return the current best estimate. This 1 second of thinking time can be used very effectively. The currently constructed search tree can be discarded or reused later.

Finally, reinforcement learning is one of the most popular search methods today, and we think there should also be a lot of potential in this project. In order to improve the winning rate of the agent, reinforcement learning is a good choice. q-learning is very suitable for application in Reversi games and can be used to judge the expectation of reward for taking action in each state. The main advantage of Q-learning is to combine Monte Carlo and dynamic programming for off-policy learning to obtain the optimal strategy for playing chess.

## Basic strategy
In terms of strategy, the premise of each agent is to give priority to high-value points, because we judge that the corners and the points that prompt the opponent to give up the corners will give us a great advantage in the next game. On this basis, we are exploring search methods.

In terms of dealing with opponents, we set the opponent to a strategy that maximizes the score of the scene as much as possible. Because this is the most time-saving selection method while improving the opponent's strategy higher than random. Doing the equivalent of our agents for the adversary greatly reduces the search time for our own strategy. And if we do random operations for our opponents, it will greatly reduce the win rate. This is the optimal adversary strategy under the trade-off.
