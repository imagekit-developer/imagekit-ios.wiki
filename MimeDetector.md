# MimeDetector

``` swift
public struct MimeDetector
```

## Initializers

### `init(data:​)`

``` swift
public init(data:​ Data)
```

### `init(bytes:​)`

``` swift
public init(bytes:​ [UInt8])
```

## Methods

### `mimeType(data:​)`

A static method to get the `MimeType` that matches the given file data

``` swift
static public func mimeType(data:​ Data) -> MimeType?
```

#### Returns

Optional<MimeType>

### `mimeType(bytes:​)`

A static method to get the `MimeType` that matches the given bytes

``` swift
static public func mimeType(bytes:​ [UInt8]) -> MimeType?
```

#### Returns

Optional<MimeType>

### `mimeType(mimeDetector:​)`

Get the `MimeType` that matches the given `MimeDetector` instance

``` swift
static public func mimeType(mimeDetector:​ MimeDetector) -> MimeType?
```

#### Returns

Optional<MimeType>

### `readBytes(count:​)`

Read bytes from file data

``` swift
public func readBytes(count:​ Int) -> [UInt8]
```

#### Parameters

  - count:​ - count:​ Number of bytes to be read

#### Returns

Bytes represented with `[UInt8]`
