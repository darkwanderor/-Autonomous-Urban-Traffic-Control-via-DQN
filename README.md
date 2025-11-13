# Deep Reinforcement Learning for Adaptive Traffic Signal Control

This project implements a Deep Q-Network (DQN) agent to autonomously manage a complex, four-way urban intersection simulated in **SUMO (Simulation of Urban MObility)**. The agent's goal is to optimize traffic flow by minimizing vehicle waiting times and maximizing throughput, learning an optimal control policy directly from environmental feedback.

This implementation serves as a foundational component for larger-scale analysis of urban mobility, providing a robust single-agent baseline that can be extended to Multi-Agent Reinforcement Learning (MARL) systems for network-level traffic management.

## 🏁 Project Objective

The core objective is to replace a static, pre-timed traffic light controller with an intelligent agent that can adapt to dynamic, real-time traffic conditions. By processing the current state of the intersection (vehicle positions, velocities, and signal phase), the agent learns to make optimal decisions, directly contributing to research on the impact of autonomous systems in urban environments.

## 🛠️ Technical Architecture

The system is composed of three main Python scripts:

* **`generator.py`**: Handles the SUMO simulation environment. It generates the `input_routes.rou.xml` file with probabilistic vehicle arrivals and, most importantly, provides the `getState()` function.
* **`model.py`**: Defines the `DQNAgent` class using Keras. This includes the neural network architecture, the experience replay buffer (`remember`), and the learning function (`replay`).
* **`traffic_light_control.py`**: The main training script. It initializes the agent and the SUMO environment, runs the simulation episodes, calculates rewards, and orchestrates the agent's learning process.

### 1. State Representation

To make informed decisions, the agent receives a state comprised of three distinct inputs:

1.  **Vehicle Position Matrix (12x12x1)**: A discrete grid representing the lanes approaching the intersection. A '1' indicates the presence of a vehicle in that cell.
2.  **Vehicle Velocity Matrix (12x12x1)**: A grid of the same dimensions containing the normalized speed of the vehicle in each corresponding cell.
3.  **Current Phase Vector (2x1)**: A one-hot encoded vector indicating the currently active traffic light phase (e.g., `[1, 0]` for horizontal green, `[0, 1]` for vertical green).

### 2. Neural Network Model

The DQN agent uses a multi-input Keras model. The two 12x12 grid inputs (position and velocity) are processed by separate **Convolutional Neural Network (CNN)** branches to extract spatial features from the traffic state. The current phase vector is flattened. These processed features are then **concatenated** and passed through a series of Dense layers to estimate the Q-value for each possible action.


### 3. Action & Reward

* **Action Space**: The agent has two discrete actions:
    * **Action 0**: Switch to (or maintain) the phase favoring horizontal traffic.
    * **Action 1**: Switch to (or maintain) the phase favoring vertical traffic.
* **Reward Function**: The reward is calculated at each decision step to optimize for flow:
    * `reward = (vehicles_passed_this_step) - (vehicles_halted_this_step)`
    This simple yet effective function encourages the agent to maximize throughput (clearing vehicles) while penalizing decisions that cause congestion (increasing halted vehicles).

## 📈 Results & Simulation

The agent is trained over numerous episodes, progressively improving its policy.

* **Left Image:** The SUMO-GUI environment showing the agent managing dynamic traffic.
* **Right Image:** A snapshot of the training logs, showing the reduction in total vehicle waiting time per episode.

| SUMO Simulation in Action | Training Progress (Total Wait Time) |
| :---: | :---: |
| ![SUMO Simulation](images/simulation.png) | ![Training Logs](images/logs.png) |

## 🚀 Installation & Usage

### Prerequisites

* **Python 3.7+**
* **SUMO (Simulation of Urban MObility)**: This is a required system dependency and **must be installed separately** from the Python packages. Please follow the official [SUMO installation guide](https://sumo.dlr.de/docs/Installing/index.html).
    * Ensure the `SUMO_HOME` environment variable is set correctly.

### Running the Simulation

1.  Clone the repository:
    ```bash
    git clone [https://github.com/darkwanderor/-Autonomous-Urban-Traffic-Control-via-DQN.gitt](https://github.com/darkwanderor/-Autonomous-Urban-Traffic-Control-via-DQN.git)
    cd Autonomous-Urban-Traffic-Control-via-DQN
    ```

2.  Install Python dependencies:
    ```bash
    pip install -r requirements.txt
    ```

3.  Run the training simulation:
    ```bash
    python traffic_light_control.py
    ```
    * To run with the SUMO graphical interface, use the `--nogui` flag in `traffic_light_control.py` (or modify the default in the script).

## 🔬 Future Research & COeXISTENCE

This project serves as a robust baseline for investigating more complex scenarios relevant to the **COeXISTENCE of human and autonomous drivers**:

* **Multi-Agent Reinforcement Learning (MARL)**: The single-agent model can be extended to a network of intersections. Each traffic light can be an independent agent, learning to cooperate or compete, which can be modeled using Game Theory and MARL algorithms to find network-level equilibria.
* **Integration with Connected Autonomous Vehicles (CAVs)**: The state representation can be dramatically enhanced by incorporating V2I (Vehicle-to-Infrastructure) communication, allowing CAVs to transmit their intended routes and destinations to the traffic light agent for more proactive control.
* **Human-in-the-Loop Analysis**: This environment is ideal for simulating mixed-autonomy traffic (human-driven + CAVs) to analyze the impact of intelligent infrastructure on human driver behavior (e.g., changes in route choice, gap acceptance, or frustration levels).
* **Framework Migration**: As a next step, the agent logic could be migrated to advanced MARL frameworks like **torchRL** to leverage its state-of-the-art algorithms and modular environment wrappers for more complex, large-scale experiments.