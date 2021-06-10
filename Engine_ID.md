# Engine.ID

A unique identifier for the engine.

``` swift
public enum ID: Hashable 
```

## Inheritance

`Codable`, `Comparable`, `CustomStringConvertible`, `ExpressibleByStringLiteral`, `Hashable`, `LosslessStringConvertible`

## Initializers

### `init(_:)`

``` swift
public init(_ description: String) 
```

### `init(stringLiteral:)`

``` swift
public init(stringLiteral value: String) 
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws 
```

## Enumeration Cases

### `ada`

Ada is usually the fastest model and can perform tasks like parsing text, address correction
and certain kinds of classification tasks that don’t require too much nuance.
Ada’s performance can often be improved by providing more context.

``` swift
case ada
```

Good at: Parsing text, simple classification, address correction, keywords

> 

### `babbage`

Babbage can perform straightforward tasks like simple classification.
It’s also quite capable when it comes to Semantic Search ranking
how well documents match up with search queries.

``` swift
case babbage
```

Good at: Moderate classification, semantic search classification

### `curie`

Curie is extremely powerful, yet very fast.
While Davinci is stronger when it comes to analyzing complicated text,
Curie is quite capable for many nuanced tasks like sentiment classification and summarization.
Curie is also quite good at answering questions
and performing Q\&A and as a general service chatbot.

``` swift
case curie
```

### `davinci`

Davinci is the most capable engine and can perform any task the other models can perform
and often with less instruction.
For applications requiring a lot of understanding of the content,
like summarization for a specific audience and content creative generation,
Davinci is going to produce the best results.
The trade-off with Davinci is that it costs more to use per API call
and other engines are faster.

``` swift
case davinci
```

Another area where Davinci shines is in understanding the intent of text.
Davinci is quite good at solving many kinds of logic problems
and explaining the motives of characters.
Davinci has been able to solve some of the most challenging AI problems
involving cause and effect.

Good at: Language translation, complex classification, text sentiment, summarization

### `other`

``` swift
case other(String)
```

## Properties

### `description`

``` swift
public var description: String 
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws 
```

## Operators

### `<`

``` swift
public static func < (lhs: Engine.ID, rhs: Engine.ID) -> Bool 
```
