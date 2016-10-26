##`dash`
```
dash [--f=path/to/code.dash] [--expr]
```
If no flags are given, then a REPL will open up instead.

Flag|Description
---|---
`f`|Required, string. Path to file containing code.
`expr`|Optional, boolean defaulting to `true`. If true, then the result of the expression(s) will be output along with any other calls to output functions. Otherwise, the only output will come from calls to output functions.