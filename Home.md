# Design Discussion

v0.1.0 works properly, but has several flaws.

1. The implementation of rpn_eval leaks into the REPL (#10 v0.2.0)
2. The parser is one big piece of spaghetti code with lots of redundancy (#11 v0.3.0)

This is adequate for MVP, but is a form of technical debt that should be addressed eventually.

The final version uses [stabby lambdas](http://blog.honeybadger.io/using-lambdas-in-ruby/) to address these issues. The result is more modular code, but only works on v1.9+ and may be intimidating to novice programmers, so it may not be the ideal implementation in every context.