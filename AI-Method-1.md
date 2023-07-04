# AI Method 1 - Blind Search Algorithms (breadth-first search) 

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
The first approach we implemented in the Reversi game strategy is an uninformative search strategy (blind search). We use a breadth-first search method as an agent to solve the decision problem. First, we understand the nature of the breadth-first search. When a problem has a solution, the breadth-first search can be used to find the solution. We only need to set the end game to the goal state and only care about self-actions, and the actual cost value of each action step is 1, and the actual cost value will not be affected by the score of each step, so the optimal solution can be obtained by using a breadth-first search. Breadth-first search traverses the root node using the information in the problem definition to perform an optional falling piece position.

Second, to ensure that the breadth-first search method can perform better, some strategies can be adopted to ensure that the score of the current situation can be higher than that of the opponent. Avoid losing the game due to the blind nature of the blind search, where the agent cannot get a high score.

For strategies：
- the corner strategy
- the stable points strategy

[Back to top](#table-of-contents)

### Application  
We can find that the priority of the four corners is the highest. Once occupied, there is no possibility of flipping, and if the corners are occupied, it is easy to flip the pieces played by others. These are the 4 points of the absolute advantage. Similarly, considering that the stable points on the 4 sides are also points that are not easy to flip, we can consider implementing the corner strategy and the stable points strategy first. 
```python
key_action_important = list(set(actions).intersection(set(important_touchable_points)))
if len(key_action_important) == 1:
   return key_action_important[0]
       
key_action_advatage = list(set(actions).intersection(set(advatage_point)))
if len(key_action_advatage) == 1:
   return key_action_advatage[0]
```

Considering that the 3 points adjacent to the corner point are points that allow the opponent to occupy the corner point and turn our piece over quickly. So, we will want to think about avoiding putting pieces in these positions.
```python
key_action_untouchable = list(set(actions).difference(set(important_untouchable_points),set(disadvatage_point)))
if len(key_action_untouchable) > 0:
   actions = key_action_untouchable
solve_method = random.choice(actions)

```
The difficulty in implementing this technique lies in controlling the Time Limit, which is carried out within a specified time, to ensure that the path is calculated within 1 second because the expansion of the breadth-first search will be massive. The calculation required will increase exponentially as the depth increases. Therefore, by setting the time limit, the value found within the time limit is used as the solution, and if it is not found within the time limit, a random value is returned. Furthermore, both ends of the queue can be dequeued through the Deque class.
```python
while time.time()-start_time < time_for_thinking and len(Queue):
      count += 1
      game_state, path = Queue.popleft()
      new_action = self.GetAction(game_state, self.id)

```
```python
 for action in new_action:
     if time.time()-start_time > time_for_thinking:
     break

```
```python
if self.GameEnd(next_game_state) and next_score > max_score:
   max_score = next_score
   solve_method = next_path[0]
   break

```
[Back to top](#table-of-contents)


### Trade-offs  
#### *Advantages*  
* breadth-first search is a simple and easy-to-implement search strategy
* If there is a solution to the problem, a breadth-first search will give it a solution.
* Compared with deep learning, the blind search algorithm does not require pre-training time, so we can get actual feedback faster when optimizing its logic. When it conforms to unreasonable behavior, we can respond more quickly, find out the problem, and facilitate adjustment and optimization
* The performance and results of the breadth-first search on tournaments are better than the other two methods. According to the executed strategy, it is guaranteed that the algorithm can execute some optimal solutions.


#### *Disadvantages*
* The breadth-first search algorithm cannot be used effectively unless the search space is minimal.
* The breadth-first search algorithm has no self-improvement mechanism.
* When the agent executes the move, due to its blind characteristics, it may be impossible to execute the optimal solution and choose the standard solution, which will change the subsequent process of the game.

[Back to top](#table-of-contents)