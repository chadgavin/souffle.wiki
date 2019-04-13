# Intermediate Representation of the Relational Algebra Machine (RAM)

The relational algebra machine has its own representation.

----

## Ram Node

[[images/Ram/RamNode.svg]]

[PlantUML source code]: # (
@startuml   RamNode
hide circle
skinparam classAttributeIconSize 0

abstract class RamNode
abstract class RamCondition
abstract class RamStatement
abstract class RamExpression
abstract class RamOperation

RamNode <|-- RamOperation
RamNode <|-- RamCondition
RamNode <|-- RamStatement
RamNode <|-- RamExpression
abstract class RamNode { 
    + NodeType : RamNodeType
}
@enduml
)

RamNode is the basic unit that forms a RAM program.
Each RamNode has a NodeType attribute, indicate the Node types,
used by the RamVisitor to defer the correct visitor method. (Check RamVisitor.h)

----

## RamCondition
[[images/Ram/RamCondition.svg]]

[PlantUML source code]: # (
@startuml RamCondition
hide circle
skinparam classAttributeIconSize 0

abstract class RamCondition
class RamConjunction
class RamNegation
class RamConstraint
abstract class RamAbstractExistenceCheck
class RamExistenceCheck
class RamEmptinessCheck

RamCondition <-- RamConjunction
RamCondition <-- RamNegation
RamCondition <-- RamConstraint
RamCondition <-- RamEmptinessCheck
RamCondition <|-- RamAbstractExistenceCheck
RamAbstractExistenceCheck <-- RamProvenanceExistenceCheck
RamAbstractExistenceCheck <-- RamExistenceCheck

class RamConjunction {
    - unique_ptr<RamCondition> lhs
    - unique_ptr<RamCondition> rhs
}

class RamNegation {
    - unique_ptr<RamCondition> operand
}

class RamConstraint {
    - BianaryConstraintOp op
    - unique_ptr<RamExpression> lhs
    - unique_ptr<RamExpression> rhs
}

class RamEmptinessCheck {
    - unique_ptr<RamRelationReference> relationRef
}

abstract class RamAbstractExistenceCheck {
    - unique_ptr<RamRelationReference> relationRef
    - vector<unique_ptr<RamExpression>> values
}
@enduml)
RamCondition is used as the condition check mechanism in RAM program.

### RamConjunction
[[images/Ram/RamConjunction.svg]]

[plantuml source code]: # (
@startuml RamConjunction
hide circle
skinparam classAttributeIconSize 0

class RamConjunction {
    - unique_ptr<RamCondition> lhs
    - unique_ptr<RamCondition> rhs
}
@enduml)

This class represents a conjunction of two __RamCondition__. True if both conditions are true. Support short circuit.

### RamNegation

[[images/Ram/RamNegation.svg]]

[plantuml source code]: # (
@startuml RamNegation
hide circle
skinparam classAttributeIconSize 0

class RamNegation{
    - unique_ptr<RamCondition> operand
}
@enduml)
This class holds a pointer to another _RamCondition_. Represents the negation of
the operand.

### RamConstraint

[[images/Ram/RamConstraint.svg]]

[plantuml source code]: # (
@startuml RamConstraint
hide circle
skinparam classAttributeIconSize 0

class RamNegation{
    - BianaryConstraintOp op
    - unique_ptr<RamExpression> lhs
    - unique_ptr<RamExpression> rhs
}
@enduml)

This class holds two _RamExpression_ operands, has various logic operators ('<', '==', etc).
This class represents a constraint condition, should be evaluated to true if the constraint holds between two operands.

### RamEmptinessCheck

[[images/Ram/RamEmptinessCheck.svg]]

[plantuml source code]: # (
@startuml RamEmptinessCheck
hide circle
skinparam classAttributeIconSize 0

class RamEmptinessCheck{
    - unique_ptr<RamRelationReference> relationRef
}
@enduml)

This class holds a target relation, represents an emptiness check operation on the target relation.

### RamExistenceCheck & RamProvenanceExistenceCheck

[[images/Ram/RamExistenceCheck&RamProvenanceExistenceCheck.svg]]

[plantuml source code]: # (
@startuml RamExistenceCheck&RamProvenanceExistenceCheck
hide circle
skinparam classAttributeIconSize 0

abstract class RamEmptinessCheck{
    - unique_ptr<RamRelationReference> relationRef
    - vector<unique_ptr<RamExpression>> values
}
@enduml)

