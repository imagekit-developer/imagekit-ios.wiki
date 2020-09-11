# ImageKit

``` swift
open class ImageKit:​ NSObject
```

## Inheritance

`NSObject`

## Initializers

### `init()`

``` swift
public override init()
```

### `init(clientPublicKey:​imageKitEndpoint:​transformationPosition:​authenticationEndpoint:​)`

``` swift
public init(clientPublicKey:​ String, imageKitEndpoint:​ String, transformationPosition:​ TransformationPosition = TransformationPosition.PATH, authenticationEndpoint:​ String? = "")
```

## Properties

### `clientPublicKey`

``` swift
var clientPublicKey:​ String! = ""
```

### `imageKitEndpoint`

``` swift
var imageKitEndpoint:​ String! = ""
```

### `authenticationEndpoint`

``` swift
var authenticationEndpoint:​ String? = ""
```

### `shared`

``` swift
let shared
```

## Methods

### `url(urlEndpoint:​path:​transformationPosition:​)`

``` swift
public func url(urlEndpoint:​ String = UserDefaults.standard.string(forKey:​ UserDefaultKeys.KEY_IMAGEKIT_URL_ENDPOINT)!, path:​ String, transformationPosition:​ TransformationPosition = TransformationPosition(rawValue:​ UserDefaults.standard.string(forKey:​ UserDefaultKeys.KEY_IMAGEKIT_TRANSFORMATION_POSITION)!)!) -> ImagekitUrlConstructor
```

### `url(src:​transformationPosition:​)`

``` swift
public func url(src:​ String, transformationPosition:​ TransformationPosition = TransformationPosition(rawValue:​ UserDefaults.standard.string(forKey:​ UserDefaultKeys.KEY_IMAGEKIT_TRANSFORMATION_POSITION)!)!) -> ImagekitUrlConstructor
```

### `uploader()`

``` swift
public func uploader() -> ImageKitUploader
```
