# Extending GrobTree

GrobTree exposes a stable public API to customise ingestion, processing, and presentation. The artifacts are published to Maven Central:
```xml
<dependency>
    <groupId>net.gronostay.grobtree</groupId>
    <artifactId>grobtree-api</artifactId>
    <version><!-- latest --></version>
</dependency>
```

## Extension Building Blocks
- **Factories (`net.gronostay.grobtree.api.processing.Factory`)** – Resolve named components from your JAR (e.g., processing listeners, node factories).
- **Processing Listeners** – Implement `ProcessingListener` to interpret log entries and populate the `LogTree` (see [Listener Lifecycle](#listener-lifecycle)).
- **Log Providers** – Implement `LogProviderListener` to transform custom file formats into structured message buffers.
- **Top Node Creators & Statistics** – Create reusable building blocks that add domain-specific visualisations and expose metrics via `StatisticsProvider`.
- **Resources (`net.gronostay.grobtree.api.resources.ResourceProvider`)** – Resolve IntelliJ icons and colours by name (`getJBIcon`, `getJBColor`, `getJBIcons`, `getSpecialColor`) instead of bundling artwork. The names follow the rules described in [Icons and Colors](./converter-config.md#icons-and-colors).

## Listener Lifecycle
GrobTree drives every active listener in the order declared in `<ProcessingListeners>`. The instances come from the parsed configuration and stay the same throughout an evaluation—they may carry state between the callbacks, and reloading the configuration builds them again. The callbacks arrive in this order:

1. `onPreChecking()` – once before an evaluation begins: right before an import or a tree rebuild from the buffer, and when live evaluation is switched on for a tab. Reset per-run state here.
2. `onChecking(logEntry, logTree)` – once per log entry, until one returns `true`; then the remaining listeners are skipped for that entry.
3. `onPostChecking(logTree)` – *GrobTree 0.10.0 / API 1.5.0*, once after the last entry of the evaluation has been offered, as the counterpart to `onPreChecking()`. Add aggregation nodes here (totals, timeouts, entries that never found a partner). For live evaluation the call arrives when the stream is switched off and the remaining buffer has been flushed, not after every timer batch.

Declare `api-version="1.5.0"` on the root element of a `ConverterConfig.xml` that relies on the new callbacks.

## Adjusting Captions Afterwards
`SimpleLogNode.setCaption(String)` and `setCaption(ExString)` (*GrobTree 0.10.0 / API 1.5.0*) replace the caption of a node a listener already created – for example a provisional caption in `onChecking()` that is refined in `onPostChecking()`. The `ExString` overload keeps per-segment colours; both variants reject `null`.

## Sample Extension
The publicly available [`grobtree-example-extension`](https://github.com/bgronostay/grobtree-example-extension) demonstrates:
- A factory (`SampleExtensionFactory`) that returns components by `factoryUniqueName`.
- A processing listener that groups request/response pairs, attaches icons/colours, and marks corresponding nodes.
- A CSV log provider that injects metadata from custom-delimited logs.
- A ready-made `SampleConverterConfig.xml`, plus demo log files for quick testing.

Build it with Maven, point GrobTree’s settings to the produced JAR, and load the sample logs to see the end-to-end workflow.