In addition to a target relation, they also have an array of _RamExpression_ called __values__, which serves as a pattern. 
These classes represent a check operation on the target relation against the given pattern. Should be evaluated to true if any tuple in the target relation matches the pattern.

## RamExpression

[[images/Ram/RamExpression.svg]]

[PlantUML source code]: # (
@startuml RamExpression
hide circle
skinparam classAttributeIconSize 0

abstract class RamExpression
class RamIntrinsicOperator
class RamUserDefinedOperator
class RamElementAccess
class RamNumber
class RamAutoIncrement
class RamPackRecord
class RamArgument

RamExpression <-- RamIntrinsicOperator
RamExpression <-- RamUserDefinedOperator
RamExpression <-- RamElementAccess
RamExpression <-- RamNumber
RamExpression <-- RamAutoIncrement
RamExpression <-- RamPackRecord
RamExpression <-- RamArgument

class RamIntrinsicOperator {
    - FunctorOp operation
    - vector<unique_ptr<RamExpression>> arguments
}

class RamUserDefinedOperator {
    - vector<unique_ptr<RamExpression>> arguments
    - string name
    - string type
}

class RamElementAccess {
    - size_t identifier
    - size_t element
    - unique_ptr<RamRelationReference> relationRef
}

class RamNumber {
    - RamDomain constant
}

class RamPackRecord{
    - vector<unique_ptr<RamExpression>> arguments
}

class RamArgument {
    - size_t number
}
@enduml)

Representing an expression in RAM program.

### RamIntrinsicOperator

[[images/Ram/RamIntrinsicOperator.svg]]

[plantuml source code]: # (
@startuml RamIntrinsicOperator
class RamIntrinsicOperator {
    - FunctorOp operation
    - vector<unique_ptr<RamExpression>> arguments
}
@enduml)

Representing a unary / binary / ternary operation that applies to the arguments.

### RamUserDefinedOperator

[[images/Ram/RamUserDefinedOperator.svg]]


[plantuml source code]: # (
@startuml RamUserDefinedOperator
class RamUserDefinedOperator {
    - vector<unique_ptr<RamExpression>> arguments
    - string name
    - string type
}
@enduml)

Representing a User-defined function.

### RamElementAccess

[[images/Ram/RamElementAccess.svg]]

[plantuml source code]: # (
@startuml RamElementAccess
class RamElementAccess {
    - size_t identifier
    - size_t element
    - unique_ptr<RamRelationReference> relationRef
}
@enduml)
This class represents a select action.
The element to be selected is located in the program's run time environment, identified by
__identifier__ and __element__ attributes.

### RamNumber

[[images/Ram/RamNumber.svg]]

[plantuml source code]: # (
@startuml RamNumber
class RamNumber {
    - RamDomain constant
}
@enduml)
This class represents a numeric value in RAM program.

### RamAutoIncrement

[[images/Ram/RamAutoIncrement.svg]]

Evaluating this expression should increase the RAM's counter by one.

### RamPackRecord

[[images/Ram/RamPackRecord.svg]]

[plantuml source code]: # (
@startuml RamPackRecord
class RamPackRecord{
    - vector<unique_ptr<RamExpression>> arguments
}
@enduml)
A pack operation. Pack the results __arguments__ into a reference.

### RamArgument

[[images/Ram/RamArgument.svg]]

[plantuml source code]: # (
@startuml RamArgument
class RamArgument {
    - size_t number
}
@enduml)
Access arguments of a subroutine. 


## RamStatement Overall

[[images/Ram/RamStatementOverall.svg]]

[PlantUML source code]: # (
@startuml RamStatementOverall
hide circle
skinparam classAttributeIconSize 0
scale 2/3

abstract class RamStatement
class RamRelationStatement
class RamCreate
class RamLoad
class RamStore
class RamClear
class RamDrop
class RamMerge
class RamSwap
class RamFact
class RamLogSize
class RamQuery
class RamSequence
class RamParallel
class RamLoop
class RamExit
class RamLogTimer
class RamDebugInfo
class RamStratum

