##  Tableau
### What is Tableau?
-   Data Analytics and Management platform acquired by Salesforce
-   Contains ability to analyze data with "Ask Data", "Explain Data", and "Data Stories"
-   Connects to SQL Database, spreadsheet, or cloud app

### What does Tableau do?
-   Best Data Visualizer on the market
-   Good Customer Support and active online community
-   Can handle extremely large amounts of data
-   Excellent Integration with large number of data types

### What does Tableau not do?
-   Tableau provides a ton of shortcuts, many extremely powerful(generated heat maps with geography in a single sentence), but user must still know what they want to extract
-   Does too much? Due to the high number of features, it can be overwhelming for a new user. Every right click opens a whole list of options. 
-   A lot of abstraction that takes a lot of time to learn. Marks, Viz, Tooltips, 

### Explain Data
-   Helps the user leverage their expertise by uncovering hard to see relationships in data
-   Click on a graph or a single bar/point in a graph, and it tells what values/attributes are higher or lower than other datapoints
-   **It is important to understand what explain data can already do. It is the closest to assisted exploratory data analysis**
<details>
<summary> 

**Explanation Types** </summary>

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

###
-   Overall seems somewhat over-ideal, lots hinges on tons of aspects of data being available. What happens when NaN/invalids appear?
-   Takes lots of experience to begin using effectively, moreso to keep track of profitability
-   User must **know** what needs to be kept track of on the dashboards.
-   Most likely makes experienced data analysts extremely efficient. For a inexperienced analyst, probably just create junk faster :D
-   Seems like a good tool to keep on top of businesses(especially extremely large ones) and detect any changes to adjust business tactics/direction, not so much a data analysis tool(but still better than excel and code based tools available today).