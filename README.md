# Tic-Tac-Toe AI using Reinforcement Learning

## Project Overview

This project implements an intelligent Tic-Tac-Toe AI using Reinforcement Learning and the Q-Learning algorithm. The AI learns to make better decisions by playing multiple games, receiving rewards and penalties based on the outcomes.

The project demonstrates how an agent can learn optimal actions through repeated interactions with its environment.

## Objectives

- Build a Tic-Tac-Toe game environment using Python.
- Implement the Q-Learning algorithm.
- Apply the epsilon-greedy exploration strategy.
- Train the AI agent over 20,000 episodes.
- Evaluate the agent against different opponents.
- Visualize the learning progress and performance.
- Enable human-versus-AI gameplay.

## Technologies Used

- Python
- NumPy
- Matplotlib
- Google Colab
- Reinforcement Learning
- Q-Learning

## Reinforcement Learning Concepts

| Concept | Description |
|---|---|
| Agent | AI player that learns the game |
| Environment | Tic-Tac-Toe game board |
| State | Current board configuration |
| Action | Available position on the board |
| Reward | Feedback received after an action |
| Q-Table | Stores estimated action values |

## Algorithm: Q-Learning

The project uses Q-Learning, a model-free Reinforcement Learning algorithm.

The agent learns through an epsilon-greedy strategy, balancing exploration and exploitation.

### Reward System

| Game Outcome | Reward |
|---|---:|
| AI Wins | +1 |
| AI Loses | -1 |
| Draw | +0.2 |
| Game Continues | 0 |

## Training Configuration

| Parameter | Value |
|---|---:|
| Learning Rate (Alpha) | 0.1 |
| Discount Factor (Gamma) | 0.9 |
| Initial Epsilon | 1.0 |
| Epsilon Decay | 0.9995 |
| Minimum Epsilon | 0.01 |
| Training Episodes | 20,000 |

## Project Features

- Tic-Tac-Toe game environment.
- Q-Learning agent implementation.
- Automated AI training.
- Random opponent evaluation.
- Strategic opponent evaluation.
- Performance comparison graphs.
- Learning progress visualization.
- Human-versus-AI gameplay.
- Q-Table saving and loading.

## Evaluation

The trained AI is evaluated against two types of opponents:

1. **Random Opponent:** Selects moves randomly from available positions.
2. **Strategic Opponent:** Uses winning moves, blocking strategies, centre preference and corner preference.

The evaluation includes win rate, loss rate and draw rate.

## Project Structure

```text
tic-tac-toe-reinforcement-learning/
│
├── Tic_Tac_Toe_RL.ipynb
├── tic_tac_toe_qtable.pkl
├── README.md
└── requirements.txt
```

## Installation and Usage

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/tic-tac-toe-reinforcement-learning.git
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Open the notebook

Open `Tic_Tac_Toe_RL.ipynb` using Google Colab or Jupyter Notebook.

### 4. Run the notebook

Execute the cells in sequence to train, evaluate and play against the AI.

The trained Q-Table is available in `tic_tac_toe_qtable.pkl`.

## Future Enhancements

- Implement Deep Q-Networks (DQN).
- Introduce self-play training.
- Improve performance against optimal opponents.
- Develop an interactive graphical user interface.
- Explore advanced Reinforcement Learning techniques.

## Conclusion

This project demonstrates the application of Reinforcement Learning in game-playing environments. Using Q-Learning, the AI learns from repeated experiences and improves its decision-making through rewards and penalties.

It provides practical experience in Reinforcement Learning, algorithm implementation, model evaluation and performance visualization.

---

**Project Domain:** Artificial Intelligence and Machine Learning  
**Subdomain:** Reinforcement Learning

<img width="318" height="420" alt="image" src="https://github.com/user-attachments/assets/1d110d48-41d5-4be2-a998-474554b3f6b6" />