RamStatement <|-down- RamRelationStatement
RamRelationStatement <-down- RamCreate
RamRelationStatement <-down- RamLoad
RamRelationStatement <-down- RamStore
RamRelationStatement <-down- RamClear
RamRelationStatement <-down- RamDrop
RamRelationStatement <-down- RamFact
RamRelationStatement <-down- RamLogSize
RamStatement <-- RamMerge
RamStatement <-- RamSwap
RamStatement <-- RamQuery
RamStatement <-- RamSequence
RamStatement <-down- RamParallel
RamStatement <-down- RamLoop
RamStatement <-down- RamExit
RamStatement <-down- RamLogTimer
RamStatement <-down- RamDebugInfo
RamStatement <-- RamStratum

class RamRelationStatement {
    - unique_ptr<RemRelationReference> relationRef
}

class RamLoad {
    - vector<IODirectives> ioDirectives
}

class RamStore {
    - vector<IODirectives> ioDirectives
}

class RamFact {
    - vector<unique_ptr<RamExpression>> values
}

class RamLogSize {
    - string message
}

class RamMerge {
    - unique_ptr<RamRelationReference> targetRef
    - unique_ptr<RamRelationReference> sourceRef
}

class RamSwap {
    - unique_ptr<RamRelationReference> first
    - unique_ptr<RamRelationReference> second
}

class RamQuery {
    - unique_ptr<RamOperation> operation
}

class RamSequence {
    - vector<unique_ptr<RamStatement>> statements
}

class RamParallel {
    - vector<unique_ptr<RamStatement>> statements
}

class RamLoop {
    - unique_ptr<RamStatement> body
}

class RamExit {
    - unique_ptr<RamCondition> body
}

class RamLogTimer {
    - unique_ptr<RamStatement> statement
    - string message
    - unique_ptr<RamRelationReference> relationRef
}

class RamDebugInfo {
    - unique_ptr<RamStatement> statement
    - string message
}

class RamStratum {
    - unique_ptr<RamStatement> body
    - int index
}

@enduml)




### RamStatement

[[images/Ram/RamStatement.svg]]

[PlantUML source code]: # (
@startuml RamStatement
hide circle
skinparam classAttributeIconSize 0
scale 2/3

abstract class RamStatement
class RamMerge
class RamSwap
class RamQuery
class RamSequence
class RamParallel
class RamLoop
class RamExit
class RamLogTimer
class RamDebugInfo
class RamStratum

RamStatement <|-down- RamRelationStatement
RamStatement <-- RamMerge
RamStatement <-- RamSwap
RamStatement <-- RamQuery
RamStatement <-- RamSequence
RamStatement <-- RamParallel
RamStatement <-down- RamLoop
RamStatement <-down- RamExit
RamStatement <-down- RamLogTimer
RamStatement <-down- RamDebugInfo
RamStatement <-down- RamStratum

class RamRelationStatement {
    - unique_ptr<RemRelationReference> relationRef
}

class RamMerge {
    - unique_ptr<RamRelationReference> targetRef
    - unique_ptr<RamRelationReference> sourceRef
}

class RamSwap {
    - unique_ptr<RamRelationReference> first
    - unique_ptr<RamRelationReference> second
}

class RamQuery {
    - unique_ptr<RamOperation> operation
}

class RamSequence {
    - vector<unique_ptr<RamStatement>> statements
}

class RamParallel {
    - vector<unique_ptr<RamStatement>> statements
}

class RamLoop {
    - unique_ptr<RamStatement> body
}

class RamExit {
    - unique_ptr<RamCondition> body
}

class RamLogTimer {
    - unique_ptr<RamStatement> statement
    - string message
    - unique_ptr<RamRelationReference> relationRef
}

class RamDebugInfo {
    - unique_ptr<RamStatement> statement
    - string message
}

class RamStratum {
    - unique_ptr<RamStatement> body
    - int index
}
@enduml)

### RamMerge 

[[images/Ram/RamMerge.svg]]

[PlantUML source code]: # (
@startuml RamMerge
class RamMerge {
    - unique_ptr<RamRelationReference> targetRef
    - unique_ptr<RamRelationReference> sourceRef
}
@enduml)
A merge operation, merge the tuples from the source relation into the target relation.

### RamSwap

[[images/Ram/RamSwap.svg]]

[PlantUML source code]: # (
@startuml RamSwap
class RamSwap {
    - unique_ptr<RamRelationReference> first
    - unique_ptr<RamRelationReference> second
}
@enduml)
A swap operation, swap the content of two relations.

### RamQuery

[[images/Ram/RamQuery.svg]]

[PlantUML source code]: # (
@startuml RamQuery
class RamQuery {
    - unique_ptr<RamOperation> operation
}
@enduml)
Start of a RAM query operation. Please check RamOperation.

