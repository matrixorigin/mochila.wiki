##  [DeepEye](https://dbgroup.cs.tsinghua.edu.cn/ligl/papers/icde18-deepeye.pdf) Report Summary
### Identifying visualizations
-   Creates a tree of paths that can be selected
-   layers of tree:
    -   FROM (table)
    -   SELECT (columns)
    -   TRANSFORM (X can be group-by or bin) (Y can be sum, avg, count)
    -   ORDER BY (either transformed X or Y)
    -   VISUALIZE (bar, scatter, line, pie)
- note that this can only select data from a single table
### Ranking Visualizations
#### Offline Training
-   Decision Tree
    -   Uses labeled data associated with graphs to learn
    -   Uses a binary classifier model to determine whether a standalone graph is "good" or "not good", based on dataset
-   Learn to Rank
    -   Uses a lambdaMART algorithm
    -   Creates a directed graph, where each edge indicates how much "better" a graph is 
        -   Prune all unnecessary comparisons
        -   If graph a better than graph b, create directed node from a to b with weight (weight indicates how much "better" the partial order score was for a than b)
        -   Ranking is created based on weight in and out edges
    -   Process is done periodically when there are more examples available
-   Partial Order
    -   A set of rules created with more "expertise" to roughly rank the graphs based on three qualities
    -   Applied to create a "score" for a graph, ranking it above or below other graphs
-   Search Rules (Optional)
    -   User specified rules
#### Partial Ordering
-   Quality between data and chart
    -   Contains criteria for (good charts) for line, bar, scatter, pie, based on X and Y number of bins/groups, correlation, etc.
-   Quality of transformations on data
    -   if the transformation is very similar to the data, |x'| / |x| is close to 0, then transformation is defined as "bad"
-   Importance of columns
    -   if a column is very important, the number of "valid charts" that this columns appears in is high

### Overall Takeaways
-   We found valuable methods of evaluating graphs and creating states representations for graphs (although "meaning" behind the X and Y cannot be learned due to not being in the state)
-   Ranking graphs based off of being "good or bad" visualizations seems like a good idea, graphs that are bad are bad no matter the context
-   A graph is a good way of manually searching through data, but requires a lot of searching or not very diverse results
-   supposed second ML netwokr was not ML, had no weights to be trained.
-   only ML present in deepeye is one that classifies if a graph is good or bad (can a relationship be deduced out of graph, no label meaning)

### Drawbacks
-   Cannot relate datasets, assumes everything is in a single large table
-   Finds relationships, graphs may be not very interesting due to the "hard programmed" rule nature of the system
-   Will it repeat things already found in other recommendations?