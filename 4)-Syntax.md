#Syntax
##Comments
```
#. This is a comment.
#. Comments are single-line.
#.Whitespace at the beginning is not necessary.
```
##Separators
` `, `,`, and newlines can be used interchangeably – either for readability or parser cues.
```
#. Readability
#.............
a\["asdf""1324""xyz"]& a1
#. VS
a \ ["asdf" "1324" "xyz"]
& a 1

#. Parser Cues
#.............
1234567
#. VS
1234 567
```