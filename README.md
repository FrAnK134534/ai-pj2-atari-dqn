# Atari DQN

Deep Q-learning for Ms. Pac-Man with a convolutional policy and experience replay.

## Experiment

`dqn_atari.py` combines Atari preprocessing, frame stacking, a convolutional Q-network, replay sampling and a target network. The course experiment used Ms. Pac-Man. The supplied script defaults to Breakout, so set the environment explicitly to choose another game.

## Running

Use a Python version with `distutils`, PyTorch, NumPy, Gymnasium with Atari support, Stable-Baselines3 and TensorBoard. Use compatible environment IDs for your Atari installation and provide the game data separately.

```bash
python3 dqn_atari.py --help
python3 dqn_atari.py --env-id MsPacmanNoFrameskip-v4
```

The example uses the legacy Gymnasium ID from the course environment. Review replay buffer capacity and training length before starting. No ROMs, videos or model weights are included.
