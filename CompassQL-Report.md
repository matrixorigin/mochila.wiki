### What is compassQL?
- CompassQL is a query language that allows wildcards, returning a set of related graphs when given a given a wildcard.
- Allows for partial chart specifications, enumerating a number of charts that all meet required specs.
- CompassQL then utilizes the directives given by the user (for grouping, choosing and ranking specifications) to generate a ordered list of specifications

#### Grouping
- CompassQL can specify what specifications to group graphs by
- CompassQL will return the graphs grouped by specification, user can choose what to use.

#### Choosing and Ordering
- Chooseby specifies a function to evaluate graphs on, returning best one
- Orderby uses a function to order the graphs generated

#### Recommending Graphs
- CompassQL can use orderby = 'similarEncodings' when there are no wildcards used by the user, and instead is examining a focused view.
- Similar encodings with added attributes are constrained to having appropriate levels of detail by only allowing low lvl aggregations
- With similarEncodings, CompassQL sets channels and marks as wildcards. The encodings are then clustered and the top of each cluster is chosen, after excluding graphs similar to original. 
    - This is essentially randomly choosing channels and marks, and picking the ones that have the most "effectiveness"
    - This could result in repeated graphs for recommendation, also does not predict what the user wants to see. Recommendations for 3 different channels could appear based on completely unrelated graphs

