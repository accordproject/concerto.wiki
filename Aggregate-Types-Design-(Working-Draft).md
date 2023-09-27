> This is a working draft document and **is not representative of the final implementation**.

A specification for introducing aggregate types into the Concerto language.

For example:

```cs
map AddressBook {
  o GUID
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

list Friends {
  o Person
}

concept MyConcept {
  o AddressBook people
  o MyFruit fruit
  o Party party1
}
```


## Definitions

These definitions are used in the worked examples in this document.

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

The `map` declaration holds key-value pairs and remembers the original insertion order of the keys. 

## Examples

```cs
namespace com.acme@1.0.0

map Dictionary {
  o String
  o String
}

map Checklist {
  o String
  o Boolean
}

map Timeline {
  o DateTime // similarly for any primitive type, except Integer, Long, Double.
  o Activity
}

map AddressBook {
  o GUID // similarly for scalars that extend one of the supported primitive key types.
  o Person
}

map AddressBook2 {
  o GUID
  --> Person
}

map StateMachine {
  o Phase
  o String
}

map Library {
  o String
  o Dictionary
}

map MarriageRegister {
  o Person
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
  o MarriageRegister marriages // complex key

  // NOT SUPPORTED
  // --> Dictionary record1
}

// NOT SUPPORTED
// map Bad {
//   o Thing
//   o Person
// }

```

Imports
```
import com.acme@1.0.0.Dictionary
```

## Specification

1. Each `map` declaration must have two properties.
2. The first properties indicates the type of the key in the map.
2. The second property indicates the type of the value in the map.
3. Ordering of values in a map follows the insertion order.
4. Maps should be implemented using the JavaScript [`Map` object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map). We inherit the semantics of that implementation here.
5. Serialization and deserialization should maintain the order of elements in the object.
6. The fully qualified type name follow the same format as for `concept` declarations, e.g. `namespace@version.TypeName`


## Serialization

Concerto maps are serialized to JSON objects with keys serialized to strings. This why we don't allow number index types. The value is the normal JSON serialization of the value.

```json
{
 "$class": "com.acme@1.0.0.AddressBook",
 "value": {
    "123-34-12-1234": { "$class": "Person", ... },
    "234-45-56-1234": { "$class": "Person", ... }
 }
}
```

## Code Generation

Impact on code generation tools: [TBD]

- TypeScript: `map` in Concerto should become TypeScript `Record<S, T>` types.

# Sets

The `set` declaration lets you store unique values for a type. Supported types a primitive values, identified complex types, enums and relationships.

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

set RelationshipSet {
  --> Person
}

```
 
## Specification

1. A value in a set must only appear once.
2. The order of values in a set respects the order that entries were added to the set.
3. Sets should be implemented using the JavaScript [`Set` object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set). We inherit the semantics of that implementation here.
6. The fully qualified type name follow the same format as for `concept` declarations, e.g. `namespace@version.TypeName`

## Serialization

```json
{ "$class": "com.acme@1.0.0.StringSet", "value": ["foo", "bar", "baz"] }

{ "$class": "com.acme@1.0.0.EnumSet", "value": ["ONE", "TWO"] }

{ "$class": "com.acme@1.0.0.ComplexTypeSet", "value": [{ "$class": "Person", ... }, { "$class": "Person", ... }]  }

{ "$class": "com.acme@1.0.0.RelationshipSet", "value": ["resource1", "resource2"]  }
```

## Code Generation

Impact on code generation tools: [TBD]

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

## Code Generation

Impact on code generation tools: [TBD]