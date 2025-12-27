# RL_blackjack
Reinforcement Learning Agent plays blackjack (DQN Model)

## Requirements
- Python 3.10 or Higher
- Gymnasium
- stable_baseline3
- numpy

### Installation
```powershell
pip install stable-baselines3 gymnasium numpy
```

## Note
1. If you want, there's already a trained model ("dqn_blackjack_model.zip")
2. If you want to show the window of game, go to the first line of "Test" cell and subsitute
```powershell
env = BlackJackWrapper(gym.make('Blackjack-v1', natural=True, sab=False, render_mode='rgb_array'))
```
with the following line:
```powershell
env = BlackJackWrapper(gym.make('Blackjack-v1', natural=True, sab=False, render_mode='human'))
```

## Screenshot
![Screenshot of application running](https://github.com/simoare732/RL_blackjack/blob/main/images/example.png?raw=true)

## Made by
simoare732 Date: 12-27-2025 mm-dd-yyyy
