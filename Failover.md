During evaluation of a scheme string an operation tree is built. A scheme can have different, valid paths depending on the mandatory of an operation. The operation tree includes every possible, valid constellation of operations.

### {?x}.{y} with x=A;y=B
Because x is marked as a failover variable, the module generates the following valid values.
* .y
* x.y

### {x(lower)(?sel[0])(?countUp[1,3])} with x=TEST
Because the selector 0 and countUp are marked as failover operations, the module generates the following valid values.
* test
* t1
* t2
* t3

### {variable(lower)(?sel[0]?countUp[1,3])} with x=TEST
Because the selector 0 is marked as failover with an additional failover to the countUp operation, the module generates the following valid values.
* test
* t
* test1
* test2
* test3