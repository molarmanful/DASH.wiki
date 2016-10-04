#Execution Flow
This section is really good-to-know, rather than need-to-know. DASH is split into 2 stages: parsing and interpreting.

##Parsing
The code is fed into a PEG.js parser that sanitizes and converts the code into a JSON syntax tree. An example of the parsing:
```
a\@+1 2
```
turns into
```
[
   {
      "type": "var",
      "body": {
         "type": "fn",
         "body": "a"
      },
      "f": {
         "type": "def",
         "body": {
            "type": "app",
            "body": {
               "type": "app",
               "body": {
                  "type": "fn",
                  "body": "+"
               },
               "f": {
                  "type": "num",
                  "body": "1"
               }
            },
            "f": {
               "type": "num",
               "body": "2"
            }
         }
      }
   }
]
```
##Interpreting
The interpreter takes the JSON input and evaluates it. It recursively finds the innermost nested application / declaration and evaluates there. Then it evaluates outward until the program can no longer be simplified further.
```
a\@+1 2 #. Initial code (unparsed representation)
@+1 2   #. Set a to the lambda.
        #. We cannot simplify the expression further.
```
**Note**: The body of the lambda is never evaluated until an argument is applied to the lambda. This is because of lazy evaluation.