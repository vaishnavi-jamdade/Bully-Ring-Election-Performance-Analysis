# Bully-Ring-Election-Performance-Analysis
Performance analysis of Bully and Ring leader election algorithms under different node failure conditions using simulation and comparative performance metrics. 

# Performance Analysis of Bully and Ring Leader Election Algorithms

## 📌 Project Overview

This project presents an experimental performance comparison of two leader-election algorithms used in distributed systems: the Bully Algorithm and a token-collection Ring Algorithm.

A discrete-event simulation dataset is analysed to understand how system size and pre-election crash-stop node failures affect communication overhead, election completion time, and election correctness. The analysis uses paired experimental scenarios and statistical comparisons to study the trade-offs between the two evaluated algorithm implementations.

The project is based on a Python analysis notebook and a CSV dataset containing 1,000 algorithm-level records.

---

## 🎯 Objectives

- Implement and evaluate the Bully and token-collection Ring leader-election approaches represented in the supplied experiment dataset.
- Compare the total message transmission attempts of both algorithms.
- Examine how increasing the number of nodes affects message overhead and election time.
- Study the effect of different pre-election node-failure rates.
- Analyse the effect of coordinator-node failure.
- Verify whether each algorithm elects the highest-ID surviving node.
- Compare zero-failure Bully message counts with the theoretical calculations included in the analysis.
- Generate statistical comparison tables and performance graphs.

---

## 🔬 Research Question

- RQ1	How does the number of nodes affect message and election-time overhead?
- RQ2	How do pre-election node-failure rates affect the message count and election      time of both algorithms?
- RQ3	What is the impact of a pre-election coordinator-node failure?
- RQ4	Do the empirical measurements match the closed-form expectations for the          zero-failure Bully case?

---

## 📊 Parameters
- Algorithms	Bully and token-collection Ring
- Number of nodes	5, 10, 20, 50, 100
- Node-failure rates	0%, 10%, 20%, 30%, 40%
- Repetitions	20 per node-count and failure-rate configuration
- Configurations	5 node sizes × 5 failure rates = 25
- Scenarios	25 × 20 = 500 paired scenarios
- Algorithm-level records	500 per algorithm; 1,000 total
- Failure model	Pre-election crash-stop
- Network message delay	Uniformly sampled from 5–15 ms, as specified in the paper
- Timeout	40 ms
- Randomisation	Seeded paired scenarios

The dataset contains the following parameters:

1. record_id	    Unique record number
2. algorithm	    Algorithm name: Bully or Ring
3. nodes	        Total number of nodes in the system
4. failure_rate	Configured node-failure rate, represented as a fraction (0.0–0.4)
5. failed_nodes	Number of nodes that failed before election run	Repetition number
6. seed	        Random seed for the paired scenario
7. failure_condition	Failure scenario description
8. coordinator_failed	Indicates whether the coordinator node failed
9. initiator_id	   Node identifier that initiates the election
10. elected_leader	   Leader selected by the algorithm
11. expected_leader	   Expected highest-ID surviving node
12. election_success	Indicates whether the election succeeded
13. messages	       Total message transmission attempts
14. msg_election	   ELECTION message/token attempts
15. msg_ok	           OK response attempts
16. msg_coordinator	COORDINATOR announcement attempts
17. messages_to_failed	Transmission attempts directed to failed nodes
18. timeouts	Number of timeout events
19. election_rounds	Number of election rounds
20. election_time_ms	Simulated election completion time in milliseconds
21. messages_per_active_node	Message attempts per active node
22. time_per_active_node_ms	Election time per active node
23. failed_ids	Identifiers of failed nodes

---

## 🧪 Experimental Setup

Node sizes
The experiment evaluates five system sizes:
- 5 nodes
- 10 nodes
- 20 nodes
- 50 nodes
- 100 nodes
Failure rates
Each node size is tested at five pre-election failure rates:
- 0% — no-failure baseline
- 10%
- 20%
- 30%
- 40%
Each of the 25 combinations is repeated 20 times. Both algorithms are evaluated using paired scenario seeds to support like-for-like comparisons.

