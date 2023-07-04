# AI Method 3 - Reinforcement Learning – approximate Q-learning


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
 In order to improve the winning rate of the agent, reinforcement learning is a good choice, among which the value-based algorithm, Q-learning is very suitable for application in reversi games, judging the expectation that in each state, taking action can get the reward. The main advantage of Q-learning is that it integrates Monte Carlo and dynamic programming to perform off-policy learning and obtain the optimal strategy for playing chess.

[Back to top](#table-of-contents)

### Application  
 For using Reinforcement Learning - approximate Q-learning, we made five features for training weight. 
 1. Number of agent's color/chess pieces on the board 
 2. Number of competitor's color/chess pieces on the board 
 3. Number of agent's color/chess pieces on the four corners - top left/ top right/ bottom left/ bottom right (see fig 1)
 4. Number of agent's color/chess pieces on nearby corners (four sub-corners - see fig 2)
 5. except for the four corners, the number of agent pieces on the four edges. (see fig 3)

 All of the strategies are referred from other game masters and teammate gaming experiences. 
![four_corner](https://user-images.githubusercontent.com/104260056/197130382-fa3f35fb-c558-43d7-9df3-0a07dc6865fe.JPG)

![sub_corner](https://user-images.githubusercontent.com/104260056/197131047-d431b8b5-1d6e-44dc-9812-bf7070acf2fe.JPG)

![edge](https://user-images.githubusercontent.com/104260056/197131079-cf6fdabc-65c2-4f1e-9f4a-c9558e6dba92.JPG)


 There are three very important values:
 Epsilon greedy: At this time, when we choose epsilon = 0.9, it means that 90% of the cases will select the behavior according to the optimal value of the Q table, and 10% of the time will randomly select the behavior. 
<br>
 alpha: The learning rate is selected as 0.1, which determines that only a small error is to be learned this time. 
<br>
 gamma: We set the decay value for future rewards to 0.8. Gamma is very close to 1 at this time, which means that it is more sensitive to future rewards. 

 The main references of the q-learning algorithm are as follows: 

![q-learning](https://user-images.githubusercontent.com/104260056/197115070-4bdce1ef-cd1f-4ad5-87d7-d3725f822191.JPG)

 The function to calculate five features' q value:

```python
def QValue(self,state, action):
        if self.Feature(state, action) is not None:
            # initial q value
            return qValue
        else:
            # five features
            for i in range(5):
                value += self.Feature(state, action)[i] * self.weight[i]
            return value
```
<br>
Code shows following the Q-learning algorithm:

```python
        best_next_Q_value = -1
        for a in actions:
            if time.time() - startTime <= 0.9:
                value = self.QValue(next_state, a)
                best_next_Q_value = max(best_Q_value, value)
        features = self.Feature(game_state, result)
        delta = reward + gamma * best_next_Q_value - best_Q_value
        for i in range(len(features)):
            self.weight[i] += alpha * delta * features[i]
```
<br>
The weight obtained after each training will be stored in the JSON file, and the weight data will be obtained from this file when testing the win rate.
<br>
Example code:

```python
with open("agents/t_020/weight.json", "w", encoding="utf-8") as fw:
            json.dump({"weight": self.weight}, fw, indent=4, ensure_ascii=False)
```

[Back to top](#table-of-contents)

### Solved Challenges
 There were many difficulties in implementing the fifth feature. For example, the number of traversals was greatly increased due to the use of dynamic programming to find the four sides of the chessboard. The "maximum recursion depth exceeded while calling a Python object" problem was encountered several times, and although sys.setrecursionlimit could be used to modify the recursion depth value, the essential problem was not solved. After a period of query and discussion, I just changed it to a built-in function and added enough if conditions to ease the pressure on the number of iterations.

[Back to top](#table-of-contents)


### Trade-offs  
#### *Advantages*  
*  Q Learning is always the action of choosing the optimal action, which is very suitable for chessboard strategy.

*  Because the weight of Q-learning is continuously trained, the agent receives stronger feedback. For example, after losing the first game, the weight value will be modified, which is easier to find the global optimum.

#### *Disadvantages*
* Features need to be selected manually
* Black-and-white games require a lot of control, and even a small change can lead to a big change. For example, I have changed the epsilon, alpha, and gamma data several times, and a slight change can reduce the winning percentage from 70 to 60 or 50, and the game can fail due to a loss of accuracy.

[Back to top](#table-of-contents)