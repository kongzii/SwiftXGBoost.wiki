# XGBoost

XGBoost

``` swift
public class XGBoost
```

C API: https://xgboost.readthedocs.io/en/stable/dev/c\_\_api\_8h.html

## Initializers

### `init(booster:)`

``` swift
public init(booster: UnsafeMutablePointer<BoosterHandle?>)
```

### `init(model:)`

``` swift
public init(model: BufferModel) throws
```

### `init(with:from:config:parameters:validateParameters:)`

``` swift
public init(with data: [Data] = [], from path: String? = nil, config: String? = nil, parameters: [Parameter] = [], validateParameters: Bool = true) throws
```

## Properties

### `features`

``` swift
var features: [Feature]?
```

### `type`

``` swift
var type: Booster?
```

### `booster`

``` swift
let booster: UnsafeMutablePointer<BoosterHandle?>
```

### `systemLibraryVersion`

``` swift
var systemLibraryVersion: Version
```

### `pointee`

``` swift
var pointee: BoosterHandle?
```

## Methods

### `saveImportanceGraph(fileName:featureMap:importance:label:title:xAxisLabel:yAxisLabel:maxNumberOfFeatures:graphOrientation:enableGrid:size:renderer:)`

Saves plot with importance based on fitted trees.

``` swift
public func saveImportanceGraph(fileName: String, featureMap: String = "", importance: Importance = .weight, label: String = "Feature importance", title: String = "Feature importance", xAxisLabel: String = "Score", yAxisLabel: String = "Features", maxNumberOfFeatures: Int? = nil, graphOrientation: BarGraph<String, Float>.GraphOrientation = .horizontal, enableGrid: Bool = true, size: Size = Size(width: 1000, height: 660), renderer: Renderer = AGGRenderer()) throws
```

#### Parameters

  - fileName: - fileName: File where graph will be saved, .png extension will be added.
  - featureMap: - featureMap: Path to the feature map, if provided, replaces default f0, f1, ... feature names.
  - importance: - importance: Type of importance to plot.
  - label: - label: Label of graph.
  - title: - title: Title of graph.
  - xAxisLabel: - xAxisLabel: Label of X-axis.
  - yAxisLabel: - yAxisLabel: Label of Y-axis.
  - maxNumberOfFeatures: - maxNumberOfFeatures: Maximum number of top features displayed on plot. If None, all features will be displayed.
  - graphOrientation: - graphOrientation: Orientaton of ploted graph.
  - enableGrid: - enableGrid: urn the axes grids on or off.
  - size: - size: Size of ploted graph.
  - renderer: - renderer: Renderer to use.

### `registerLogCallback(_:)`

``` swift
public static func registerLogCallback(_ call: (@convention(c) (UnsafePointer<Int8>?) -> Void)?) throws
```

### `config()`

``` swift
public func config() throws -> String
```

### `attributes()`

``` swift
public func attributes() throws -> [String: String]
```

### `predict(from:outputMargin:treeLimit:predictionLeaf:predictionContributions:approximateContributions:predictionInteractions:training:validateFeatures:)`

``` swift
public func predict(from data: Data, outputMargin: Bool = false, treeLimit: UInt32 = 0, predictionLeaf: Bool = false, predictionContributions: Bool = false, approximateContributions: Bool = false, predictionInteractions: Bool = false, training: Bool = false, validateFeatures: Bool = true) throws -> [Float]
```

### `predict(features:outputMargin:treeLimit:predictionLeaf:predictionContributions:approximateContributions:predictionInteractions:training:missingValue:)`

``` swift
public func predict(features: [Float], outputMargin: Bool = false, treeLimit: UInt32 = 0, predictionLeaf: Bool = false, predictionContributions: Bool = false, approximateContributions: Bool = false, predictionInteractions: Bool = false, training: Bool = false, missingValue: Float = Float.greatestFiniteMagnitude) throws -> Float
```

### `serialized()`

``` swift
public func serialized() throws -> BufferModel
```

### `save(to:)`

``` swift
public func save(to path: String) throws
```

### `raw()`

``` swift
public func raw() throws -> BufferModel
```

### `formatModelDump(models:format:)`

``` swift
func formatModelDump(models: [String], format: ModelFormat) -> String
```

### `dumped(featureMap:withStatistics:format:)`

``` swift
public func dumped(featureMap: String = "", withStatistics: Bool = false, format: ModelFormat = .text) throws -> String
```

### `rawDumped(featureMap:withStatistics:format:)`

``` swift
public func rawDumped(featureMap: String = "", withStatistics: Bool = false, format: ModelFormat = .text) throws -> [String]
```

### `dumped(features:withStatistics:format:)`

``` swift
public func dumped(features: [Feature], withStatistics: Bool = false, format: ModelFormat = .text) throws -> String
```

### `rawDumped(features:withStatistics:format:)`

``` swift
public func rawDumped(features: [Feature], withStatistics: Bool = false, format: ModelFormat = .text) throws -> [String]
```

### `score(featureMap:importance:)`

``` swift
public func score(featureMap: String = "", importance: Importance = .weight) throws -> (features: [String: Int], gains: [String: Float]?)
```

### `load(model:)`

``` swift
public func load(model buffer: BufferModel) throws
```

### `load(model:)`

``` swift
public func load(model path: String) throws
```

### `load(config:)`

``` swift
public func load(config: String) throws
```

### `saveRabitCheckpoint()`

``` swift
public func saveRabitCheckpoint() throws
```

### `loadRabitCheckpoint()`

``` swift
public func loadRabitCheckpoint() throws -> Int
```

### `attribute(name:)`

``` swift
public func attribute(name: String) throws -> String?
```

### `set(attribute:value:)`

``` swift
public func set(attribute: String, value: String) throws
```

### `set(parameter:value:)`

``` swift
public func set(parameter: String, value: String) throws
```

### `update(iteration:data:)`

``` swift
public func update(iteration: Int, data: Data) throws
```

### `update(data:objective:validateFeatures:)`

``` swift
public func update(data: Data, objective: ([Float], Data) -> (gradient: [Float], hessian: [Float]), validateFeatures: Bool = true) throws
```

### `boost(data:gradient:hessian:validateFeatures:)`

``` swift
public func boost(data: Data, gradient: [Float], hessian: [Float], validateFeatures: Bool = true) throws
```

### `evaluate(iteration:data:)`

``` swift
public func evaluate(iteration: Int, data: [Data]) throws -> [String: [String: String]]
```

### `evaluate(iteration:data:)`

``` swift
public func evaluate(iteration: Int, data: Data) throws -> [String: [String: String]]
```

### `train(iterations:trainingData:evaluationData:beforeIteration:afterIteration:)`

``` swift
public func train(iterations: Int, trainingData: Data, evaluationData: [Data] = [], beforeIteration: (XGBoost, Int) throws -> Void = { _, _ in }, afterIteration: (XGBoost, Int, [String: [String: String]]?) throws -> AfterIterationCallbackOutput = { _, _, _ in .next }) throws
```

### `validate(features:)`

``` swift
public func validate(features: [Feature]) throws
```

### `validate(data:)`

``` swift
public func validate(data: Data) throws
```

### `validate(data:)`

``` swift
public func validate(data: [Data]) throws
```
