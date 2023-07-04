# AI Method 2 -  Monte Carlo Tree Search with e-greedy method


# Table of Contents
- [Governing Strategy Tree](#governing-strategy-tree)
  * [Motivation](#motivation)
  * [Application](#application)
  * [Solved challenges](#solved-challenges)
  * [Trade-offs](#trade-offs)     
     - [Advantages](#advantages)
     - [Disadvantages](#disadvantages)

## Governing Strategy Tree  

### Motivation  
Since the Monte Carlo Tree Search is an efficient search strategy, at the same time, it must also take into account the exploration and utilization, so as to avoid falling into the local optimal solution. It is a very suitable algorithm for this Reversi chess.

[Back to top](#table-of-contents)

### Application  
In the whole process, we pay more attention to the number of searches, which is not completely related to the scene but mainly related to the limited time. Since we only have one minute of reaction time at a time, we set a time of 0.9 seconds to search as much as possible, but once the time is exceeded, the search is stopped immediately, and the current optimal choice is returned.

In the MCTS method, we use the e-greedy algorithm, that is, in the process of each selection, there is a 1-epsilon possibility to choose the optimal choice, and other situations will be randomly selected, which can avoid falling into a locally optimal solution. This also effectively guarantees the MCTS requirement that all action-value spaces can be visited at least once.
![image](https://user-images.githubusercontent.com/51717712/196932751-d4f0528e-c20c-409a-916e-bcb7f9bc48d3.png)

#### Pre-processing
By listing the high-value points and low-value points on the chessboard, the high-value points are preferentially selected, and at the same time, the low-value points are moved out of the search pool of the child nodes as much as possible.
```python
alternative_actions = list((set(actions)) & (set(highest_value_point)))
        if len(alternative_actions) == 1:
            return alternative_actions[0]
        if len(alternative_actions) > 0:
            actions = alternative_actions
```
#### Select
Choose a better child node, set an epsilon value, and there is a certain probability that the next step will randomly choose instead of choosing the optimal solution.
```python
                if (random.uniform(0, 1) < epsilon) and (search_state in best_actionset):
                    search_action = best_actionset[search_state]
                else:
                    search_action = random.choice(new_actions)
```
#### Expand
If the end node is not reached, then create one or more word child nodes, choose one of them.
```python
            if search_state in expanded_actionset:
                expanded_actionset[search_state].append(action)
            else:
                expanded_actionset[search_state] = [action]
            queue.append((search_state, action))
```
#### Simulation
Begins to run the output of a simulation until the end of the game. At the same time, length and reward are introduced to facilitate the back-propagation calculation. Here, the reward score is set as the final score, but if the highest value point is obtained, an additional ten points will be added.
```python
            while not self.GameOver(state):
                length += 1
                if time.time() - start_time >= think_time:
                    return solution
                search_action = random.choice(new_actions)
                next_state, next_score = self.ExcuteAction(state, search_action)
                opponent_best_state, opponent_best_action = OpponentMove(next_state)
                # iteration
                new_actions = self.GetActions(opponent_best_state)
                bonus_reward = list(set(new_actions).intersection(set(highest_value_point)))
                if len(bonus_reward) > 0:
                    reward += 10
                state = opponent_best_state
            reward += self.CalculateScore(state)
```
#### Backpropagation
Update the current action sequence with the resulting output of the simulation. And use the value and reward calculation formula.
```python
            search_value = reward * (gamma ** length)
            while len(queue) and time.time() - start_time < think_time:
                mct_state, search_action = queue.pop()
                if mct_state in vs:
                    if search_value > vs[mct_state]:
                        vs[mct_state] = search_value
                        best_actionset[mct_state] = search_action
                    ns[mct_state] += 1
                else:
                    vs[mct_state] = search_value
                    ns[mct_state] = 1
                    best_actionset[mct_state] = search_action
                search_value *= gamma
            if root_state in best_actionset:
                solution = best_actionset[root_state]
```
[Back to top](#table-of-contents)

### Trade-offs  
#### *Advantages*  
Advantages
- MCTS provides a better approach than traditional tree search.
- MCTS does not require any knowledge of a given domain strategy or specific practices to make sound decisions.
- MCTS performs an asymmetric tree-adaptive search space topology growth. This algorithm will visit more interesting nodes more frequently and focus its search time on more relevant parts of the tree.
- The algorithm can terminate at any time and return the current best estimate. This 1 second of thinking time can be used very effectively. The currently constructed search tree can be discarded or reused later.
- The algorithm implementation is very convenient.
- e-greedy guarantees that all action value spaces can be visited at least once
- Not only that, it can be solved directly for problems of statistical nature.

#### *Disadvantages*
- MCTS searches may require enough iterations to converge to a good solution, which is also a problem for more general hard-to-optimize applications. In reversi chess, he did not have enough iterations in the early stage, which made it difficult to achieve the optimal situation in the early stage.
- The error is a probabilistic error, which is difficult to avoid.
- e-greedy For deterministic problems, the middle needs to be transformed into random problems, but when faced with certain points, random selection may be required.

[Back to top](#table-of-contents)