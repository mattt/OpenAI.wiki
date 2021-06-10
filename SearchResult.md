# SearchResult

The result of a search request.

``` swift
public struct SearchResult: Codable 
```

Given a query and a set of documents or labels,
the model ranks each document based on its semantic similarity to the provided query.

## Inheritance

`Codable`, `Comparable`, `Hashable`

## Properties

### `document`

The index of the document returned as a search result.

``` swift
public let document: Int
```

### `score`

The relevance score assigned by the model.

``` swift
public let score: Double
```

### `metadata`

Metadata for the search result.

``` swift
public let metadata: [String: AnyCodable]?
```

## Methods

### `hash(into:)`

``` swift
public func hash(into hasher: inout Hasher) 
```

## Operators

### `<`

``` swift
public static func < (lhs: SearchResult, rhs: SearchResult) -> Bool 
```
