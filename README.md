# COLE Optimizer: Adaptive Plateau-Aware Optimization Algorithm

## Overview
COLE (Convergence Optimization with Learning-rate Enhancement) is a novel optimization algorithm built upon the Adam optimizer. It introduces a self-regulating learning rate decay mechanism that dynamically adapts during training.

The optimizer is specifically designed to address stagnation issues (plateaus) in optimization by incorporating rolling window plateau detection and patience-based learning rate decay.

---

## Motivation
Many optimization algorithms suffer from:
- Oscillation and overshooting near minima  
- Inefficient handling of plateaus  
- Static or poorly timed learning rate decay  

COLE addresses these limitations by introducing a mechanism to detect stagnation and adjust the learning rate only when necessary, enabling smoother and more stable convergence.

---

## Key Innovations

### 1. Rolling Window Plateau Detection
A fixed-size rolling window stores recent loss values and continuously updates with each iteration. Plateau detection is based on the relative improvement of the current loss compared to the worst value in this window.

This ensures:
- Focus on recent training behavior  
- Robust detection of stagnation  
- Reduced sensitivity to noise  

---

### 2. Patience-Based Learning Rate Decay
Instead of reducing the learning rate at fixed intervals, COLE introduces a patience parameter:
- Tracks consecutive stagnation steps  
- Triggers decay only after sustained plateau detection  

This prevents premature or unnecessary learning rate reductions.

---

## Algorithm Summary

COLE extends Adam by integrating adaptive learning rate decay:

1. Compute gradients  
2. Update rolling loss window  
3. Detect plateau using improvement threshold  
4. Increment patience counter if stagnation detected  
5. Reduce learning rate when patience threshold is exceeded  
6. Perform Adam-based parameter updates  

---

## Hyperparameters

| Parameter | Description | Default Value |
|----------|------------|--------------|
| η₀ | Initial learning rate | 0.01 |
| β₁ | First moment decay | 0.9 |
| β₂ | Second moment decay | 0.999 |
| ε | Numerical stability constant | 1e-8 |
| W | Rolling window size | 100 |
| ε_plateau | Plateau threshold | 5e-4 |
| P | Patience | 25 |
| δ | Learning rate decay factor | 0.7 |

---

## Comparison with Existing Optimizers

- **Adam**: COLE builds upon Adam by adding adaptive learning rate control  
- **SGD with Momentum**: COLE avoids overshooting through adaptive scaling  
- **RMSprop**: COLE improves stability by avoiding continuous decay  

---

## Experimental Evaluation

COLE was evaluated on three benchmark problems:

### 1. Quadratic Function Optimization
- Comparable performance to SGD with Momentum  
- More stable than RMSprop, which failed to converge in some cases  

### 2. Rosenbrock Function
- Performs similarly to SGD with Momentum  
- Slightly slower than Adam due to complex curvature handling  

### 3. MNIST Neural Network Training
- Achieved highest accuracy: **95.9% ± 0.2%**  
- Demonstrated lower variance and more stable convergence  

(Refer to detailed graphs and plots in the report notebook.)

---

## Installation

Clone the repository:
git clone https://github.com/your-username/cole-optimizer.git
cd cole-optimizer

Install dependencies:
pip install -r requirements.txt

---

## Usage

1. Open the Jupyter notebook:
2. Run:
3. Modify parameters such as:
- Learning rate  
- Patience  
- Window size  

4. Observe:
- Loss convergence  
- Learning rate adaptation  
- Performance comparisons  

---

## Project Structure
cole-optimizer/
│── COLE code_report.ipynb
│── COLE_Report.pdf
│── README.md
│── requirements.txt

---

## Applications
- Deep learning model training  
- Non-convex optimization problems  
- Neural network optimization  
- Adaptive learning systems  

---

## Future Work
- Adaptive decay factor instead of fixed decay  
- Comparison with modern optimizers  
- Application in reinforcement learning  
- Testing across diverse datasets  

---

## Conclusion
COLE introduces a practical and effective improvement over existing optimizers by addressing plateau-related inefficiencies. Its combination of rolling window detection and patience-based decay leads to more stable and reliable convergence across multiple tasks.

---

## References
- Kingma & Ba, "Adam: A Method for Stochastic Optimization"
- Liu et al., "Improved Analysis of SGD with Momentum"
- Additional references listed in the project report
