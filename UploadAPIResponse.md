# UploadAPIResponse

``` swift
public struct UploadAPIResponse:​ Codable
```

## Inheritance

`Codable`

## Properties

### `filePath`

``` swift
let filePath
```

### `fileType`

``` swift
let fileType:​ String?
```

### `url`

``` swift
let url
```

### `fileId`

``` swift
let fileId
```

### `name`

``` swift
let name
```

### `width`

``` swift
let width:​ Int?
```

### `height`

``` swift
let height
```

### `size`

``` swift
let size:​ Int
```

### `tags`

``` swift
let tags:​ [String]?
```

### `isPrivateFile`

``` swift
let isPrivateFile:​ Bool?
```

### `thumbnailUrl`

``` swift
let thumbnailUrl:​ String?
```

### `customCoordinates`

``` swift
let customCoordinates
```

### `metadata`

``` swift
let metadata
```

### `rawJSON`

``` swift
let rawJSON:​ String
```

## Methods

### `getRawResponse()`

``` swift
public func getRawResponse() -> String
```

### `getRawJson()`

``` swift
public func getRawJson() -> [String:​ Any]
```
