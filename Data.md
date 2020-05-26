# Data

``` swift
public class Data
```

## Initializers

### `init(name:features:dmatrix:)`

``` swift
public init(name: String, features: [Feature]? = nil, dmatrix: UnsafeMutablePointer<DMatrixHandle?>) throws
```

### `init(name:values:shape:label:weight:baseMargin:features:missingValue:threads:)`

``` swift
public init(name: String, values: [Float], shape: Shape, label: [Float]? = nil, weight: [Float]? = nil, baseMargin: [Float]? = nil, features: [Feature]? = nil, missingValue: Float = Float.greatestFiniteMagnitude, threads: Int = 0) throws
```

### `init(name:file:format:features:labelColumn:label:weight:baseMargin:silent:fileQuery:)`

``` swift
public init(name: String, file: String, format: DataFormat = .csv, features: [Feature]? = nil, labelColumn: Int? = nil, label: [Float]? = nil, weight: [Float]? = nil, baseMargin: [Float]? = nil, silent: Bool = true, fileQuery: [String] = []) throws
```

## Properties

### `name`

``` swift
var name: String
```

### `_features`

``` swift
var _features: [Feature]?
```

### `dmatrix`

``` swift
var dmatrix: UnsafeMutablePointer<DMatrixHandle?>
```

### `pointee`

``` swift
var pointee: DMatrixHandle?
```

## Methods

### `save(to:silent:)`

``` swift
public func save(to path: String, silent: Bool = true) throws
```

### `saveFeatureMap(to:)`

``` swift
public func saveFeatureMap(to path: String) throws
```

### `rowCount()`

``` swift
public func rowCount() throws -> Int
```

### `columnCount()`

``` swift
public func columnCount() throws -> Int
```

### `shape()`

``` swift
public func shape() throws -> Shape
```

### `slice(indexes:newName:allowGroups:)`

``` swift
public func slice(indexes: [Int], newName: String? = nil, allowGroups: Bool = false) throws -> Data
```

### `slice(indexes:newName:allowGroups:)`

``` swift
public func slice(indexes: Range<Int>, newName: String? = nil, allowGroups: Bool = false) throws -> Data
```

### `setUIntInfo(field:values:)`

``` swift
public func setUIntInfo(field: String, values: [UInt32]) throws
```

### `setFloatInfo(field:values:)`

``` swift
public func setFloatInfo(field: String, values: [Float]) throws
```

### `getUIntInfo(field:)`

``` swift
public func getUIntInfo(field: UIntField) throws -> [UInt32]
```

### `getFloatInfo(field:)`

``` swift
public func getFloatInfo(field: FloatField) throws -> [Float]
```

### `set(field:values:)`

``` swift
public func set(field: UIntField, values: [UInt32]) throws
```

### `set(field:values:)`

``` swift
public func set(field: FloatField, values: [Float]) throws
```

### `set(label:)`

``` swift
public func set(label: [Float]) throws
```

### `set(weight:)`

``` swift
public func set(weight: [Float]) throws
```

### `set(baseMargin:)`

``` swift
public func set(baseMargin: [Float]) throws
```

### `set(group:)`

``` swift
public func set(group: [UInt32]) throws
```

### `set(features:)`

``` swift
public func set(features: [Feature]?) throws
```

### `label()`

``` swift
public func label() throws -> [Float]
```

### `weight()`

``` swift
public func weight() throws -> [Float]
```

### `baseMargin()`

``` swift
public func baseMargin() throws -> [Float]
```

### `group()`

``` swift
public func group() throws -> [UInt32]
```

### `features()`

``` swift
public func features() throws -> [Feature]
```
