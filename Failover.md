A schema string includes a failover **?** characteristic for operation groups and substitution variables. Given a failover characteristic, an operation group generates new paths where its operations are either evaluated or not. The same applies for variables.

### {?x}.{y} with x=A;y=B
Because x is marked as a failover variable, the module generates the following valid values.
* .y
* x.y

### {x(lower)(?sel[0])(?countUp[1,3])} with x=TEST
Because the selector 0 and countUp are contained in operation groups marked as failover, the module generates the following valid values.
* test _(sel and countUp not evaluated)_
* t  _(countUp not evaluated)_
* t1
* t2
* t3
* test1 _(sel not evaluated)_
* test2 _(sel not evaluated)_
* test3 _(sel not evaluated)_