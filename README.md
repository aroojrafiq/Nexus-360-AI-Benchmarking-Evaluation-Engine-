Nexus 360: AI Benchmarking & Evaluation Engine 🧠🚀

Nexus 360 is an advanced Artificial Intelligence benchmarking framework designed to evaluate, contrast, and visualize the performance of diverse search paradigms against exponentially scaling Constraint Satisfaction Problems (CSPs). Using multi-level Sudoku as the mathematical environment, the engine tracks computational efficiency, node exploration, and backtracking limits across a $6.67 \times 10^{21}$ combinatorial state space.

🌟 Key Features

Algorithmic Race Arena: A multi-threaded execution environment allowing two distinct AI agents to solve identical CSP states simultaneously.

Live Algorithmic Heatmaps: Asynchronous UI hooks render a thermal map of algorithm traversal in real-time, visually exposing local minima traps and backtracking hotspots.

Automated Batch Benchmarking: Generates comprehensive performance telemetry (CPU Time, Nodes Explored, Cost Reversals) across four dynamically scaled difficulty levels.

Mathematical Uniqueness Guarantee: The recursive board generator validates states using forward-checking to ensure all test environments maintain exactly one valid goal state.

⚙️ AI Paradigms Implemented

The system evaluates algorithms across the spectrum of AI methodologies:

Uninformed Search (Baseline Backtracking): Pure Depth-First Search (DFS) implementation utilizing deep-cloning for pristine domain state restoration during reversals.

Constraint Propagation (Forward Checking): Immediate peer-domain pruning to eliminate infeasible state branches early.

Informed Search (MRV + AC-3): A highly optimized deterministic solver utilizing Minimum Remaining Values (MRV) and Degree heuristics, paired with a true Double-Ended Queue (deque) for deep AC-3 transitive arc consistency.

Stochastic Local Search (Simulated Annealing): Navigates the state space using thermodynamic cooling schedules ($P = e^{-\frac{\Delta E}{T}}$) to escape local minima without exhaustive tree traversal.

Meta-Heuristics (Genetic Algorithm): An evolutionary approach utilizing population fitness functions, row-based crossover, and mutation to biologically converge on a zero-conflict state.

🏗️ System Architecture

Built with a strict separation of concerns, the engine mirrors professional-grade analytical software:

/core: Manages the mathematical CSP domain (Board, Cell) and telemetry state (MetricsTracker).

/solvers: Implements the Strategy Pattern. All algorithms inherit from a polymorphic BaseSolver interface.

/generator: Handles dynamic puzzle initialization and rigorous constraint validation.

/ui: A CustomTkinter dashboard leveraging thread-safe data queues and after() hooks to prevent MainLoop blocking during intense O(b^m) computations.

🚀 Installation & Usage

Prerequisites: Python 3.10+

Clone the repository:

git clone [https://github.com/yourusername/nexus-360-ai.git](https://github.com/yourusername/nexus-360-ai.git)
cd nexus-360-ai


Install dependencies:

pip install customtkinter matplotlib


Launch the Benchmarking Dashboard:

python main.py


Generate Academic Performance Graphs (Optional):

python generate_charts.py


🧠 Technical Highlights for Reviewers

True Arc Consistency: Implementation of AC-3 goes beyond basic forward-checking by re-queueing inbound arcs, achieving global consistency.

Concurrency: Solvers execute in isolated daemon threads, yielding state-clones to the GUI thread for seamless, non-blocking visual rendering.

Memory Management: UI metric labels are instantiated once and mutated via dictionary reference, eliminating GUI memory leaks during 100,000+ iteration stochastic runs.

Developed as a Complex Computing Problem (CCP) Capstone
