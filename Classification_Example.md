# Classification.Example

A classification example.

``` swift
public struct Example: Hashable 
```

## Inheritance

`Codable`, `Hashable`

## Initializers

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws 
```

## Properties

### `source`

The source of the example.

``` swift
public let source: Source
```

### `label`

The classification label for the example.

``` swift
public let label: String
```

### `text`

The text of the example.

``` swift
public let text: String
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws 
```
