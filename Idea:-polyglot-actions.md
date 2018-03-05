__This idea is deprecated in favor of [[Reusable core architecture]].__

> When testing tutorials for tools/libraries written in a different language
I want to be able to implement actions in the language my tool is written in
So that I can code handler functions in the programming language I am familiar with
And my handler functions can interact with my library programmatically.

#### Action Items
- [x] play around with [Gauge](https://gauge.org) 
- [ ] suggest to Gauge team to extract their parser into a `parser plugin` that returns test suites as JSON data

#### Architecture
- Ideally this is built as a plugin to [Gauge](https://gauge.org).
- This requires that the Gauge team extracts their Markdown parser into a new plugin type. 
  This would make Gauge a general-purpose test automation platform that can cover end-user documentation (via its  TextRunner plugin), Markdown test suites (via its Gauge plugin), and example-based tests (via its Gherkin plugin).

#### Concerns
When using a compiled language, it is fundamentally impossible to extract source code out of end-user facing Markdown and dynamically compile it into the test binary. The approach to use here would be:
- have a "preprocessor" parse the Markdown and generate a `.go` or `.java` file out of content in the documentation. This file could contain functions named `<filename>-<line>-<column>` to identify them uniquely.
- compile this file as part of the test suite
- run the test suite