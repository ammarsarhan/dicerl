# Smart Dice Board Game — Deep Reinforcement Learning

Project 2 for New Trends in AI: teaching agents to win a snakes-and-ladders style dice board game.

The game is formulated as an MDP (custom Gymnasium environment) on three boards of increasing size. DQN, A2C and PPO (Stable-Baselines3) are trained on each board and compared against the BFS-optimal shortest path and a random-agent baseline.

## Running

Open `Dice_Board_Game_DRL.ipynb` in Jupyter or Colab and run all cells. The first cell installs the dependencies:

```
pip install gymnasium stable-baselines3
```

## Also included

- Tabular Q-Learning vs SARSA baselines
- A reward-design experiment showing reward hacking with the brief's original reward
- Trained agents playing the boards, a combined leaderboard, and the discussion / report answers
