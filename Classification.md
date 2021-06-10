# Classification

The result of a classification request.

``` swift
public struct Classification: Hashable 
```

Given a query and a set of labeled examples,
the model will predict the most likely label for the query.
Useful as a drop-in replacement for any ML classification or text-to-label task.

## Inheritance

`Codable`, `Hashable`

## Properties

### `completion`

The completion for the classification.

``` swift
public let completion: String
```

### `label`

The classification label assigned by the model.

``` swift
public let label: String
```

### `engine`

The engine used to perform classification.

``` swift
public let engine: Engine.ID
```

### `searchEngine`

The engine used for searching.

``` swift
public let searchEngine: Engine.ID
```

### `selectedExamples`

The examples selected by the model in making its classification determination.

``` swift
public let selectedExamples: [Example]
```