### RamSequence

[[images/Ram/RamSequence.svg]]

[PlantUML source code]: # (
@startuml RamSequence
class RamSequence {
    - vector<unique_ptr<RamStatement>> statements
}
@enduml)
This class hold a list of _RamStatement_ that should be executed in sequence.

### RamParallel

[[images/Ram/RamParallel.svg]]

[PlantUML source code]: # (
@startuml RamParallel
class RamParallel {
    - vector<unique_ptr<RamStatement>> statements
}
@enduml)
This class hold a list of _RamStatement_ that should be executed in parallel.

### RamLoop

[[images/Ram/RamLoop.svg]]

[PlantUML source code]: # (
@startuml RamLoop
class RamParallel {
    - unique_ptr<RamStatement> body
}
@enduml)
This class represents an infinite loop, the body should be evaluated infinitely. 
A RamLoop instance should always have at least one RamExit object inside of __body__.
See _RamExit_.

### RamExit

[[images/Ram/RamExit.svg]]

[PlantUML source code]: # (
@startuml RamExit
class RamExit {
    - unique_ptr<RamCondition> condition
}
@enduml)
Represent a terminate condition.  
This statement should always occur inside a _RamLoop_ and will cause the loop to terminate if the _RamCondition_ is true.

### RamLogTimer

[[images/Ram/RamLogTimer.svg]]

[PlantUML source code]: # (
@startuml RamLogTimer
class RamLogTimer {
    - unique_ptr<RamStatement> statement
    - string message
    - unique_ptr<RamRelationReference> relationRef
}
@enduml)
This class is for profiling purpose, logs the execution time of the __statement__.

### RamDebugInfo

[[images/Ram/RamDebugInfo.svg]]

[PlantUML source code]: # (
@startuml RamDebugInfo
class RamLogTimer {
    - unique_ptr<RamStatement> statement
    - string message
}
@enduml)
This class is for debugging purpose.

### RamStratum

[[images/Ram/RamStratum.svg]]

[PlantUML source code]: # (
@startuml RamStratum
class RamStratum {
    - unique_ptr<RamStatement> body
    - int index
}
@enduml)
This class present the strata of the program.


### RamRelationStatement

[[images/Ram/RamRelationStatement.svg]]

[PlantUML source code]: # (
@startuml RamRelationStatement
hide circle
skinparam classAttributeIconSize 0

class RamRelationStatement
class RamCreate
class RamLoad
class RamStore
class RamClear
class RamDrop
class RamFact
class RamLogSize

RamRelationStatement <-- RamCreate
RamRelationStatement <-- RamLoad
RamRelationStatement <-- RamStore
RamRelationStatement <-- RamClear
RamRelationStatement <-- RamDrop
RamRelationStatement <-- RamFact
RamRelationStatement <-- RamLogSize

class RamRelationStatement {
    - unique_ptr<RemRelationReference> relationRef
}

class RamLoad {
    - vector<IODirectives> ioDirectives
}

class RamStore {
    - vector<IODirectives> ioDirectives
}

class RamFact {
    - vector<unique_ptr<RamExpression>> values
}

class RamLogSize {
    - string message
}
@enduml
)

Statements that take on a specific relation.

### RamCreate
A create action. Represent a creation of a new relation.

### RamLoad

[[images/Ram/RamLoad.svg]]

[PlantUML source code]: # (
@startuml RamLoad
class RamLoad {
    - vector<IODirectives> ioDirectives
}
@enduml)
This class hold a list of IOs, this class represents a write action.
Output the content of a _RamRelationReference_ through the IOs.

### RamStore

[[images/Ram/RamStore.svg]]

[PlantUML source code]: # (
@startuml RamStore
class RamStore {
    - vector<IODirectives> ioDirectives
}
@enduml)
This class hold a list of IOs, this class represents a read action. 
Read the content through IOs and store in the target _RamRelationReference_.

### RamClear

A clear operation. Clean the content in a target relation.

### RamDrop
A drop operation. Remove the target relation.

### RamFact

[[images/Ram/RamFact.svg]]

[PlantUML source code]: # (
@startuml RamFact
class RamFact {
    - vector<unique_ptr<RamExpression>> values
}
@enduml)
Representing a fact in a relation.

### RamLogSize

[[images/Ram/RamLogSize.svg]]

