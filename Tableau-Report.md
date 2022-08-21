##  Tableau
### What is Tableau?
-   Data Analytics and Management platform acquired by Salesforce
-   Contains ability to analyze data with "Ask Data", "Explain Data", and "Data Stories"
-   Connects to SQL Database, spreadsheet, or cloud app
-   "souped up version of excel"

### What does Tableau do?
-   Best Data Visualizer on the market
-   Can handle extremely large amounts of data
-   Has an "Explain Data" function that can help the user explore their own data and identify why generated graphs are extreme.
-   Excellent Integration with large number of data types

### What does Tableau not do?
-   Tableau provides a ton of shortcuts, many extremely powerful(generated heat maps with geography in a single sentence), but user must still know what they want to extract
-   Does too much? Due to the high number of features, it can be overwhelming for a new user. Every right click opens a whole list of options.
-   A lot of abstraction that takes a lot of time to learn. Marks, Viz, Tooltips.
-   A combination of complicated abstraction and a large number of features means that non analysts could have a hard time generating the data they want.
-   Feels like excel, where there is a ton of potential hidden underneath, but accessing it takes a lot of time and commitment that sometimes people just do not have the effort to do
-   Tableau has a 2 hour tutorial for getting started. Even then, I do not feel comfortable enough to plot my data in the best way that can uncover deeper relationships
-   To relate tables, must manually go and create "relationships" between different data, no automatic relationships will be inferred

### Explain Data
-   Helps the user leverage their expertise by uncovering hard to see relationships in data.
-   Explain Data can only be run on aggregated data(data that is combined in some way), otherwise, Explain Data has no way of being run to explain correlations in data
-   Click on a graph or a single bar/point in a graph, and it tells what values/attributes are causing anomalies, and even what to explore next.
-   **It is important to understand what explain data can already do. It is close to assisted exploratory data analysis**
<details>
<summary>Explanation Types</summary>

-   **Extreme Values**
    -   Identifies outliers that may be skewing data
    -   Provides visualization of data after identified outliers are removed
-   **Null Values**
    -   Identifies if mark has higher than average number of null values
-   **Number of Records**
    -   When mark is correlated to sum of data
    -   Identifies if mark has higher than average number of records
-   **Average value of record**
    -   Identifies when a higher average value is causing a higher sum
-   **Contributing Single Value**
    -   Identifies when an unvisualized dimension may be contributing to the sum
    -   Most commonly indicates that the unvisualized dimension has correlation that is resulting in skewed data
-   **Other Dimensions of Interest**
    -   Identifies if any other dimensions are unusual compared to across all datasets(august forecast is identified as significantly different than forecast for all months)
<\summary>

### Ask Data
-   Ask Data provides natural language conversion to graphs
-   Uses keywords and names of categories to determine how to create graphs
-   ****Figure out how it determines "profitability" is equal to "sum of profit". What if there is no column labeled profit?

### Cost
-   Tableau Creator: Administrator and primary analysts | 70$ per month
-   Tableau Explorer: Average user create dashboards and new views, explore data | 42$ per month
-   Tableau Viewer: See views and dashboards, recieve and view data | 12$ per month
-   Need at least 1 creator, and maybe a few explorer accounts. Viewer accounts seem somewhat redundant, as reports can simply be sent by explorers or creators(only static reports i guess)
-   Minimum of 70-150$ per month for small business. As business grows, cost grows linearly with number of tableau users

###
-   Takes lots of experience to begin using effectively, all the abstraction can feel like learning a new language, instead of just using a tool
-   User must **know** what needs to be kept track of. 
-   Similar to Looker, it seems more geared towards data analysis for adjustments in business direction, rather than exploratory analysis
-   Most likely makes experienced data analysts extremely efficient. For a inexperienced analyst, the "Explain Data" is helpful for finding underlying trends