_**Note:** 3.0 is currently in pre-release and things are likely to change._

## Changes to Plugin Loading

With jacoco4sbt 2.x you needed to add the settings to your `build.sbt` with:

```scala
jacoco.settings

// and if you are using integration tests:
itJacoco.settings
```

In jacoco4sbt 3.x this step is no longer necessary as the plugin settings are automatically added and the
build enabled for unit tests. For integration tests you will need to enable a separate plugin using:

```scala
enablePlugins(JacocoItPlugin)
```

## Configuration, Setting & Task Key Changes

### Configurations

| Old Name          | New Name   |
| ----------------- | ---------- |
| `jacoco.Config`   | `Jacoco`   |
| `itJacoco.Config` | `ItJacoco` |

### Tasks

| Old Name          | New Name                |
| ----------------- | ----------------------- |
| `cover`           | `jacoco`                |
| `check`           | `jacocoCheck`           |
| `report`          | `jacocoReport`          |
| `clean`           | _removed_               |
| `aggregateCover`  | `jacocoAggregate`       |
| `aggregateReport` | `jacocoAggregateReport` |
| `merge`           | `jacocoMerge`           |

### Settings

| Old Name                   | New Name                |
| -------------------------- | ----------------------- |
| `outputDirectory`          | `jacocoOutputDirectory` |
| `executionDataFile`        | `jacocoDataFile`        |
| `reportTitle`              | `jacocoReportSettings`<sup>1</sup> |
| `reportFormats`            | `jacocoReportSettings`<sup>1</sup> |
| `sourceTabWidth`           | `jacocoSourceSettings`<sup>2</sup> |
| `sourceEncoding`           | `jacocoSourceSettings`<sup>2</sup> |
| `thresholds`               | `jacocoReportSettings`<sup>1</sup> |
| `includes`                 | `jacocoIncludes`|
| `excludes`                 | `jacocoExcludes`|
| `aggregateReportDirectory` | `jacocoAggregateReportDirectory` |
| `aggregateReportTitle`     | `jacocoAggregateReportSettings`<sup>1</sup> |
| `aggregateThresholds`      | `jacocoAggregateReportSettings`<sup>1</sup> |
| `mergeReports`             | `mergeReports` _TODO_ |
| _new_                      | `mergedExecutionDataFile` _TODO_ | 

1. See `JacocoReportSettings` below for details.
1. See `JacocoSourceSettings` below.

#### `JacocoReportSettings`

These can be set for single report using `jacocoReportSettings` and `jacocoAggregateReportSettings` for aggregate reports.

* `withTitle` - replaces `reportTitle` and `aggregateReportTitle`
* `withThresholds` - replaces `thresholds` and `aggregateThresholds`
* `withFormats` - replaces `reportFormats`
* `withFileEncoding` - _new_

eg:

```scala
jacocoReportSettings := JacocoReportSettings().withTitle("My JaCoCo Report")
```

#### `JacocoSourceSettings`

These can be set for using `jacocoSourceSettings`.

* `withTabWidth` - replaces `sourceTabWidth`.
* `withFileEncoding` - replaces `sourceEncoding`.

eg:

```scala
jacocoSourceSettings := JacocoSourceSettings().withTabWidth(4)
```