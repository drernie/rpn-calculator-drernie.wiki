# Design Discussion

v0.1.0 works properly, but has several flaws.

1. The implementation of rpn_eval leaks into the REPL (#10)
2. The parser is one big piece of spaghetti code (#11)

This is adequate for MVP, but we should pay off the technical debt in future releases.