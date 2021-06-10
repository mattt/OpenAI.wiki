# Client.Error

An error returned by the OpenAI API.

``` swift
public struct Error: Swift.Error, Decodable 
```

## Inheritance

`CustomDebugStringConvertible`, `CustomStringConvertible`, `Decodable`, `LocalizedError`, `Swift.Error`

## Properties

### `type`

The type of error.

``` swift
public let type: String
```

### `code`

The error code, if any.

``` swift
public let code: Int?
```

### `param`

The parameter that caused the error.

``` swift
public let param: String?
```

### `message`

A message describing the error.

``` swift
public let message: String
```

### `description`

``` swift
public var description: String 
```

### `debugDescription`

``` swift
public var debugDescription: String 
```

### `errorDescription`

``` swift
public var errorDescription: String? 
```

### `failureReason`

``` swift
public var failureReason: String? 
```
