# Engine

Engines describe and provide access to the various models available in the API.

``` swift
public struct Engine: Hashable, Identifiable, Codable 
```

OpenAI’s API provides access to several different engines - Ada, Babbage, Curie and Davinci.

While Davinci is generally the most capable engine,
the other engines can perform certain tasks extremely well and in some cases significantly faster.
The other engines have cost advantages.
For example, Curie can perform many of the same tasks as Davinci,
but faster and for 1/10th the cost.
We encourage developers to experiment with using the other models
and try to find the one that’s the most efficient for your application.

https://beta.openai.com/docs/engines

## Inheritance

`Codable`, `Comparable`, `Hashable`, `Identifiable`

## Properties

### `id`

``` swift
public let id: ID
```

### `owner`

``` swift
public let owner: String
```

### `ready`

``` swift
public let ready: Bool
```

### `creationDate`

``` swift
public var creationDate: Date? 
```

## Operators

### `<`

``` swift
public static func < (lhs: Engine, rhs: Engine) -> Bool 
```
