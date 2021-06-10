# Classification.Example.Source

The source of an example.

``` swift
public enum Source: Hashable 
```

## Inheritance

`Hashable`

## Enumeration Cases

### `document`

A document identified by its position.

``` swift
case document(Int)
```

### `file`

A file

``` swift
case file(File.ID)
```
