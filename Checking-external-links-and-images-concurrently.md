### Why
- massive speedup

### How
- consider all external checks parallelizable
- if ever needed, introduce a dedicated command to check external links or images during the serial tests

### Old Approach

> OO
- deep hierarchy of classes that encapsulate complexity
- outer classes need to know and take all dependencies of their inner classes

RunCommand:
- creates a list of MarkdownRunners
- tells them to prepare --> they parse their file and create a list of activities
- tells them to execute --> they execute their list of activities


### New Approach

> Job Queue pattern

Workflow:
- determines the list of Markdown files
- parses them through a MarkdownFileParser that returns lists of activities:
  - parallelizable ones
  - non-parallelizable ones
- concatenates the activity lists into global parallel and non-parallel job queues
- executes bot lists via a ParallelWorker and SerialWorker instance


Functions:
- __FileFinder:__ takes a glob, returns array of filenames
- __MarkdownFileParser:__ takes a filename, returns 2 arrays of activities: parallel and serial
- __ParallelWorker:__ takes a list of activities, executes them all in parallel
- __SerialWorker:__ takes a list of activities, executes them all one by one
- __RunCommand:__ glues all these things together

