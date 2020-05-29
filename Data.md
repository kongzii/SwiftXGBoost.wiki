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
  - label: - label: Array of labels for data.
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

### `init(name:from:label:weight:baseMargin:features:missingValue:threads:)`

<dl>
<dt><code>canImport(TensorFlow)</code></dt>
<dd>

Initialize Data from Tensor.

``` swift
public convenience init(name: String, from values: Tensor<Float>, label: [Float]? = nil, weight: [Float]? = nil, baseMargin: [Float]? = nil, features: [Feature]? = nil, missingValue: Float = Float.greatestFiniteMagnitude, threads: Int = 0) throws
```

#### Parameters

  - name: - name: Name of dataset.
  - from: - from: 2D Tensor to get values from.
  - label: - label: Array of labels for data.
  - weight: - weight: Weight for each instance.
  - baseMargin: - baseMargin: Set base margin of booster to start from.
  - features: - features: Names and types of features.
  - missingValue: - missingValue: Value in the input data which needs to be present as a missing value.
  - threads: - threads: Number of threads to use for loading data when parallelization is applicable. If 0, uses maximum threads available on the system.

</dd>
</dl>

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

Slice and return a new Data that only contains `indexes`.

``` swift
public func slice(indexes: [Int], newName: String? = nil, allowGroups: Bool = false) throws -> Data
```

#### Parameters

  - indexes: - indexes: Array of indices to be selected.
  - newName: - newName: New name of the returned Data.
  - allowGroups: - allowGroups: Allow slicing of a matrix with a groups attribute.

#### Returns

A new data class containing only selected indexes.

### `slice(indexes:newName:allowGroups:)`

Slice and return a new Data that only indexes from given range..

``` swift
public func slice(indexes: Range<Int>, newName: String? = nil, allowGroups: Bool = false) throws -> Data
```

#### Parameters

  - indexes: - indexes: Range of indices to be selected.
  - newName: - newName: New name of the returned Data.
  - allowGroups: - allowGroups: Allow slicing of a matrix with a groups attribute.

#### Returns

A new data class containing only selected indexes.

### `setUIntInfo(field:values:)`

Set uint type property into the DMatrixHandle.

``` swift
public func setUIntInfo(field: String, values: [UInt32]) throws
```

#### Parameters

  - field: - field: The field name of the information.
  - values: - values: The array of data to be set.

### `setFloatInfo(field:values:)`

Set float type property into the DMatrixHandle.

``` swift
public func setFloatInfo(field: String, values: [Float]) throws
```

#### Parameters

  - field: - field: The field name of the information.
  - values: - values: The array of data to be set.

### `getUIntInfo(field:)`

Get unsigned integer property from the DMatrixHandle.

``` swift
public func getUIntInfo(field: UIntField) throws -> [UInt32]
```

#### Parameters

  - field: - field: The field name of the information.

#### Returns

An array of unsigned integer information of the data.

### `getFloatInfo(field:)`

Get float property from the DMatrixHandle.

``` swift
public func getFloatInfo(field: FloatField) throws -> [Float]
```

#### Parameters

  - field: - field: The field name of the information.

#### Returns

An array of float information of the data.

### `set(field:values:)`

Set uint type property into the DMatrixHandle.

``` swift
public func set(field: UIntField, values: [UInt32]) throws
```

#### Parameters

  - field: - field: The field name of the information.
  - values: - values: The array of data to be set.

### `set(field:values:)`

Set float type property into the DMatrixHandle.

``` swift
public func set(field: FloatField, values: [Float]) throws
```

#### Parameters

  - field: - field: The field name of the information.
  - values: - values: The array of data to be set.

### `set(label:)`

Set float type property named "label" into the DMatrixHandle.

``` swift
public func set(label: [Float]) throws
```

#### Parameters

  - label: - label: The array of labels to be set.

### `set(weight:)`

Set float type property named "weight" into the DMatrixHandle.

``` swift
public func set(weight: [Float]) throws
```

#### Parameters

  - label: - label: The array of weights to be set.

### `set(baseMargin:)`

Set float type property named "base\_margin" into the DMatrixHandle.

``` swift
public func set(baseMargin: [Float]) throws
```

#### Parameters

  - label: - label: The array of values to be set.

### `set(group:)`

Set uint type property named "group" into the DMatrixHandle.

``` swift
public func set(group: [UInt32]) throws
```

#### Parameters

  - label: - label: The array of values to be set.

### `set(features:)`

Save names and types of features.

``` swift
public func set(features: [Feature]?) throws
```

#### Parameters

  - features: - features: Optional array of features.

### `label()`

``` swift
public func label() throws -> [Float]
```

#### Returns

An array of label information of the data.

### `weight()`

``` swift
public func weight() throws -> [Float]
```

#### Returns

An array of weight information of the data.

### `baseMargin()`

``` swift
public func baseMargin() throws -> [Float]
```

#### Returns

An array of base margin information of the data.

### `group()`

``` swift
public func group() throws -> [UInt32]
```

#### Returns

An array of group information of the data.

### `features()`

``` swift
public func features() throws -> [Feature]
```

#### Returns

Features of data, generates universal names if not previously set by user.
