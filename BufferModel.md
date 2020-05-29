# BufferModel

Tuple holding length of buffer along with it, so it can be easily read.

``` swift
public typealias BufferModel = (length: UInt64, data: UnsafeMutablePointer<UnsafePointer<Int8>?>)
```
