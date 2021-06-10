# Completion

The result of a completion request.

``` swift
public struct Completion: Hashable, Identifiable 
```

Given a prompt, the model will return one or more predicted completions,
and can also return the probabilities of alternative tokens at each position.

## Inheritance

`Codable`, `Hashable`, `Identifiable`

## Properties

### `id`

A unique identifier for the completion.

``` swift
public let id: String
```

### `choices`

The completion choices.

``` swift
public let choices: [Choice]
```

### `creationDate`

A timestamp for when the completion was generated.

``` swift
public var creationDate: Date 
```

### `engine`

The engine used to generate the completion.

``` swift
public let engine: Engine.ID
```
