# FlashProviding

``` swift
public protocol FlashProviding: AnyObject 
```

## Inheritance

`AnyObject`

## Default Implementations

### `flash(_:_:)`

``` swift
@discardableResult
    public func flash(_ type: Flash.Kind, _ message: String) -> Self 
```

## Requirements

### flashes

``` swift
var flashes: [Flash] 
```

### flash(\_:​\_:​)

``` swift
func flash(_ type: Flash.Kind, _ message: String) -> Self
```
