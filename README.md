# AI-Driven-DC-Operations-Simulation-
# AI-Driven Distribution Center Simulation
### Python | SimPy | Reinforcement Learning (Q-Learning)

## Problem
Distribution center managers make staffing and routing 
decisions manually. Wrong decisions under variable 
demand cause late shipments and revenue loss.

## Solution
Built a discrete event simulation of a DC and trained 
a Q-Learning agent to autonomously optimise staffing 
and order routing every 5 minutes during a shift.

## Three Approaches Compared
| Approach | Orders/Shift | On-Time % | Annual Revenue |
|---|---|---|---|
| Baseline (No Agent) | 57 | 86.8% | $4,874/shift |
| Rule-Based Agent | 58 | 86.4% | $4,935/shift |
| RL Agent (Q-Learning) | 59 | 86.5% | $5,030/shift |

**RL Agent generates $46,920 more annual revenue than baseline**

## Key Components
- **Simulation**: SimPy discrete event simulation
- **RL Agent**: Q-Learning with epsilon-greedy exploration
- **State Space**: 5 variables — picker/packer utilization, 
  queue lengths, time of shift
- **Actions**: Add/remove picker, add/remove packer, 
  express routing
- **Reward**: +10 per on-time order, -20 per late order, 
  queue penalties

## How to Run
pip install simpy numpy pandas matplotlib
python dc_agent.py

## Results
- Q-table converged after ~300 training shifts
- 28 unique states explored
- Agent learns peak-hour staffing patterns automatically