[PlantUML source code]: # (
@startuml RamLogSize
class RamLogSize {
    - string message
}
@enduml)
Log the size of the target relation and a logging message.


## RamOperation

[[images/Ram/RamOperation.svg]]

[PlantUML source code]: # (
@startuml RamOperation
hide circle
skinparam classAttributeIconSize 0

abstract class RamOperation
class RamNestedOperation
class RamSearch
class RamRelationSearch
class RamScan
class RamIndexScan
class RamUnpackRecord
class RamAggregate
class RamFilter
class RamProject
class RamReturn

RamOperation <|-- RamNestedOperation
RamSearch <|-- RamRelationSearch
RamSearch <-- RamUnpackRecord
RamSearch <-- RamAggregate
RamOperation <-- RamProject
RamOperation <-- RamReturn
RamNestedOperation <-- RamFilter
RamNestedOperation <|-- RamSearch
RamRelationSearch <-- RamScan
RamRelationSearch <-- RamIndexScan

class RamNestedOperation {
    - unique_ptr<RamOperation> nestedOperation
    - string profileText
}

class RamSearch {
    - size_t identifier
}

class RamRelationSearch {
    - unique_ptr<RamRelationReference> relationRef
}

class RamIndexScan {
    - vector<unique_ptr<RamExpression>> queryPattern
}

class RamUnpackRecord {
    - size_t refLevel
    - size_t refPos
    - size_t arity
}

class RamAggregate {
    - enum Function
}

class RamFilter {
    - unique_ptr<RamCondition> condition
}

class RamProject {
    - unique_ptr<RamRelationReference> relationRef
    - vector<unique_ptr<RamExpression>> expressions
}

class RamReturn {
    - vector<unique_ptr<RamExpression>> expressions
}


@enduml)

### RamNestedOperation

[[images/Ram/RamNestedOperation.svg]]

[PlantUML source code]: # (
@startuml RamNestedOperation
class RamNestedOperation {
    - unique_ptr<RamOperation> nestedOperation
    - string profileText
}
@enduml)
This class represents an operation with a nested operation. 

### RamFilter

[[images/Ram/RamFilter.svg]]

[PlantUML source code]: # (
@startuml RamFilter
class RamFilter {
    - unique_ptr<RamCondition> condition
}
@enduml)

A nested operation. A list of tuples that satisfied the __condition__ will be filtered out. Then apply __nestedOperation__ on those tuples.

### RamSearch

[[images/Ram/RamSearch.svg]]

[PlantUML source code]: # (
@startuml RamSearch
class RamFilter {
    - size_t identifier
}
@enduml)
This class represents a search action.

### RamRelationSearch

[[images/Ram/RamRelationSearch.svg]]

[PlantUML source code]: # (
@startuml RamRelationSearch
class RamRelationSearch {
    - unique_ptr<RamRelationReference> relationRef
}
@enduml)
This class represents a search action on a specific relation.

### RamScan
Perform __nestedOperation__ on all tuples in the target relation.

### RamIndexScan

[[images/Ram/RamIndexScan.svg]]

[PlantUML source code]: # (
@startuml RamIndexScan
class RamIndexScan {
    - vector<unique_ptr<RamExpression>> queryPattern
}
@enduml)
Perform __nestedOperation__ on all tuples in the target relation that match the
pattern __queryPattern__.


### RamUnpackRecord

[[images/Ram/RamUnpackRecord.svg]]

[PlantUML source code]: # (
@startuml RamUnpackRecord
class RamUnpackRecord {
    - size_t refLevel
    - size_t refPos
    - size_t arity
}
@enduml)
Look up the record based on __refLevel__ and __refPos__. 
Save the result into the run time environment.

### RamAggregate

[[images/Ram/RamAggregate.svg]]

[PlantUML source code]: # (
@startuml RamAggregate
class RamAggregate {
    - enum Function
}
@enduml)
An aggregate operation, see example in

### RamProject

[[images/Ram/RamProject.svg]]

[PlantUML source code]: # (
@startuml RamProject
class RamProject {
    - unique_ptr<RamRelationReference> relationRef
    - vector<unique_ptr<RamExpression>> expressions
}
@enduml)
Project the result of __expressions__ into the target relation.

### RamReturn

[[images/Ram/RamReturn.svg]]

[PlantUML source code]: # (
@startuml RamReturn
class RamReturn {
    - vector<unique_ptr<RamExpression>> expressions
}
@enduml)
Return the result of __expressions__.

