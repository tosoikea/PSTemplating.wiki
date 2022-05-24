A valid scheme is built up of multiple parts. The most important are the **substitution variables**. ## These specify the names of the values to place into the result.

## Substitution Variable
These are the most important part of a valid scheme. They specify the names of the values to place into the substitution result.
They start and end with curly brackets. The name of the variable comes directly after the curly bracket.

**{variableName ...}**

Optionally, a variable can be marked as **failover** (TODO : link to page) by starting with a question mark.

**{?failoverVariableName ...}**

## Operations
The module adds the functionality to apply operations on the concise values being substitued for the variables defined beforehand.
An operation is always bound to a corresponding substitution variable. Within the scheme string an operation is **always** surrounded by brackets.

**{variableName (...)}**

Multiple operations can be **chained**. When chaining operations they will all be applied onto the the value, resulting in a **single result value**.

**{variableName (...) (...) (...)}**

Optionally, an operation can be marked as **failover** (TODO : link to page) by starting with a question mark.

**{variableName (?...) (...)}**

### lower
This operation converts a value to its lower representation.

### upper
This operation converts a value to its upper representation.

### split
This operation splits a value in two steps.
* White Spaces
If a value is separated by whitespaces, every part is regarded as it's own value. They are the starting point for the second step.
* Hyphens
After the values are separated by white spaces, they are once again split by hyphens. For this separation process it takes the result of the first step.

### countUp[x,y]
This operation generates values counting from x to y.

### countDown[x,y]
This operation generates values counting from y to x.

### replace[,]
This operation defines a simple regex replacement. The value to the left of the comma defines the search regex, while the right value defines it's replacement. 
The characters **{,},(,),[,]** are **forbidden**!

### selection
This operation defines a simple index based selection. A comma list of indexes can also be specified.
If the value can not be index by the supplied value (e.g. to small), then an **empty string** is returned.

## Plain Text
All text not associated with a substitution variable is treated as plain text. It requires no further evaluation and stays unaltered.




