### Why
- run faster
- use multicore


### How
- consider all external checks parallelizable
  - if ever needed, introduce a dedicated command to check external links or images during the serial tests
  - user-defined activity types can be configured to be parallelizable
- allow the user to define files/directories that can be executed independent of the rest of the documentation


### Approach: Job Queue pattern

- __FindFiles:__ file glob from config or command line --> array of filenames
- __ReadFile:__ filename --> file content
- __ParseFile:__ Markdown content --> AST
- __ParseAst:__ AST --> `ActivityList`
- __extractStandaloneActivities:__ `ActivityList` --> standalone ActivityList and given list minus the standalone activities
- __extractIndependentActivities:__ `ActivityList` --> independent ActivityLists and given list minus the independent activities
- __ParallelWorker:__ `ActivityList` --> executes all activities in parallel
- __SerialWorker:__ `ActivityList` --> executes all activities one by one
- __RunCommand:__ glues all these things together



---

### Old Approach: OO

- deep hierarchy of classes that encapsulate complexity
- outer classes need to know and take all dependencies of their inner classes

RunCommand:
- creates a list of MarkdownRunners
- tells them to prepare --> they parse their file and create a list of activities
- tells them to execute --> they execute their list of activities


