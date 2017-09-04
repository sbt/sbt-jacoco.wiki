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