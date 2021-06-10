# Sampling

The sampling method used by a model in completing a request.

``` swift
public enum Sampling: Hashable 
```

## Inheritance

`Hashable`

## Enumeration Cases

### `temperature`

Sampling temperature.

``` swift
case temperature(Double)
```

Higher values means the model will take more risks.
Try 0.9 for more creative applications,
and 0 (argmax sampling) for ones with a well-defined answer.

### `nucleus`

Nucleus sampling.

``` swift
case nucleus(Double)
```

The model considers the results of the tokens with top\_p probability mass.
So 0.1 means only the tokens comprising the top 10% probability mass are considered.
