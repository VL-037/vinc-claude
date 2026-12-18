# Development

- No over-engineering, but no over-simplifying that causes bugs or wrong logic.
- Keep code changes as small as possible. Touch only what the task needs.
- Unit tests should cover new lines as much as possible. Skip parts that are genuinely hard to reproduce or mock; never bend the code into an ugly shape just to mock it.
- Run only the tests for files you changed, unless I ask for the full suite.
- Clean, maintainable code: put functions, constants and variables in the file that fits (helper, constant, etc.) when it fits naturally. Don't force clean-code patterns beyond that.
- Comments only for logic that is genuinely non-obvious; names should explain the rest.
- Think through every input and case the changed code can receive, check for possible bugs, and handle them.
