### Why

- faster execution


### How

- `text-run.yml` allows to define multiple file globs
- each file glob is executed in parallel with the others 
  - separate ActivityList
  - executed by a separate SequentialRunner instance
  - on a separate workspace 