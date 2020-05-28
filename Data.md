# Data

Data class used with XGBoost.

``` swift
public class Data
```

Data is encapsulation of DMatrixHandle, internal structure used by XGBoost,
which is optimized for both memory efficiency and training speed.

## Initializers

### `init(name:features:dmatrix:)`

Initialize Data with an existing DMatrixHandle pointer.

``` swift
public init(name: String, features: [Feature]? = nil, dmatrix: UnsafeMutablePointer<DMatrixHandle?>) throws
```

#### Parameters

  - name: - name: Name of dataset.
  - features: - features: Array describing features in this dataset.
  - dmatrix: - dmatrix: DMatrixHandle pointer.

### `init(name:values:shape:label:weight:baseMargin:features:missingValue:threads:)`

Initialize Data.

``` swift
public init(name: String, values: [Float], shape: Shape, label: [Float]? = nil, weight: [Float]? = nil, baseMargin: [Float]? = nil, features: [Feature]? = nil, missingValue: Float = Float.greatestFiniteMagnitude, threads: Int = 0) throws
```

#### Parameters

  - name: - name: Name of dataset.
  - values: - values: Values source.
  - shape: - shape: Shape of resulting DMatrixHandle.
  - weight: - weight: Weight for each instance.
  - baseMargin: - baseMargin: Set base margin of booster to start from.
  - features: - features: Names and types of features.
  - missingValue: - missingValue: Value in the input data which needs to be present as a missing value.
  - threads: - threads: Number of threads to use for loading data when parallelization is applicable. If 0, uses maximum threads available on the system.

### `init(name:file:format:features:labelColumn:label:weight:baseMargin:silent:fileQuery:)`

Initialize Data from file.

``` swift
public init(name: String, file: String, format: DataFormat = .csv, features: [Feature]? = nil, labelColumn: Int? = nil, label: [Float]? = nil, weight: [Float]? = nil, baseMargin: [Float]? = nil, silent: Bool = true, fileQuery: [String] = []) throws
```

#### Parameters

  - name: - name: Name of dataset.
  - file: - file: File to laod from.
  - format: - format: Format of input file.
  - features: - features: Names and types of features.
  - labelColumn: - labelColumn: Which column is for label.
  - label: - label: Array of labels for data.
  - weight: - weight: Weight for each instance.
  - baseMargin: - baseMargin: Set base margin of booster to start from.
  - silent: - silent: Whether print messages during construction.
  - fileQuery: - fileQuery: Additional parameters that will be appended to the file path as query.

## Properties

### `name`

Name of dataset, for example, "train".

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

Pointer to underlying DMatrixHandle.

``` swift
var pointee: DMatrixHandle?
```

## Methods

### `save(to:silent:)`

Save DMatrixHandle to binary file.

``` swift
public func save(to path: String, silent: Bool = true) throws
```

#### Parameters

  - to: - to: File path.
  - silent: - silent: Whether print messages during construction.

### `saveFeatureMap(to:)`

Save feature map compatible with XGBoost\`s inputs.

``` swift
public func saveFeatureMap(to path: String) throws
```

#### Parameters

  - to: - to: Path where feature map will be saved.

### `rowCount()`

``` swift
public func rowCount() throws -> Int
```

#### Returns

The number of rows.

### `columnCount()`

``` swift
public func columnCount() throws -> Int
```

#### Returns

The number of columns.

### `shape()`

``` swift
public func shape() throws -> Shape
```

#### Returns

The shape of data, i.e. (rowCount(), columnCount()).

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
