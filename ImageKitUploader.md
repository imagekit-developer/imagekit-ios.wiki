# ImageKitUploader

``` swift
public class ImageKitUploader
```

## Methods

### `upload(file:​fileName:​useUniqueFilename:​tags:​folder:​isPrivateFile:​customCoordinates:​responseFields:​signatureHeaders:​progress:​completion:​)`

``` swift
public func upload(file:​ Data, fileName:​ String, useUniqueFilename:​ Bool = true, tags:​ [String] = [], folder:​ String? = "/", isPrivateFile:​ Bool? = false, customCoordinates:​ String? = "", responseFields:​ String? = "", signatureHeaders:​ [String:​ String]? = [String:​ String](), progress:​ ((Progress) -> Void)? = nil, completion:​ @escaping (Result<UploadAPIResponse>)-> Void)
```

### `upload(file:​fileName:​useUniqueFilename:​tags:​folder:​isPrivateFile:​customCoordinates:​responseFields:​signatureHeaders:​progress:​completion:​)`

``` swift
public func upload(file:​ UIImage, fileName:​ String, useUniqueFilename:​ Bool = true, tags:​ [String] = [], folder:​ String? = "/", isPrivateFile:​ Bool? = false, customCoordinates:​ String? = "", responseFields:​ String? = "", signatureHeaders:​ [String:​ String]? = [String:​ String](), progress:​ ((Progress) -> Void)? = nil, completion:​ @escaping (Result<UploadAPIResponse>)-> Void)
```

### `upload(file:​fileName:​useUniqueFilename:​tags:​folder:​isPrivateFile:​customCoordinates:​responseFields:​signatureHeaders:​progress:​completion:​)`

``` swift
public func upload(file:​ String, fileName:​ String, useUniqueFilename:​ Bool = true, tags:​ [String] = [], folder:​ String? = "/", isPrivateFile:​ Bool? = false, customCoordinates:​ String? = "", responseFields:​ String? = "", signatureHeaders:​ [String:​ String]? = [String:​ String](), progress:​ ((Progress) -> Void)? = nil, completion:​ @escaping (Result<UploadAPIResponse>)-> Void)
```
