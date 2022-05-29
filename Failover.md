A schema string includes a failover **?** characteristic for operations and substitution variables. Given a failover characteristic, an operation generates new paths where it is either evaluated or not. The same applies for variables.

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