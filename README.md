# Reinforcement Learning with PPO using Stable-Baselines3

## Overview

This project demonstrates how to train reinforcement learning agents using the **Proximal Policy Optimization (PPO)** algorithm from **Stable-Baselines3** on two classic OpenAI Gymnasium environments:

* **CartPole-v1**
* **LunarLander-v3**

The project includes the complete workflow:

* Environment setup
* PPO model training
* Automatic evaluation during training
* Early stopping when the environment is solved
* Model checkpointing
* Policy evaluation
* Gameplay video recording

---

## Features

* PPO implementation using Stable-Baselines3
* Parallel environment training for faster learning
* Automatic evaluation callback
* Early stopping based on reward threshold
* Best model checkpoint saving
* Final model saving
* Video recording of trained agents
* Compatible with Google Colab

---

## Environments

### 1. CartPole-v1

**Objective**

Balance a pole attached to a moving cart for as long as possible.

**Reward Threshold**

* Target Reward: **500**

**Training Configuration**

* Algorithm: PPO
* Policy: MLP
* Parallel Environments: 4
* Learning Rate: 3e-4
* Batch Size: 64
* Training Timesteps: 500,000 (or until solved)

---

### 2. LunarLander-v3

**Objective**

Safely land a spacecraft between the designated landing flags.

**Reward Threshold**

* Target Reward: **200**

**Training Configuration**

* Algorithm: PPO
* Policy: MLP
* Parallel Environments: 8
* Learning Rate: 3e-4
* Batch Size: 64
* Gamma: 0.999
* GAE Lambda: 0.98
* Entropy Coefficient: 0.01
* Epochs: 4
* Training Timesteps: 1,500,000 (or until solved)

---

## Project Workflow

1. Install required dependencies.
2. Create vectorized training environments.
3. Create evaluation environment.
4. Train PPO agent.
5. Evaluate periodically during training.
6. Stop automatically when reward threshold is reached.
7. Save the best-performing model.
8. Evaluate the trained agent.
9. Record a gameplay video.

---

## Project Structure

```text
.
├── RLonline.py
├── best_model_cartpole/
├── best_model_lunarlander/
├── logs_cartpole/
├── logs_lunarlander/
├── cartpole_video/
├── lunarlander_video/
└── README.md
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/your-repository.git
cd your-repository
```

Install dependencies:

```bash
pip install gymnasium stable-baselines3 shimmy pyvirtualdisplay
```

For LunarLander:

```bash
pip install "gymnasium[box2d]"
```

---

## Running the Project

Execute the script:

```bash
python RLonline.py
```

Or upload the notebook/script to **Google Colab** and run each section sequentially.

---

## Output

The project generates:

* Trained PPO models
* Best model checkpoints
* Evaluation results
* Gameplay videos (.mp4)
* Training logs

---

## Libraries Used

* Python
* Gymnasium
* Stable-Baselines3
* PyTorch
* PyVirtualDisplay
* NumPy
* FFmpeg

---

## PPO Algorithm

Proximal Policy Optimization (PPO) is a policy-gradient reinforcement learning algorithm that improves training stability by limiting large policy updates. It is widely used because it offers an effective balance between performance, sample efficiency, and implementation simplicity.

---

## Future Improvements

* TensorBoard integration
* Hyperparameter tuning with Optuna
* Support for additional Gymnasium environments
* Training performance visualization
* Custom reinforcement learning environments
* Comparison with DQN, A2C, and SAC algorithms

---

## Acknowledgements

* OpenAI Gymnasium
* Stable-Baselines3
* PyTorch

---

## License

This project is intended for educational and research purposes. Feel free to modify and extend it for your own reinforcement learning experiments.
