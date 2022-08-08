##  Jupyter vs. R Notebook

-   This report was written after reading [The First Notebook War](https://yihui.org/en/2018/09/notebook-war/#the-two-cultures-the-r-vs-python-culture-or-data-analysis-vs-software-engineering-culture) for additional insight on using sheets/code for data analysis

### Code and Spreadsheets
-   In exploratory data analytics, the two primary ways data is studied is through code and spreadsheets. Both have their sets of pros and cons, and excel in different applications. 

    -   With code, the generated plots are usually generated outside of the plot, and require explicit formatting of characteristics such as the title, labels, legend, type of graph, etc. As a result, it often takes many lines of code to produce a single well labled and easy to read graph. As more graphs are generated, either lines of code are commented out, or more graphs are appended, resulting in long files that are hard to read and keep track of parameters.
    -   Excel is nearly opposite of code. Plots can be generated simply by highlighting two rows and pressing a single button. Rows and columns can be combined, parsed, or even manually edited directly by the user. What the user decides to do with data is kept permanently, unless they delete it themselves. There are no variable definitions to keep track of, and no functions that will throw derogatory errors at the user when something goes wrong. The worst thing that can happen is a few #ERROR cells and meaningless plots.
    -   So why is excel bad? Unlike code based analysis, what the user does is done. Every time code is run, the csv is re-read, and all manipulations must be done over again. In excel, it is the responsibility of the analyst to keep track of what has been done to the data. It doesn't need to be reproduceable by lines of machine code. Excel is prone to misuse due to the trust it puts in the user. There is no way to turn back time and run it back in the way code can. To keep a full history of the graphs created in the past, the spreadsheet would become an extremely messy environment to work in.
    -   In code, you write the program
    -   In excel, you are the program

### Why Notebooks?
-   Notebooks attempt to close the distance between program and output, displaying the output directly beneath the code, line-by-line. There is no more pop-up window for each plot when the code is run. There is no need to comment code out to omit a plot from plotting. Likewise, you can keep a full history of all code blocks in the exploration process.
-   Notebooks provide a clear way to explain/present findings, as it is easier to read than code with commented lines
-   Although the history is stored, it is stored above the point you are working. The user can focus on the task at hand without being cluttered by past plots and data filtering/manipulation

### Why not Notebooks?
-   Notebooks still require code, and code takes time to write. With exploratory analytics, it is not ideal to spend so much time creating instructions to parse and plot data when it is not guarenteed to result in meaningful graphs. The faster the user can convert idea to reality, the faster the data can be studied. 
-   Although it is much more enjoyable to read a completed notebook than a exploratory excel spreadsheet, to the analyst, the notebook becomes nothing more than a log. Instead of commenting code out, they instead place it in a code chunk in a notebook. Maybe they will come back to it later, maybe not. The notebook helps keep track of history, but does not solve the main issue of code based exploration, idea-to-reality time.
-   Ideally, what is needed is a bridge between the data manipulation ease of excel and the documentation and clarity of a notebook, while maintaining the proximity between the code and the generated output.

### Experience using Jupyter Lab
-   Jupyter IPython/R does not have autocomplete, not a full IDE.
-   Need to convert to csv first, extract based on index label (using pandas), after observing data through head, tail, summary, etc.
-   Preserves graphs, can reference back if needed. Otherwise, same as using python/R for data analysis
-   Does not encourage exploration along different tangents, due to the line-by-line nature. More of a logger than an exploration tool
-   I used the console as my primary exploration tool, and simply used the notebook as a log
-   I did not feel comfortable using the notebook like a console as I call head, tail, summary(R)/info(python) many times. I need to reference back to the code, as it is impossible to keep track of every attribute and their datatype internally. Calling these "reminder" functions would overly clutter the notebook with history I'm not interested in, making productive code very hard to track down.
-   As someone who write with VIM, I really do not enjoy clicking the little "run" or "minimize" button. Maybe someone who is used to using mouse while coding would not find this as big of a problem.