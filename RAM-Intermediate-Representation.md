# Intermediate Representation of the Relational Algebra Machine (RAM)

The relational algebra machine has its own representation.

- - - -

## Ram Node

[[images/Ram/RanNode.png]]

RamNode is the basic unit that forms a RAM program.  
Each RamNode has a Type attribute, indicate the Node types, used by the RamVisitor to defer the correct visitor method.
(Visitor Pattern is built by type-testing instead of v-table, see RamVisitor.h).

- - - -

## RamCondition

[[images/Ram/RamCondition.png]]

### RamConjunction
For a RamConjunction node, the interpreter checks if two operands (Both are as well a RamCondition Node) evaluated to true. The conjunction support short circuit, therefore rhs won't be evaluated if lhs is false.

### RamConstraint
A RamConstraint holds two RamValue, lhs and rhs, as well as a logical operator such as ‘<‘ and ‘==‘. Upon finish, the execution return a boolean value indicates if the constraint holds.

### RamEmptinessCheck
Check if the target relation is empty in the environment.

### RamNegation
RamNegation holds another RamCondition node, whose evaluation result will be negated by RamNegation. 

### RamAbstractExistenceCheck
Abstract class for existence check.

#### RamExistenceCheck
Check if the target tuple exits in a relation.

#### RamProvenanceExistenceCheck
Similar to the RamExistenceCheck.

- - - -

## RamExpress

[[images/Ram/RamExpression.png]]

An abstract class for expressions in RAM.

### RamIntrinsicOperator
Operators for the intrinsic functor. Including unary, binary, ternary functors and their operands.

### RamNumber
Represent a numeric value in RAM.

### RamPack
Pack record operation.

### RamArgument
Subroutine arguments.

### RamAutoIncrement
Increase the counter in the Interpreter and return its value.

### RamElementAccess
Get the tuple depends on the identifier and element number.

### RamArgument
Access arguments of a subroutine.

### RamUserDefinedOperator
Check [here](https://souffle-lang.github.io/docs/functors/)

- - - -

## RamOperation

[[images/Ram/RamOperation.png]]

RamOperation is the abstract class for all relational algebra operations. 

### RamProject
A RamProject node holds a target relation and a value for projection. During execution, the Interpreter evaluates each value and insert it into the target relation.

### RamReturn
A statement for returning from the subroutine. 

- - - -


## RamNestedOperation

[[images/Ram/RamNestedOperation.png]]

A RamNestedOperation holds a nestedOperation.

### RamFilter
For a RamFilter node, the interpreter will check if the condition in the node is satisfied, and if so, continue to execute the nestedOperation.

### RamSearch
 An abstract class for search and lookup operations.

#### RamAggregate
An aggregate operation can be thought of as a pre-defined function, see the example [here](https://souffle-lang.github.io/docs/aggregates/).  

#### RamLookUp
Lookup a particular element within a record in the environment.

- - - -

## RamRelationSearch

[[images/Ram/RamRelationSearch.png]]

An abstract class for relation search.

### RamScan
RamScan enumerates all tuples in a relation. 

### RamIndexScan
Only find those that match the queryPattern.

- - - -

## RamStatement

[[images/Ram/RamStatement.png]]

### RamLoop
RamLoop holds another RamStatement as body and executes the body until it hits a RamExit node that evaluated to true.

### RamExit
This node holds a RamCondition. Upon return true, it let the interpreter exit the RamLoop.

### RamMerge
RamMerge holds two RamRelationRef, it unions two relations.

### RamSequence
Holds a list of RamStatement instances.

### RamStratum
A RamStratum holds a RamStatement as the body. This node indicates the program just enter into the next stratum.

### RamQuery
Holds a RamCondition and a RamOperation. Represent a general relation algebra query.  

### RamSwap
Swap the content of two relations.

### RamDebugInfo, RamLogTimer
Profiling and debugging purpose.

### RamParallel
Holds a list of statements that should be executed in parallel.

- - - -

[[iamges/Ram/RamRelationStatement.png]]

## RamRelationStatement
### RamCreate
Create a relation in the environment. 
### RamDrop
Delete a relation in the environment.
### RamClear
Clean all the content in a relation.
### RamFact
Insert a fact into the target relation.
### RamLoad
Load data into a relation from given IO.
### RamStore
Store data from a relation into given IO.
### RamLogSize
Debugging and profiling purpose.
