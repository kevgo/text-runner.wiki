As a developer writing a tutorial for a software tool or library I have built
I want to be able to implement actions in the language my tool is written in
So that my actions can call my library programmatically similar to how a developer would 
And I can code custom actions in the programming language I am familiar with.

__Notes:__
- extract the part that runs actions from the main runtime into its own process called "action runner"
- the main runtime and the action runner coordinate via an RPC mechanism like (web)socket, Thrift, or whatever
- the user is responsible for creating the action runner
- we provide helper libraries for common languages that make creating an action runner as simple as defining the actions is today, by spinning up the action runner process and IPC listener, finding the actions the user has defined, and calling them on demand

__Communication Protocol:__
- the main runtime parses the documentation and sends a "runAction" command via IPC to the action runtime
- the action runtime replies with formatter messages and test outcomes, which are rendered by the main runtime to the user
- the wire protocol over the IPC channel is JSON

__Example:__
wire format communication during testing of a library that exposes a "hello" method that users can call:

1. main runtime sends: 
  ```json
  {
    "command": "runAction",
    "name": "callHello",
    "argument": "world"
  }
  ```

1. action runner sends:
  ```json
  {
    "event": "action.start",
    "activity": "calling 'hello' with 'world'"
  }
  ```

1. action runner calls "hello" with parameter "world"

1. action runner sends:
  ```json
  {
    "event": "action.success"
  }
  ```