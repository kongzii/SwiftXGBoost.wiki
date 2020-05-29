# XGBoost

XGBoost model.

``` swift
public class XGBoost
```

Encapsulates BoosterHandle, the model of xgboost, that contains low level routines for
training, prediction and evaluation.

## Initializers

### `init(booster:)`

Initialize XGBoost with an existing BoosterHandle pointer.

``` swift
public init(booster: UnsafeMutablePointer<BoosterHandle?>)
```

#### Parameters

  - booster: - booster: BoosterHandle pointer.

### `init(model:)`

Initialize XGBoost from buffer.

``` swift
public init(model: BufferModel) throws
```

#### Parameters

  - model: - model: Model serialized as buffer.

### `init(with:from:config:parameters:validateParameters:)`

Initialize new XGBoost.

``` swift
public init(with data: [Data] = [], from path: String? = nil, config: String? = nil, parameters: [Parameter] = [], validateParameters: Bool = true) throws
```

#### Parameters

  - with: - with: Data that will be cached.
  - from: - from: Loads model from path.
  - config: - config: Loads model from config.
  - parameters: - parameters: Array of parameters to be set.
  - validateParameters: - validateParameters: If true, parameters will be valided. This basically adds parameter validate\_parameters=1.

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

Version of underlying XGBoost system library.

``` swift
var systemLibraryVersion: Version
```

### `pointee`

Pointer to underlying BoosterHandle.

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

Register callback function for LOG(INFO) messages.

``` swift
public static func registerLogCallback(_ call: (@convention(c) (UnsafePointer<Int8>?) -> Void)?) throws
```

#### Parameters

  - call: - call: Function to be called with C-String as parameter.

### `config()`

``` swift
public func config() throws -> String
```

### `attributes()`

``` swift
public func attributes() throws -> [String: String]
```

### `predict(from:outputMargin:treeLimit:predictionLeaf:predictionContributions:approximateContributions:predictionInteractions:training:validateFeatures:)`

Predict from data.

``` swift
public func predict(from data: Data, outputMargin: Bool = false, treeLimit: UInt32 = 0, predictionLeaf: Bool = false, predictionContributions: Bool = false, approximateContributions: Bool = false, predictionInteractions: Bool = false, training: Bool = false, validateFeatures: Bool = true) throws -> [Float]
```

#### Parameters

  - from: - from: Data to predict from.
  - outputMargin: - outputMargin: Whether to output the raw untransformed margin value.
  - treeLimit: - treeLimit: Limit number of trees in the prediction. Zero means use all trees.
  - predictionLeaf: - predictionLeaf: Each record indicating the predicted leaf index of each sample in each tree.
  - predictionContributions: - predictionContributions: Each record indicating the feature contributions (SHAP values) for that prediction.
  - approximateContributions: - approximateContributions: Approximate the contributions of each feature.
  - predictionInteractions: - predictionInteractions: Indicate the SHAP interaction values for each pair of features.
  - training: - training: Whether the prediction will be used for traning.
  - validateFeatures: - validateFeatures: Validate booster and data features.

### `predict(features:outputMargin:treeLimit:predictionLeaf:predictionContributions:approximateContributions:predictionInteractions:training:missingValue:)`

Predict directly from array of floats, will build Data structure automatically with one row and features.count features.

``` swift
public func predict(features: [Float], outputMargin: Bool = false, treeLimit: UInt32 = 0, predictionLeaf: Bool = false, predictionContributions: Bool = false, approximateContributions: Bool = false, predictionInteractions: Bool = false, training: Bool = false, missingValue: Float = Float.greatestFiniteMagnitude) throws -> Float
```

#### Parameters

  - features: - features: Features to base prediction at..
  - outputMargin: - outputMargin: Whether to output the raw untransformed margin value.
  - treeLimit: - treeLimit: Limit number of trees in the prediction. Zero means use all trees.
  - predictionLeaf: - predictionLeaf: Each record indicating the predicted leaf index of each sample in each tree.
  - predictionContributions: - predictionContributions: Each record indicating the feature contributions (SHAP values) for that prediction.
  - approximateContributions: - approximateContributions: Approximate the contributions of each feature.
  - predictionInteractions: - predictionInteractions: Indicate the SHAP interaction values for each pair of features.
  - training: - training: Whether the prediction will be used for traning.
  - missingValue: - missingValue: Value in features representing missing values.

### `serialized()`

``` swift
public func serialized() throws -> BufferModel
```

### `save(to:)`

Saves modes into file.

``` swift
public func save(to path: String) throws
```

#### Parameters

  - to: - to: Path to output file.

### `raw()`

``` swift
public func raw() throws -> BufferModel
```

### `formatModelDump(models:format:)`

``` swift
func formatModelDump(models: [String], format: ModelFormat) -> String
```

### `dumped(featureMap:withStatistics:format:)`

Dump model into a string.

``` swift
public func dumped(featureMap: String = "", withStatistics: Bool = false, format: ModelFormat = .text) throws -> String
```

#### Parameters

  - featureMap: - featureMap: Name of the file containing feature map.
  - withStatistics: - withStatistics: Controls whether the split statistics are output.
  - format: - format: Desired output format type.

### `rawDumped(featureMap:withStatistics:format:)`

Dump model into an array of strings.
In most cases you will want to use `dumped` method to get output in expected format.

``` swift
public func rawDumped(featureMap: String = "", withStatistics: Bool = false, format: ModelFormat = .text) throws -> [String]
```

#### Parameters

  - featureMap: - featureMap: Name of the file containing feature map.
  - withStatistics: - withStatistics: Controls whether the split statistics are output.
  - format: - format: Desired output format type.

