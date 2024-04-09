The Genetic Algorithm does not guarantee to give the best solution, but the solution offered would always be reasonable. In genetic algorithm, a population of potential solutions, which are generated using random, evolves over time according to the principles of natural selection, crossover and mutation.

**PROs:**
   * Time consumed and accuracy adjustable according to the number of generations, more generations end up with higher accuracy and more time consumed

**CONs:**
   * Does not guarantee the best solution

**Experiment:**

|  Number of Tasks  |    Number of Generations    |  Time Taken  |    Accuracy(Fitting Rate)    | 
|:-----------------:|:---------------------------:|:------------:|:----------------------------:|
| 30                | 1000                        |    1s        |   around 60%                 |
| 50                | 1000                        |    3s        |   around 60%                 |
| 50                | 10000                       |    10s       |   80% - 90%                  |
| 50                | 100000                      |    10min     |   around 95%                 |

By experiment, we figured that choosing 10000 generations achieves a balance, allowing for a hight accuracy(fitting rate) while limiting computation time consumption.