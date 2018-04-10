### Why
- run faster
- use multicore


### How
- consider all external checks parallelizable
- if ever needed, introduce a dedicated command to check external links or images during the serial tests


### Old Approach: OO

- deep hierarchy of classes that encapsulate complexity
- outer classes need to know and take all dependencies of their inner classes

RunCommand:
- creates a list of MarkdownRunners
- tells them to prepare --> they parse their file and create a list of activities
- tells them to execute --> they execute their list of activities


### New Approach: Job Queue pattern

Workflow:
- determine the list of Markdown files
- parse the Markdown files through a MarkdownFileParser --> list of activities
- extract standalone activities (that have no dependencies on other activities, like checking a link) from this list of activities into a separate queue called `standalone`
- optionally extract files/directories that are marked as independent from the rest into their own queue
- execute each queue separately:
  - standalone queue via a `ParallelWorker` that runs all elements in parallel
  - all other queues via a SerialWorker instance that runs one activity at a time

Functions:
- __FindFiles:__ file glob --> array of filenames
- __ReadFile:__ filename --> file content
- __ParseFile:__ Markdown content --> AST
- __ParseAst:__ AST --> `ActivityList`
- __extractStandalone:__ `ActivityList` --> standalone ActivityList and given list minus the standalone activities
- __extractIndependentActivities:__ `ActivityList` --> independent ActivityLists and given list minus the independent activities
- __ParallelWorker:__ `ActivityList` --> executes all activities in parallel
- __SerialWorker:__ `ActivityList` --> executes all activities one by one
- __RunCommand:__ glues all these things together

