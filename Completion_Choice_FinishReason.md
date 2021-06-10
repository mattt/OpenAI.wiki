# Completion.Choice.FinishReason

The reason why the completion finished.

``` swift
public enum FinishReason: String, Codable 
```

## Inheritance

`Codable`, `String`

## Enumeration Cases

### `length`

The completion finished because it reached a maximum token limit.

``` swift
case length
```

### `stop`

The completion finished because it encountered a stop word.

``` swift
case stop
```
