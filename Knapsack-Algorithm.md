The Knapsack Algorithm is a classic optimization problem aiming to maximize value while staying within resource constraints. It is a brute-force algorithm that tries out every possible solution. 

**PROs:**
   * Accuracy: It is guaranteed to provide the best schedule.

**CONs:**
   * Efficiency: The time consumed is not ideal deal to the fact that the algorithm tries every possible solution.

**Experiment:**
|  Number of Tasks  |    Time Taken    | 
|:-----------------:|:----------------:|
| 17                | More than 5 min  |
| 30                | More than 1 hour |
| 50                | Not tested       |

Since the time consumed for the knapsack algorithm grows exponentially, we believe that the time taken for 50 tasks would be unacceptable for our project. Therefore, we opted to explore alternative approaches better suited to our problem's scale and complexity.