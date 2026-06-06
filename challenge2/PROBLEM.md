# Add Outlier Detection and Robust Statistics

## Problem Brief

Benchmark samples often contain outliers from GC pauses or system interrupts that skew statistics. Add outlier detection (IQR and Modified Z-Score methods), sample filtering, and cleaned statistics recomputation to tinybench.

## Constraints

- **IQR method**: outlier if value outside [Q1 - k*IQR, Q3 + k*IQR], k defaults to 1.5. For 2 or fewer samples, report no outliers.
- **Modified Z-Score**: outlier if |0.6745 * (value - median) / MAD| > threshold (default 3.5); falls back to mean absolute deviation when MAD is 0; if both are 0, report no outliers. For 2 or fewer samples, report no outliers.
- Requires `retainSamples: true`; return null when samples unavailable or task not completed.
- `filterSamplesByIndices(samples, indices)` and `winsorize(samples, proportion)` always return a **new** `SortedSamples` array (copy), even when nothing changes, and must preserve sorted order.
- `trimmedMean(samples, proportion)`: trims k = floor(proportion * n) elements from each end; proportion is clamped to [0, 0.5]. Returns 0 for empty arrays. Returns the single element for length-1 arrays. `trimmedMean(samples, 0.5)` returns the median.
- `winsorize(samples, proportion)`: replaces k = floor(proportion * n) elements at each end with the boundary values `samples[k]` (lower) and `samples[n-k-1]` (upper). Preserves array length and sorted order.

## Interface Contract

### Methods

- `Task.detectOutliers(options?)` returns `OutlierResult | null`
- `Task.cleanedStatistics(options?)` returns `CleanedStatisticsResult | null`
- `Bench.detectOutliers(options?)` returns `Map<string, OutlierResult>` (skips tasks without retained samples)
- `Bench.robustTable(options?, convert?)` returns `Record<string, number | string>[]`

### Utility Functions

- `detectOutliersIQR(samples, multiplier?)` — multiplier defaults to 1.5
- `detectOutliersModifiedZScore(samples, threshold?)` — threshold defaults to 3.5
- `detectOutliers(samples, options?)` — defaults to IQR method when `options.method` is omitted
- `filterSamplesByIndices(samples, indices)`
- `trimmedMean(samples, proportion)`
- `winsorize(samples, proportion)`
- `computeCleanedStatistics(samples, options?)` — detects outliers, filters, recomputes statistics with samples retained
- `defaultConvertRobustResultForConsoleTable` — columns: "Task Name", "Original Mean (ms)", "Cleaned Mean (ms)", "Outliers Removed", "Original SD", "Cleaned SD", "Method"

### Types

- `OutlierMethod`: `'iqr' | 'modified-zscore'`
- `OutlierOptions`: `{ method?: OutlierMethod, iqrMultiplier?: number, zScoreThreshold?: number }`
- `OutlierResult`: `{ method: OutlierMethod, total: number, count: number, indices: number[], values: number[] }`
- `CleanedStatisticsResult`: `{ original: Statistics, cleaned: Statistics, outliersRemoved: number, outlierResult: OutlierResult }` — both `original` and `cleaned` include `samples` arrays
- `TaskRobustResult`: `{ taskName: string, original: Statistics, cleaned: Statistics, outliersRemoved: number, method: OutlierMethod }`
- `RobustTableConverter`: `(result: TaskRobustResult) => Record<string, number | string>`
- `SortedSamples`: branded sorted number array type (exported)
