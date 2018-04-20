### Why
- run faster
- use multicore


### How
- consider all external checks parallelizable
  - if ever needed, introduce a dedicated command to check external links or images during the serial tests
  - user-defined activity types can be configured to be parallelizable
- allow the user to define files/directories that can be executed independent of the rest of the documentation


### Approach: Job Queue pattern, functional transformation pipelines

- __FindFiles:__ file glob from config or command line --> array of filenames
- __ReadFile:__ filename --> file content
- __ParseFile:__ Markdown text --> AST
- __FindActivities:__ AST from file --> `ActivityList` for file
- __MergeActivities:__ ActivityList[] --> ActivityList
- __extractStandaloneActivities:__ `ActivityList` --> standalone ActivityList and given list minus the standalone activities
- __extractIndependentActivities:__ `ActivityList` --> independent ActivityLists and given list minus the independent activities
- __ParallelWorker:__ `ActivityList` --> executes all activities in parallel
- __SerialWorker:__ `ActivityList` --> executes all activities one by one
- __RunCommand:__ glues all these things together
