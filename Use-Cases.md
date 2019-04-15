## Use Case 1: Add metric for “number of clones”

**Title:** Analyzing Project Popularity via Number of Clones

**Description:** Community manager wants to know how popular a project is by utilizing the number of clones.

**Triggers:** 
1. Community manager visits Augur page for project

**Actor(s):** Community Manager

**Preconditions:** 
1. The specified project exists.
2. Company has a stake in the specified project.
3. Clone data is available via GitHub API for project
4. Community manager must have push access to the GitHub repository

**Main Success Scenario (Goal):** 
1. Community manager visits the project’s Augur page.
2. The Augur page pulls the number of clones from the project and reports it on the Augur page.
3. Community manager views the new “Number of Clones” metric on the Augur page.
4. Community manager determines that the project is popular and requires more resources to be dedicated towards it.

**Alternate Success Scenarios:** 
1. Community manager visits the project’s Augur page.
2. The Augur page pulls the number of clones from the project and reports it on the Augur page.
3. Community manager views the new “Number of Clones” metric on the Augur page.
4. Community manager determines that the project is unpopular and requires less resources to be dedicated towards it.

**Failed End Condition(s):** 
1. Community manager is unable to determine the project’s popularity based off of commits alone.
2. Community manager does not have push access to the GitHub repository.
3. Display the error where the metric would be displayed.

**Extensions:** 
1. Website or system failure during any step in the process
a. Report failure to user and return to project home page.

**Steps of Execution (Requirements):**
1. Retrieve data from database and GitHub repository
2. Display the retrieved data on the Augur page in a readable and productive format

## Use Case 2: Add metric for ratio between commits & lines of code per commit

**Title:** Analyze Average Contribution

**Description:** Community manager wants to determine the average contributions in a project by examining the ratio between commits and lines of code per commit for the past week, month, and year. 

**Triggers:**
1. Community manager visits Augur page for project

**Actor(s):** Community manager

**Preconditions:**
1. The specified project exists.
2. Company has a stake in the specified project.

**Main Success Scenario (Goal):** 
1. Community manager visits the project’s Augur page.
2. The Augur page pulls the number of commit and line of code per commit from the project and reports it on the Augur page in the form of the past week, month, and year.
3. Community manager views the new ratio metric on the Augur page.
4. Community manager determines that the average project contribution is high and lots of work is being done.

**Alternate Success Scenarios:**
1. Community manager visits the project’s Augur page.
2. The Augur page pulls the number of commit and line of code per commit from the project and reports it on the Augur page in the form of the past week, month, and year.
3. Community manager views the new ratio metric on the Augur page.
4. Community manager determines that the average project contribution is low and the project is nearing completion, in debugging phase, or in support phase.

**Failed End Condition(s):** 
1. Community manager is unable to view ratio since no commits have been made.

**Extensions:** 
1. Website or system failure during any step in the process
2. Report failure to user and return to project home page.

**Steps of Execution (Requirements):**
1. Retrieve data from database and GitHub repository
2. Display the retrieved data on the Augur page in a readable and productive format in the context of the past week, month, and year.

## Use Case 3: Add numeric ‘tooltip’ to graphs

**Title:** Viewing Exact Numeric Values for Data on Graphs

**Description:** User wants to see exact numeric values on the graphs on the Augur page. 

**Triggers:** 
1. User hovers over data point on a graph

**Actor(s):** Augur user

**Preconditions:** 
1. Graph exists
2. Graph has data points that are of specific numeric value

**Main Success Scenario (Goal):**
1. User hovers over data point on a graph
2. Tooltip appears, displaying numeric value

**Alternate Success Scenarios:** N/A

**Failed End Condition(s):** 
1. If graph is unable to load, the tooltip will be unable to load as well.

**Extensions:** 
1. Website or system failure during any step in the process
2. Report failure to user and return to project home page.

**Steps of Execution (Requirements):**
1. Retrieve data from database and GitHub repository
2. Embed the retrieved data into each graph
3. Display the retrieved data in the form of a tooltip when the user hovers over a data point on the graph.