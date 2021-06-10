# Answers

The result of a question answering request.

``` swift
public struct Answers: Hashable 
```

Given a question, a set of documents, and some examples,
the API generates an answer to the question
based on the information in the set of documents.
This is useful for question-answering applications on sources of truth,
like company documentation or a knowledge base.

## Inheritance

`Codable`, `Hashable`

## Initializers

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws 
```

## Properties

### `completion`

The completion for the answer.

``` swift
public let completion: String
```

### `answers`

The possible answers.

``` swift
public let answers: [String]
```

### `engine`

The engine used to answer the question.

``` swift
public let engine: Engine.ID
```

### `searchEngine`

The engine used for searching.

``` swift
public let searchEngine: Engine.ID
```

### `selectedDocuments`

The documents selected for each answer.

``` swift
public let selectedDocuments: [Int: String]
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws 
```
