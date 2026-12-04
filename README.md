# Applied AI & Machine Learning — Implementations & Experiments

A collection of foundational Artificial Intelligence and Machine Learning implementations built in **Python**, **NumPy**, and **Pygame**, covering state-space search, adversarial game agents, probabilistic inference, statistical regression, and multi-layer neural networks.

> **Academic Integrity Note:** Because these modules were developed as part of university coursework (SFSU, Spring 2026), raw assignment source code is kept private to respect institutional academic integrity guidelines. Full code walkthroughs and live demonstrations are available upon request during technical interviews.

---

## Core Modules & Technical Highlights

### 1. State-Space Search & Adversarial Game AI
* **Uninformed & Backtracking Search:** Implemented recursive and iterative Depth-First Backtracking, Breadth-First Search (`BFSSearch`), and Depth-First Search (`DFSSearch`) with visited-state pruning to solve classic state-space problems (Three Jugs Problem) and benchmark node expansion vs. path optimality.
* **Adversarial Game Playing (Coin Line Game):** Built interactive AI decision logic paired with a **Pygame** graphical interface to evaluate optimal turn-based strategies.

### 2. Bayesian Networks & Exact Inference
* **Probabilistic Modeling:** Implemented Conditional Probability Tables (CPTs), topological variable ordering across Directed Acyclic Graphs (DAGs), joint probability calculations, and exact inference by enumeration (`P(Query | Evidence)`).

### 3. Curve Fitting & Statistical Regression
* **Distribution Modeling:** Built linear and polynomial regression pipelines in **NumPy**, evaluating training vs. validation Mean Squared Error (MSE) across model complexities to diagnose underfitting and overfitting.

### 4. Decision Trees & Model Benchmarking
* **Tabular Classification:** Evaluated entropy/information gain splitting criteria, tree depth regularization, and cross-validation accuracy across real datasets against probabilistic and neural baselines.

### 5. Multi-Layer Neural Networks (NumPy)
* **Forward Propagation from Scratch:** Constructed multi-layer perceptron (MLP) architectures in **NumPy** using **ReLU** hidden activations and output-layer scoring to trace matrix-level forward propagation.

---

## Tech Stack
* **Language:** Python 3
* **Libraries:** NumPy, Pygame, Matplotlib, Pandas, Scikit-Learn
