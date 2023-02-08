# Aggregate Types

A specification for introducing aggregate types into the Concerto language.

For example, in the Concerto Modelling Language:

```cs
map AddressBook {
  o GUID key
  o Person
}

set MyFruit {
  o Fruit
}

union Party {
  o Individual
  o Corporation
  o Charity
}

concept MyConcept {
  o AddressBook people
  o MyFruit fruit
  o Party party1
}
```


## Definitions

These definitions are used in future examples

```cs
concept Thing {}

concept Person identified {}

enum Phase {
  o ONE
  o TWO
}

scalar GUID extends String

event Activity {}
```

# Map
## Examples
These examples use the type variable syntax (e.g. with implicit generic type declaration of Record<S, T>. Although they all can be represented in all other syntax alternatives too.

```cs
map Dictionary {
  o String key
  o String
}

map Checklist {
  o String key
  o Boolean
}

map Timeline {
  o DateTime key  // similarly for any primitive type
  o Activity
}

map AddressBook {
  o GUID key
  o Person
}

map AddressBook2 {
  o GUID key
  --> Person
}

map StateMachine {
  o Phase key
  o String
}

map Library {
  o String key
  o Dictionary
}

map Marriage {
  o Person key
  o Person
}

concept Concept {
  o Dictionary dictionary
  o Checklist checklist
  o Timeline timeline
  o AddressBook addressBook
  o AddressBook remoteEmployees
  o StateMachine state
  o Dictionary[] arrayOfRecords
  o Dictionary optionalRecord optional
  o Library library // nested record
  o Marriage marriages // complex key

  // NOT SUPPORTED
  // --> Dictionary record1
}

// NOT SUPPORTED
// map Bad {
//   o Thing key
//   o Person
// }

```

## Specification

1. Each `map` declaration must have two properties.
2. One (and only one) of the properties is modified by a `key` modifier to indicate that it is the type of the key in the map. 
3. ...

## Serialization

```json
{
  "123-34-12-1234": { "$class": "Person", ... },
  "234-45-56-1234": { "$class": "Person", ... }
}
```

# Sets
## Examples
```cs

set StringSet {
  o String // similarly for any primitive type, or scalar
}

set EnumSet {
  o Phase
}

set ComplexTypeSet {
  o Person
}

```
 
## Specification

1. ...

## Serialization

```json
[TBD]
```

# Union
## Example
```cs
union Party {
  o Individual
  o Corporation
  o Charity
}

concept Agreement {
  o Party party
}
```

## Specification

1. ...

## Serialization

```json
[TBD]
```