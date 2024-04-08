<table>
  <tr>
    <td>Algorithms</td>
    <td colspan="2">Time Consumed</td>
    <td>Relative Accuracy (Fitting Rate)</td>
  </tr>
  <tr>
    <td></td>
    <td>30 Tasks</td>
    <td>50 Tasks</td>
    <td></td>
  </tr>
  <tr>
    <td>Knapsack Algorithm</td>
    <td>More than 1 hour</td>
    <td>Not measured</td>
    <td>100%</td>
  </tr>
  <tr>
    <td>Genetic Algorithm(with 10000 generations)</td>
    <td>10s</td>
    <td>60s</td>
    <td>80%-90%</td>
  </tr>
  <tr>
    <td>EDF Algorithm</td>
    <td>Less than 1s</td>
    <td>2s</td>
    <td>95%</td>
  </tr>
</table>

Relative accuracy, in our context, is defined by comparing our solution’s performance to that of the Knapsack algorithm. This measure indicates how closely our solution aligns with the best solution provided by the Knapsack algorithm (due to the properties of Knapsack Algorithm, it would only provide the best solution). It serves as a benchmark for evaluating our solution’s effectiveness in addressing problems.

We dropped knapsack algorithm because the time taken for the algorithm is inacceptable. For genetic algorithm, although we can lower the number of generations in order to reduce the time consumed, but the fitting rate would be lower as well. Aiming on a fitting rate of more than 80%, we thought that EDF aligns better with the project requirements.