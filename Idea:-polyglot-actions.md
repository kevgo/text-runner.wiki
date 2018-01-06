> When testing tutorials for tools/libraries written in a different language
I want to be able to implement actions in the language my tool is written in
So that I can code handler functions in the programming language I am familiar with
And my handler functions can interact with my library programmatically.

#### Todo
- [x] play around with [Gauge](https://gauge.org) architected
- [ ] suggest to Gauge team to extract their parser into a `parser plugin` that returns test suites as JSON data

#### Architecture
Ideally this is built as a plugin to [Gauge](https://gauge.org), and follow the basic architecture of it.
In Go this could also use an approach similar to GoDog.

#### Concerns
- it is fundamentally impossible to extract Go code out of Markdown and dynamically compile it into the test binary. The approach to use here is to use TestRunner as some form of Preprocessor that generates a `.go` file out of content in the documentation, which is then compiled by the user into the test runner using 