## Looker
### What is Looker?
-   Business Intelligence Tool structured somewhat like a google drive, with each "look" being a separate document
-   looker does not store data locally, instead calls SQL to pull data

### Why Looker
-   Terms such as net revenue, profit margins, exist in a looker git, meaning there is a company-wide standard for term, helping with any possible confusion
-   Automatically generates a basic LookML model when importing SQL dataset
-   Contains 100+ pre-built LookML modeling patterns(Looker Blocks)
-   Excels at keeping track of business status and set dashboards that summarize data. Ensures that important parts of the business are running smoothly

### Why not Looker?
-   Cost - VERY COSTLY and meant for large organizations
-   It seems like a business needs to know what they want to look at and compare. There is no tool to help explore a wide variety of options quickly
-   Does not seem easy to find underlying or hard to see relationships, unless a very skilled data analyst. Would probably make the process faster, but not easier for analyst
-   Examples used in videos were often very simple(revenue of clothes based on region, top buyers, top color in area X). Seemed somewhat overideal.

### Cost
-   2-5k+ per month for one company
-   Suitable for "a company of 100+ individuals"

### Setting up Looker from scratch
-   Connect database
-   Create a project(version controlled in git)
-   Looker will scan database and pull all columns out as "views", auto-generates SQL to pull out data columns
-   Click Explore tab, can begin exploring data counts, also can select filters based on other columns and plot different data against each other with a selection of different graph types
    -   SQL is automatically generated. Unless user is an SQL expert, most likely all interaction is through the GUI due to the complexity of generated SQL
-   Create dashboard, add looks to dashboard and send to ppl as static form or url(for those with looker accounts in organization)