---

## 📈 Performance Metrics

The project examines the following performance and correctness measures:
1. Total message transmission attempts (messages): Total attempted transmissions, including attempts directed to crashed nodes.
2. Election completion time (election_time_ms): Simulated time from election initiation until the coordinator announcement is complete.
3. Timeouts (timeouts): Number of timeout events caused by unavailable nodes or unanswered messages.
4. Election rounds (election_rounds): Number of rounds recorded for an election.
5. Election success (election_success): Whether the election completes successfully.
6. Leader correctness: Whether elected_leader matches expected_leader.
7. Messages per active node (messages_per_active_node): Message attempts normalised by the number of active nodes.
8. Time per active node (time_per_active_node_ms): Election time normalised by the number of active nodes.

---

## 🗂️ Project Structure

```text
Bully-Ring-Leader-Election/
│
├── BRCode.ipynb
├── Final_csv.csv
├── README.md
├── requirements.txt
│
├── results/
│   ├── fig2_msg_vs_n_f0.png
│   ├── fig3_time_vs_n_f20.png
│   ├── fig4_msg_vs_f_n50.png
│   └── fig5_time_vs_f_n50.png
│
└── Research_Paper.pdf
```

---

## 🛠️ Technologies Used

- Python 3 — programming language used for the analysis.
- Google Collab — interactive notebook environment.
- NumPy — numerical operations and array calculations.
- Pandas — CSV loading, data filtering, grouping, and tabular summaries.
- SciPy — statistical tests and effect-size-related calculations.
- Matplotlib — generation of performance graphs.
- CSV — storage format for the experimental dataset.
- Git and GitHub — source-code and project version control.

---

## 📚 Algorithms

## Bully Algorithm
The Bully Algorithm uses unique node identifiers. When a node starts an election, it sends ELECTION messages to nodes with higher identifiers. A live higher-ID node responds with an OK message and starts its own election if it has not already done so. The highest-ID surviving node eventually declares itself the coordinator and sends COORDINATOR messages to lower-ID nodes.

Messages tracked: ELECTION, OK, and COORDINATOR.
## Token-Collection Ring Algorithm
In the evaluated Ring variant, nodes are arranged in a logical ring. An ELECTION token circulates through the live nodes and collects their identifiers. The maximum live identifier is selected as the leader. A COORDINATOR token then makes a second traversal to announce the selected leader.

When a successor has crashed, the sender records a failed transmission attempt, waits for the configured timeout, and tries the next ring position.

Messages tracked: ELECTION token and COORDINATOR announcement.

---

## 📊 Analysis

- Zero-failure theoretical verification: Compares Bully ELECTION, OK, COORDINATOR, and total message counts with the closed-form calculations for zero-failure cases.
- Failed-node configuration summary: Creates a table of failed-node counts across node sizes and failure rates.
- Election correctness summary: Counts successful and failed elections, agreement violations, incorrect coordinator selections, and success rates for both algorithms.
- Paired comparison across 25 configurations: Compares message attempts and election times for Bully and Ring using paired t-tests or Wilcoxon signed-rank tests, depending on the normality check. Bonferroni-adjusted p-values and effect-size estimates are reported.
- Coordinator-failure comparison: Compares the two algorithms in scenarios where the coordinator is marked as failed.
- Performance plots: Generates four figures with means and standard-deviation error bars.

---

## 🚧 Project Status

* [x] Dataset preparation
* [x] Algorithm implementation
* [x] Performance analysis
* [x] Visualization
* [ ] Final research paper
* [ ] Final experimental validation

---

## 👩‍💻 Author

**Vaishnavi Jamdade**

M.Tech — Information Technology

---

## 📄 Research Paper

The research paper for this project is included in the `paper/` directory.

---

## ⚠️ Note

The experimental results are based on simulation and the generated dataset. Results may vary depending on the random seed, network configuration, node failure conditions, and execution environment.

