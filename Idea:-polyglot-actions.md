> When testing tutorials for tools/libraries written in a different language
I want to be able to implement actions in the language my tool is written in
So that I can code handler functions in the programming language I am familiar with
And my handler functions can interact with my library programmatically.

#### Todo
- [ ] play around with [Gauge](https://gauge.org/index.html) is architected
- [ ] see how it is architected
- [ ] maybe we can use their infrastructure?

#### Architecture
The runtime is split into two parts: the `main runtime` and the `activity runner`.

##### main runtime
- written in Go
- parses the Markdown into an AST
- finds the active blocks and link targets
- instantiates the activity runner
- for each active block found, sends a command to the activity runner to run that activity and get the result
- renders the outcome of the activity via a formatter

#### activity runner
- written in the target language by the user using a TextRunner framework for that language
- a standalone process, reads and compiles the production code
- receives commands from the main runtime, executes them, and returns the outcomes

The main runtime and the action runner coordinate via an RPC mechanism.
This could be either stdin/out, or via a (web)socket

#### Concerns
- in Go this would require a separate binary that gets compiled - this is possible but cumbersome
- need to make sure the TextRunner stuff does not get included into the production binary

#### Communication Protocol
- the main runtime parses the documentation and sends a "runAction" command via IPC to the action runtime
- the action runtime replies with formatter messages and test outcomes, which are rendered by the main runtime to the user
- the wire protocol over the IPC channel is JSON

__Example:__
wire format communication during testing of a library that exposes a "hello" method that users can call:

1. main runtime sends: 
  ```json
  {
    "command": "sayHello",
    "nodes": [AstNodeList],
    "timeout": 1000
  }
  ```

1. action runner replies with:
  ```json
  {
    "event": "setTitle",
    "title": "calling 'hello' with 'world'"
  }
  ```

1. action runner calls the "hello" function with parameter "world"

1. action runner sends:
  ```json
  {
    "event": "success"
  }
  ```