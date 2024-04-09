EDF algorithm is an abbreviation for the Earliest Deadline First Algorithm. Just as what is being called in its name, tasks with the earliest deadline would be considered first in order to achieve as much as tasks possible. In our case, we also introduce the concept of priority. We run the EDF algorithm only on tasks that have the same level of priority. As a result, low-priority tasks would only be considered when it is impossible to feat more high-priority tasks.

**PROs:**
   * Fast

**CONs:**
   * Does not guarantee the best solution

**Experiment:**

For all scenarios given by the CSA advisors, we reach an accuracy(fitting rate) of 95% and the algorithm always takes less than 2s.