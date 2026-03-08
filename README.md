# Multi-Agent Coin Collection Game (AI Project)

An **Artificial Intelligence simulation** where multiple autonomous agents compete and cooperate to collect coins in a grid environment.

The agents use different decision-making strategies including **Greedy Search, Cooperative Strategy, and Reinforcement Learning (Q-Learning)** to maximize their rewards.

The project is implemented using **Python and Pygame** and visually demonstrates how intelligent agents behave in a competitive environment.

---

# Project Information

**Course:** AI2002 – Artificial Intelligence Lab

**Project Title:** Multi-Agent Coin Collection Game

### Group Members

Muhammad Bilal — 23F-6032
Ahad Khan — 23F-3074
Amina Naveed — 23F-3079

---

# Project Overview

The system simulates a **grid-based environment** where three autonomous agents attempt to collect coins placed randomly on the map.

Each agent follows a different AI strategy:

• Greedy Agent – selects the nearest coin using distance heuristics
• Cooperative Agent – avoids targeting the same coin as other agents
• Learning Agent – learns optimal movements using Q-Learning

The agents must navigate the environment while avoiding walls and competing for limited resources.

---

# Technologies Used

* Python
* Pygame (Game rendering and environment)
* NumPy (Distance calculations and arrays)
* Random module (Exploration behavior)

---

# AI Strategies Implemented

## Greedy Agent

The greedy agent always selects the **nearest coin** using Manhattan distance.

Strategy behavior:

* Calculates distance to all coins
* Selects the closest coin
* Moves toward the target

---

## Cooperative Agent

The cooperative agent tries to **avoid conflicts with other agents**.

Strategy behavior:

* Evaluates coins selected by other agents
* Chooses a coin that is not already targeted
* Falls back to greedy if no free coin is available

---

## Learning Agent (Q-Learning)

The learning agent improves its behavior using **Reinforcement Learning**.

Concepts used:

* State → relative position to the coin
* Actions → move Up, Down, Left, Right
* Reward → based on movement effectiveness

Reward system:

* +10 → moving closer to coin
* −5 → moving away from coin
* −10 → hitting a wall
* −1 → step penalty

The Q-Table is updated using the Q-Learning formula:

Q(s,a) = Q(s,a) + α (reward + γ max(Q(s',a')) − Q(s,a))

Where:

α = learning rate
γ = discount factor

---

# Simulation Features

* Multi-agent environment
* Real-time visualization
* Coin collection mechanics
* Randomly generated walls
* Particle effects
* Sound effects
* Score tracking dashboard

---

# Environment Details

Grid Size: 18 × 18
Cell Size: 40 pixels
Coins: Randomly generated
Walls: Random obstacles placed in environment

---

# How to Run the Project

### 1 Install dependencies

```bash
pip install pygame numpy
```

### 2 Run the simulation

```bash
python main.py
```

### 3 Start Simulation

Press **SPACE** to start the game.

---

# Game Controls

SPACE → Start simulation
R → Reset simulation
ESC → Exit program

---

# Learning Outcomes

This project demonstrates important AI concepts such as:

* Autonomous agent behavior
* Greedy search strategy
* Cooperative decision making
* Reinforcement learning (Q-Learning)
* Multi-agent systems

---

# Future Improvements

* More advanced reinforcement learning
* Neural network based agents
* Multi-agent communication
* Larger environments
* Dynamic obstacles

---

# Author

Muhammad Bilal
Software Engineering Student