### `dumped(features:withStatistics:format:)`

Dump model into a string.

``` swift
public func dumped(features: [Feature], withStatistics: Bool = false, format: ModelFormat = .text) throws -> String
```

#### Parameters

  - features: - features: Array of features.
  - withStatistics: - withStatistics: Controls whether the split statistics are output.
  - format: - format: Desired output format type.

### `rawDumped(features:withStatistics:format:)`

Dump model into an array of strings.
In most cases you will want to use `dumped` method to get output in expected format.

``` swift
public func rawDumped(features: [Feature], withStatistics: Bool = false, format: ModelFormat = .text) throws -> [String]
```

#### Parameters

  - features: - features: Array of features.
  - withStatistics: - withStatistics: Controls whether the split statistics are output.
  - format: - format: Desired output format type.

### `score(featureMap:importance:)`

Get feature importance of each feature.

``` swift
public func score(featureMap: String = "", importance: Importance = .weight) throws -> (features: [String: Int], gains: [String: Float]?)
```

#### Parameters

  - featureMap: - featureMap: Path to the feature map.
  - importance: - importance: Type of importance you want to compute.

### `load(model:)`

Loads model from buffer.

``` swift
public func load(model buffer: BufferModel) throws
```

#### Parameters

  - model: - model: Buffer to load from.

### `load(model:)`

Loads model from file.

``` swift
public func load(model path: String) throws
```

#### Parameters

  - model: - model: Path of file to load model from.

### `load(config:)`

Loads model from config.

``` swift
public func load(config: String) throws
```

#### Parameters

  - model: - model: Config to load from.

### `saveRabitCheckpoint()`

Save the current checkpoint to rabit.

``` swift
public func saveRabitCheckpoint() throws
```

### `loadRabitCheckpoint()`

Initialize the booster from rabit checkpoint.

``` swift
public func loadRabitCheckpoint() throws -> Int
```

### `attribute(name:)`

Get attribute string from the Booster.

``` swift
public func attribute(name: String) throws -> String?
```

#### Parameters

  - name: - name: Name of attribute to get.

### `set(attribute:value:)`

Set string attribute.

``` swift
public func set(attribute: String, value: String) throws
```

#### Parameters

  - attribute: - attribute: Name of attribute.
  - value: - value: Value of attribute.

### `set(parameter:value:)`

Set string parameter.

``` swift
public func set(parameter: String, value: String) throws
```

#### Parameters

  - parameter: - parameter: Name of parameter.
  - value: - value: Value of parameter.

### `update(iteration:data:validateFeatures:)`

Update for one iteration, with objective function calculated internally.

``` swift
public func update(iteration: Int, data: Data, validateFeatures: Bool = true) throws
```

#### Parameters

  - iteration: - iteration: Current iteration number.
  - data: - data: Training data.
  - validateFeatures: - validateFeatures: Whether to validate features.

### `update(data:objective:validateFeatures:)`

Update for one iteration with custom objective.

``` swift
public func update(data: Data, objective: ([Float], Data) -> (gradient: [Float], hessian: [Float]), validateFeatures: Bool = true) throws
```

#### Parameters

  - data: - data: Training data.
  - objective: - objective: Objective function returning gradient and hessian.
  - validateFeatures: - validateFeatures: Whether to validate features.

### `boost(data:gradient:hessian:validateFeatures:)`

Boost the booster for one iteration, with customized gradient statistics.

``` swift
public func boost(data: Data, gradient: [Float], hessian: [Float], validateFeatures: Bool = true) throws
```

#### Parameters

  - data: - data: Training data.
  - gradient: - gradient: The first order of gradient.
  - hessian: - hessian: The second order of gradient.
  - validateFeatures: - validateFeatures: Whether to validate features.

### `evaluate(iteration:data:)`

Evaluate array of data.

``` swift
public func evaluate(iteration: Int, data: [Data]) throws -> [String: [String: String]]
```

#### Parameters

  - iteration: - iteration: Current iteration.
  - data: - data: Data to evaluate.

### `evaluate(iteration:data:)`

Evaluate data.

``` swift
public func evaluate(iteration: Int, data: Data) throws -> [String: [String: String]]
```

#### Parameters

  - iteration: - iteration: Current iteration.
  - data: - data: Data to evaluate.

### `train(iterations:trainingData:evaluationData:beforeIteration:afterIteration:)`

Train booster.

``` swift
public func train(iterations: Int, trainingData: Data, evaluationData: [Data] = [], beforeIteration: (XGBoost, Int) throws -> Void = { _, _ in }, afterIteration: (XGBoost, Int, [String: [String: String]]?) throws -> AfterIterationCallbackOutput = { _, _, _ in .next }) throws
```

#### Parameters

  - iterations: - iterations: Number of training iterations, but training can be stopped early.
  - trainingData: - trainingData: Data to train on.
  - evaluationData: - evaluationData: Data to evaluate on, if provided.
  - beforeIteration: - beforeIteration: Callback called before each iteration.
  - afterIteration: - afterIteration: Callback called after each iteration.

### `validate(features:)`

Validate features.

``` swift
public func validate(features: [Feature]) throws
```

#### Parameters

  - features: - features: Features to validate.

### `validate(data:)`

Validate features.

``` swift
public func validate(data: Data) throws
```

#### Parameters

  - data: - data: Data which features will be validated.

### `validate(data:)`

Validate features.

``` swift
public func validate(data: [Data]) throws
```

#### Parameters

  - data: - data: Array of data which features will be validated.
