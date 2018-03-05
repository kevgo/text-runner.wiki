# TextRunner Go Core Architecture

## Why not use an outside Go binary like [Gauge](https://gauge.org)

- installation is hard: people/CI Servers have to determine and download the correct binary for their system. Very often (always?) there is already a programming language used that has a package manager to bring dependencies and other test tools onto the developer machine
- this would almost always result in a global installation of Text-Runner on the developer machine. It is better to use project-specific versions of all test tools including Text-Runner
- the Gauge workflow of installing the right binary first, then installing one or more language runtimes inside Gauge is cumbersome and complicated
- the Gauge architecture requires HTTP connections between the subprocesses. This can cause problems with firewalls.
- not all systems want to run a CLI binary. Some use cases might be better served with a JS or Java API, for example when building integrations into IDEs or larger build pipelines.


## Architecture

The architecture consists of a language-specific `wrapper`, for example written in JavaScript or Java, and a reusable core written in Go (`core`).


## Operation

Using this architecture works as follows:
- the wrapper is installed using the package manager of the code base (`npm install -D text-runner`). It downloads the correct version of the core for the platform it is running at.
- the wrapper provides a binary that is called to run a test (`text-run run *.md`)
- the wrapper finds and parses the step implementations for the code base (located in the `text-run` directory) 
- the wrapper calls the GoCore as a subprocess
- wrapper and core communicate via IO streams:
  - `StdIn` to core: command for core to execute
  - `StdErr` from core: command for wrapper to execute
  - `StdOut` from core: output to print to the terminal
- when starting up, the core finds the documentation files to test, parses them, and compiles the list of steps to run
- when running tests, the GoCore sends commands to the parent process (via `StdErr`):
  - `runStep` - runs the step with the given name and data payload
- when receiving the `runStep` command, the wrapper runs the given step and returns test results to the core via `StdIn`
- the formatters run in GoCore. Their output goes to `StdOut`. The wrapper simply forwards this output stream to the terminal (or parses newline-delimited JSON out of it or whatever)