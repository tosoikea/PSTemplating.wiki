An operation group defines a grouping of operations with a specified relationship to each other.
A group can be either **disjunctive** or **conjunctive**.

## Disjunctive

Given a disjunctive group, exactly one operation out of it is evaluated.

### {x(lower)(sel[0]|countUp[1,3])} with x=TEST

The selection and countUp are included in a disjunctive group, as indicated with **|**. The valid values are therefore.
* t
* test1
* test2
* test3

## Conjunctive

Given a conjunctive group, all operations are evaluated.

### {x(lower)(sel[0]&countUp[1,3])} with x=TEST

The selection and countUp are included in a conjunctive group, as indicated with **&**. The valid values are therefore.
* t1
* t2
* t3

