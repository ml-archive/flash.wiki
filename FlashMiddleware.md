# FlashMiddleware

Middleware that passes along any flashes from the session to the next incoming request.

``` swift
public struct FlashMiddleware: Middleware 
```

## Inheritance

`Middleware`

## Initializers

### `init()`

``` swift
public init() 
```

## Methods

### `respond(to:chainingTo:)`

``` swift
public func respond(to request: Request, chainingTo next: Responder) -> EventLoopFuture<Response> 
```
