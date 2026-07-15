# 🧠 The Shelby Trap: Model-Free vs Model-Based Reinforcement Learning

This project implements the famous Daw Two-Step Task, a behavioral paradigm widely used in computational neuroscience and reinforcement learning to distinguish between habitual (model-free) and goal-directed (model-based) decision making.

The environment consists of a two-step Markov Decision Process where rare transitions create a deceptive learning signal. Through the "Shelby Trap", the project demonstrates how standard tabular Q-Learning can incorrectly assign credit to actions that only accidentally lead to reward.

The implementation includes:

* Custom Two-Step MDP environment
* Tabular Q-Learning agent
* Forced rare-transition behavioral probe
* Model-Based value computation using transition probabilities
* Hybrid Model-Free + Model-Based decision system
* Dyna-Q world-model planning agent
* Mathematical analysis of Bellman update limitations
* Visualization of learning dynamics and decision behavior

This project connects reinforcement learning with concepts from cognitive science, neuroscience, and human decision making, illustrating how intelligent agents can move beyond simple reward caching toward planning-based reasoning.
