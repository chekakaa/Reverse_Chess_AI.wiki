

## Conclusions and Learnings

# Table of Contents
- [Conclusion](#conclusion)
- [Reflection](#reflection)

## Conclusion

To choose the technique with the best performance, we considered the following three factors:

| techniques | Performance | Training time | Winning result |
|-----------------|:-------------|:-------------|:-------------|
| Blind Search Algorithms | High  | Long  | 70 ~ 90%  |
| Monte Carlo Tree Search | High  | Medium | 70 ~ 85%  |
| Approximate Q-learning  | Medium | Short | 50 ~ 70%  |

 We modified and uploaded the three techniques(Blind Search Algorithms/Monte Carlo Tree Search/Reinforcement Learning) to the Reversi game competition website many times. After several tests, the blind search algorithm, which used the breadth-first search method, is the best performer among the three methods. 

![competition](https://user-images.githubusercontent.com/104260056/197114071-a71bab63-ecc7-4d26-96ff-269eda611003.png)

[Back to top](#table-of-contents)

## Reflection

### Breadth-first Search
Since the breadth-first search has a limited time, the program cannot perform a deep search. The optimal solution can be found within the time limit in the last few steps. However, in the beginning, due to the deep traversal layer, it will lead to The expansion will be very large, and the time complexity will be too high. The optimal solution cannot be directly obtained, which significantly restricts the chess power of the program. So the breadth-first search improvements will focus on executing the optimal solution at the very beginning of the game.

The first is to prune the breadth-first search. The Alpha-Beta pruning algorithm can reduce the effect of useless branches and leaves to reduce the complexity caused by too deep traversal layers. The number of positions the program needs to search for will be significantly reduced. This method allows the breadth-first search to traverse as many layers as possible within a specified time to find a better solution.

The second is to use the evaluation function to judge the score of the current situation. It mainly uses the evaluation based on the chess table and the action force. It will be based on the state of the chessboard and the weight table of different positions on the chessboard. The action force of one party is The total number of positions where it can move. the placement of follow-up pieces is determined by evaluating the score.

### Monte Carlo Tree Search
In the future, there are two main directions in which MCTS can improve reinforcement, domain knowledge or improvement methods.

Domain knowledge: Domain knowledge of a particular game can be used in the tree to filter out unreasonable actions or generate important games during simulation. This means that engagement outcomes will be more realistic than random simulations, so nodes only need a small number of iterations to give a realistic payoff value. For example, using high-value points in this method, there are many concepts in flip chess that can be cited to improve performance: the value of points, and the stability of points.

Domain knowledge can yield huge performance gains at the cost of speed and generality.

Improved methods: Going a step further, other MCTS methods such as e-deceasing, Softmax, Upper Confidence Bounds (UCB1), and Upper Confidence Trees (UCT) can be used. These methods can improve the performance of MCTS to some extent.

### Approximate Q-learning  

The existing features are still too few, and more features can be used in the future, such as the number of four corners the opponent may occupy and the number of four sides the opponent occupies, etc. When calculating the weight of these features, we can use the bfs algorithm in Method 1 to greatly improve the efficiency. 

[Back to top](#table-of-contents)