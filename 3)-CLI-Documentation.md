#CLI Documentation
```
dash --f=path/to/code.dash [--expr]
```
##`dash`
Flags|Description
---|---
`f`|Required, string. Path to file containing code.
`expr`|Optional, boolean defaulting to `true`. If true, then the result of the expression(s) will be output along with any other calls to output functions. Otherwise, the only output will come from calls to output functions.