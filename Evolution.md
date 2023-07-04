# Evolution of the approach


## My First Agent - Breadth-first Search 
----
Since the breadth-first search has a limited time, the program cannot perform a deep search. The optimal solution can be found within the time limit in the last few steps. However, in the beginning, if the number of traversal layers is too deep, it will lead to The expansion will be very large, and the time complexity will be too high. The optimal solution cannot be directly obtained, which significantly restricts the chess power of the program. In order to ensure that the breadth-first search method can have better performance, some strategies can be used to ensure that the breadth-first search can ensure that the agent can have a relative advantage in its dominant position in the early stage of the game. Improve your game's win rate with the corner strategy and the stable points strategy.

First of all, without the help of strategy, the following:
![image](https://user-images.githubusercontent.com/111215144/197159040-7afa0ae2-40ab-450f-9b83-ed95bee46e38.png)

We can find that although the probability of victory is 65%, it is impossible to live with an absolute advantage only by traversing a limited number of layers.

The performance of the agent after adding the strategy is as follows:
![image](https://user-images.githubusercontent.com/111215144/197159645-f41d5355-0e13-4212-8b33-baa651f51b88.png)

We can find that the overall winning rate is maintained above 90% with the help of the strategy. The corner and stable points strategies can help compensate for the situation where the optimal solution cannot be found due to time and space constraints.

We can see the implementation of the corner strategy and the stable points strategy in the gif below.
![video1368793085](https://user-images.githubusercontent.com/111215144/197160006-400c4831-250e-472a-83f8-76794c7d94d9.gif)

----
## My Second Agent - Monte Carlo Tree Search
----
Initially, when we calculated the reward value in MCTS, we simply calculated the score obtained by subtracting the scores of both sides in the final scene. This is a very simple but completely improved method. In the competition for high-value points, you will usually be at a disadvantage, such as corner points, and those points that are easy to induce opponents to get corner points. This means that engagement outcomes will be more realistic than random simulations, so nodes only need a small number of iterations to give a realistic payoff value.

For example, in the initial implementation, agents are not sensitive to high-value points, and are easy miss corner points with extremely high returns, resulting in loss of advantages or even failure in many cases.

![image](https://user-images.githubusercontent.com/51717712/197167188-f13bb9a2-af16-4e9b-9fbd-824757c93832.png)

![not high value](https://user-images.githubusercontent.com/51717712/197170801-0008024e-a27c-4317-b792-4067947d9607.gif)

After increasing the reward for high-value points, agents obviously pay more attention to the competition for high-value points. Currently, it is easier to win a higher winning rate.

![image](https://user-images.githubusercontent.com/51717712/197167220-8e63ab81-c21c-4b49-af4a-d38f708dd3aa.png)

![high value](https://user-images.githubusercontent.com/51717712/197170912-26af8ee7-45e5-459f-8948-267c20c29ec4.gif)



----
## My Third Agent - Reinforcement Learning

### Step one
After the initial determination to use reinforcement learning, we discussed whether to choose q-learning or sarsa. Sarsa is an on-policy algorithm, while Q-learning is an off-policy algorithm. Although sarsa is a more conservative strategy, the black-white game requires more time and efficiency. Hence, Q-learning is more suitable for us.
After searching for information and discussing, we decided on five features, initialized them to 0, and set the values of epsilon, alpha, and gamma.
At the beginning of each feature calculation, the basic if statement is used to judge. The following is the resulting diagram： 

![old](https://user-images.githubusercontent.com/104260056/197144511-412a69b3-d4cd-4c8e-817c-cc85564a4413.gif)

![old](https://user-images.githubusercontent.com/104260056/197142153-dde2b8d6-5ec4-4fef-9363-3940b76f35c0.JPG)

### Step two
The win rate was too low, so we re-judged the if condition, modified the feature5 edge pieces section with dynamic programming, and tested the win rate again.
The following is the resulting diagram： 

![new](https://user-images.githubusercontent.com/104260056/197152098-220587bd-11f6-42c8-bf84-a82464b653ca.gif)

![new](https://user-images.githubusercontent.com/104260056/197142910-3bc2eed8-eeab-4d87-8850-0ddc68b0be5f.JPG)


----