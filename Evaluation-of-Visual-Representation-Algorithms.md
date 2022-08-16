## Summary
### Important Context
- The design space of a dataset can be visualized as a graph, which each connected node has one attribute, transformation, or channel change to the graph.
- an **attribute** is defined as a adding or removing a variable from a graph. For easy visualization, this tends to be constrained to 2 or 3
- a **transformation** is defined as a type of graph style (linear, bar, pie, etc.)
- a **channel** determines how the data is plotted with a graph. Discrete, Continuous, String, Date ...
#### Oracles
-   Oracles take the user's history of visualizations and current dataset.
-   They input this information and use a model to compute a ranking for related nodes in the graph, which are the recommended output graphs.
-   Various models that all produce different rankings, with varying performances and no standardized metric to evaluate which recommendations are better or worse.
- Behavioral Models
    -  Established on manually derived "best practices" or pattern matching
    -  Examples include Voyager, Draco-APT, Show Me
- Statistical Models
    -  Utilizes statistics from the model (min, max, av) to determine next course of action
    -  Foresight
- Machine Learning Models 
    -  Take large amount of existing user input and train offline to produce a model.
    -  Clusters similar visualization design and develops hierarchical data structures
    -  **Data2vis**
        -   Automatic generation of data visualization
        -   sequence to sequence RNN
    -   **VizML**
        -   ML approach to visual recommendation
    -   **DeepEye**
        -   Towards Automatic Data Visualization
### Evaluation
#### Comparison Method
-   The comparison only compared CompassQL and Dziban due to being open source
-   Used a custom interface to avoid any interface differences that could cause biases for/against each recommendation algorithm
-   Used BFS and DFS of the graph paired with either Compass or Dziban, 4 total combinations
-   Tested on tasks of both focus tasks and exploratory tasks
-   72 participants
-   All participants knew how to use some form of basic data analysis tool proficiently

#### Results
- All 4 combinations had no statistically significant difference on accuracy or completion time of focus tasks (find duration of highest grossing movie, find which genre had most movies based on book/short story)   
- **Focus Tasks**
    -   Compass QL exposed more data variants (adding or removing attributes) while Dziban exposed more design variants (ways to visualize data)
    -   BFS created more graphs that users were interested in than DFS
    -   CompassQL often chose scatterplots and plotted in ways that were hard for the participants to easily understand
    -   Dziban limits to plots that are similar to the one being displayed