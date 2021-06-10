# File

An uploaded file.

``` swift
public struct File: Hashable, Identifiable 
```

Files are used to upload documents that can be used across features like
Answers, Search, and Classifications.

## Inheritance

`Codable`, `Hashable`, `Identifiable`

## Properties

### `id`

A unique identifier for the file.

``` swift
public let id: String
```

### `filename`

The filename.

``` swift
public let filename: String
```

### `size`

The size in bytes.

``` swift
public var size: Int
```

### `creationDate`

A timestamp for when the file was uploaded.

``` swift
public var creationDate: Date 
```
