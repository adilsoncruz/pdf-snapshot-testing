# PDF Snapshot Testing (JVM)

[![Maven Central](https://img.shields.io/maven-central/v/io.github.adilsoncruz/pdf-snapshot-junit?label=Maven%20Central)](https://central.sonatype.com/artifact/io.github.adilsoncruz/pdf-snapshot-junit)
![Kotlin](https://img.shields.io/badge/Kotlin-2.0.21-7F52FF?logo=kotlin&logoColor=white)
![JVM](https://img.shields.io/badge/JVM-21-ED8B00?logo=openjdk&logoColor=white)
![JUnit 5](https://img.shields.io/badge/JUnit-5.11-25A162?logo=junit5&logoColor=white)
![Kotest](https://img.shields.io/badge/Kotest-5.9-7F52FF?logo=kotlin&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

Visual snapshot testing and visual regression testing for PDFs on the JVM (Kotlin & Java, JUnit 5 & Kotest).
Test **what users actually see** instead of comparing brittle PDF binaries.

Works with PDFs produced by **any** JVM library or framework — including **OpenPDF**, **iText**, **Apache PDFBox**, **JasperReports**, **Flying Saucer / OpenHTMLtoPDF**, and **Spring Boot** services.

---

## Why PDF Snapshot Testing?

Byte-by-byte PDF comparison breaks even when the rendered document looks identical (embedded timestamps, metadata, font subsets, object ordering, compression streams).

`pdf-snapshot-testing` renders PDF pages to raster images via Apache PDFBox, compares them against baseline snapshots using bounding-box visual diffing, and generates:

- **Automatic baselines** on the first test run when no expected PDF exists yet.
- **Visual bounding-box diffs** highlighting additions, removals, and visual changes with translucent overlays.
- **Region-based assertions** (`PdfRegion`) to assert stable areas of a page and avoid flaky dynamic fields (e.g., timestamps or generated IDs).
- **Region-scoped text assertions** (`assertPdf`) when you need to check text in a bounded area without rendering images.
- **Rich IDE failure feedback** with clickable `file://` URIs for expected, generated, and diff PNGs.
- **Consolidated HTML report** (`build/pdf-snapshots/index.html`) generated once at the end of the test session.

---

## Installation (Maven Central)

Requires **Java 21+**. Choose the single dependency that matches your test framework (each artifact already packages `pdf-snapshot-core` and `pdf-snapshot-runtime`):

### Gradle (Kotlin DSL)

```kotlin
dependencies {
    // For JUnit 5 (Kotlin or Java)
    testImplementation("io.github.adilsoncruz:pdf-snapshot-junit:0.2.0")

    // Or for Kotest
    // testImplementation("io.github.adilsoncruz:pdf-snapshot-kotest:0.2.0")
}
```

### Gradle (Groovy DSL)

```groovy
dependencies {
    testImplementation 'io.github.adilsoncruz:pdf-snapshot-junit:0.2.0'
}
```

### Maven (`pom.xml`)

```xml
<dependency>
    <groupId>io.github.adilsoncruz</groupId>
    <artifactId>pdf-snapshot-junit</artifactId>
    <version>0.2.0</version>
    <scope>test</scope>
</dependency>
```

> **Note:** `pdf-snapshot-kotest` uses the package `com.github.adilsoncruz.pdfsnapshottesting.kotest` so it does not clash with `pdf-snapshot-junit`.
>
> **GitHub Packages (optional mirror):** Artifacts are also mirrored at `https://maven.pkg.github.com/adilsoncruz/pdf-snapshot-testing`.

---

## Quick Start

### Kotlin + JUnit 5 (`assertPdfByFile`)

Use `assertPdfByFile` for full-document visual comparison with minimal boilerplate:

```kotlin
import com.github.adilsoncruz.pdfsnapshottesting.EnablePdfSnapshots
import com.github.adilsoncruz.pdfsnapshottesting.assertPdfByFile
import com.github.adilsoncruz.pdfsnapshottesting.models.SnapshotConfig
import org.junit.jupiter.api.Test

@EnablePdfSnapshots
class InvoicePdfTest {

    @Test
    fun `should match invoice pdf`() {
        val generatedPdf: ByteArray = generateInvoicePdf()

        assertPdfByFile(
            expected = "invoice.pdf",
            pdfBytes = generatedPdf,
            config = SnapshotConfig(
                snapshotsDir = "src/test/resources/pdf-snapshots",
                snapshotsResultDir = "build/pdf-snapshots",
            ),
        )
    }
}
```

On the first run, if `src/test/resources/pdf-snapshots/invoice.pdf` does not exist, the engine saves `generatedPdf` as the baseline and passes. Subsequent runs compare against that baseline.

### Java + JUnit 5

Because top-level Kotlin functions compile to `*Kt` utility classes and `SnapshotConfig` uses a 6-argument constructor, call them in Java as follows:

```java
import com.github.adilsoncruz.pdfsnapshottesting.EnablePdfSnapshots;
import com.github.adilsoncruz.pdfsnapshottesting.PdfSnapshotJUnitAdapterKt;
import com.github.adilsoncruz.pdfsnapshottesting.models.SnapshotConfig;
import org.junit.jupiter.api.Test;

@EnablePdfSnapshots
class InvoicePdfJavaTest {

    @Test
    void shouldMatchInvoicePdf() {
        byte[] generatedPdf = generateInvoicePdf();
        SnapshotConfig config = new SnapshotConfig(
                300f,                                // dpi
                10,                                  // minorPixelThreshold
                0.001f,                              // tolerancePercent
                1,                                   // diffBlurRadius
                "src/test/resources/pdf-snapshots",  // snapshotsDir
                "build/pdf-snapshots"                // snapshotsResultDir
        );

        PdfSnapshotJUnitAdapterKt.assertPdfByFile("invoice.pdf", generatedPdf, config);
    }
}
```

### Kotlin + Kotest

Import from `com.github.adilsoncruz.pdfsnapshottesting.kotest` and register `SnapshotKotestExtension` in your Kotest `ProjectConfig`:

```kotlin
import com.github.adilsoncruz.pdfsnapshottesting.kotest.SnapshotKotestExtension
import com.github.adilsoncruz.pdfsnapshottesting.kotest.assertPdfByFile
import com.github.adilsoncruz.pdfsnapshottesting.models.SnapshotConfig
import io.kotest.core.config.AbstractProjectConfig
import io.kotest.core.spec.style.FunSpec

object ProjectConfig : AbstractProjectConfig() {
    override fun extensions() = listOf(SnapshotKotestExtension)
}

class InvoicePdfSpec : FunSpec({
    test("should match invoice pdf") {
        val generatedPdf: ByteArray = generateInvoicePdf()

        assertPdfByFile(
            expected = "invoice.pdf",
            pdfBytes = generatedPdf,
            config = SnapshotConfig(),
        )
    }
})
```

---

## Region-Based Snapshots (`PdfSnapshotTest`)

Use `PdfSnapshotTest` when you want to verify specific page regions instead of the full page (for example, asserting header and totals while skipping dynamic dates or invoice numbers). Coordinates in `PdfRegion(x, yFromTop, width, height)` are specified in **PDF points (72 DPI)** from the **top-left corner** and scaled automatically to the configured DPI.

### JUnit 5 (`@TestFactory` + `DynamicTest`)

```kotlin
import com.github.adilsoncruz.pdfsnapshottesting.EnablePdfSnapshots
import com.github.adilsoncruz.pdfsnapshottesting.PdfSnapshotTest
import com.github.adilsoncruz.pdfsnapshottesting.models.PdfRegion
import com.github.adilsoncruz.pdfsnapshottesting.models.SnapshotConfig
import org.junit.jupiter.api.DynamicTest
import org.junit.jupiter.api.TestFactory

@EnablePdfSnapshots
class InvoiceRegionsPdfTest {

    @TestFactory
    fun `should match key regions`(): Collection<DynamicTest> {
        val generatedPdf: ByteArray = generateInvoicePdf()

        return PdfSnapshotTest(
            expectedPdf = "invoice.pdf",
            pdfBytes = generatedPdf,
            config = SnapshotConfig(),
        )
            .page(0)
            .region("header", PdfRegion(x = 0f, yFromTop = 0f, width = 550f, height = 120f))
            .region("totals", PdfRegion(x = 350f, yFromTop = 650f, width = 220f, height = 140f))
            .assertPdfBySnapshot()
    }
}
```

### Kotest (`PdfSnapshotTest`)

In `pdf-snapshot-kotest`, `assertPdfBySnapshot()` returns a `SnapshotReport` directly (no `@TestFactory` required):

```kotlin
import com.github.adilsoncruz.pdfsnapshottesting.kotest.PdfSnapshotTest
import com.github.adilsoncruz.pdfsnapshottesting.models.PdfRegion
import com.github.adilsoncruz.pdfsnapshottesting.models.SnapshotConfig

PdfSnapshotTest(
    expectedPdf = "invoice.pdf",
    pdfBytes = generatedPdf,
    config = SnapshotConfig(),
)
    .page(0)
    .region("header", PdfRegion(x = 0f, yFromTop = 0f, width = 550f, height = 120f))
    .region("totals", PdfRegion(x = 350f, yFromTop = 650f, width = 220f, height = 140f))
    .assertPdfBySnapshot()
```

### Debug region overlay

Call `.drawRegionOverlay()` (or `.drawRegionOverlay("debug-overlay.png")`) in the fluent chain to render boxes over the page and inspect region coordinates visually.

---

## Region Text Assertions (`assertPdf`)

When you only need to verify extracted text inside a bounded PDF region without rendering visual diffs:

```kotlin
import com.github.adilsoncruz.pdfsnapshottesting.assertPdf
// or com.github.adilsoncruz.pdfsnapshottesting.kotest.assertPdf for Kotest

assertPdf(pdfBytes)
    .page(0)
    .region(x = 0, yFromTop = 0, width = 400, height = 150)
    .containsText("Total: $1,250.00")
```

In Java:

```java
PdfSnapshotJUnitAdapterKt.assertPdf(pdfBytes)
        .page(0)
        .region(0, 0, 400, 150)
        .containsText("Total: $1,250.00");
```

---

## Rich IDE Failure Feedback & HTML Report

When a visual diff exceeds `tolerancePercent`, the assertion fails with clickable `file://` links that open directly in IntelliJ IDEA, Android Studio, or VS Code:

```text
PDF snapshot mismatch in InvoiceSpec > renders invoice pdf:
  • Page 1: difference ratio was 4.50% (tolerance: 0.01%)
    Diff:      file:///workspace/build/pdf-snapshots/failures/InvoiceSpec/renders_invoice_pdf/page-1-diff.png
    Generated: file:///workspace/build/pdf-snapshots/failures/InvoiceSpec/renders_invoice_pdf/page-1-generated.png
    Expected:  file:///workspace/build/pdf-snapshots/failures/InvoiceSpec/renders_invoice_pdf/page-1-expected.png

Consolidated HTML report:
  file:///workspace/build/pdf-snapshots/index.html
```

When `@EnablePdfSnapshots` (JUnit 5) or `SnapshotKotestExtension` (Kotest) is enabled, intermediate artifacts are consolidated once at the end of the test run into `<snapshotsResultDir>/index.html` and raw intermediate files are cleaned automatically:

```bash
open build/pdf-snapshots/index.html      # macOS
xdg-open build/pdf-snapshots/index.html  # Linux
```

---

## Configuration (`SnapshotConfig`)

| Parameter | Default | Description |
| :--- | :--- | :--- |
| `dpi` | `300f` | Rendering resolution (72 DPI PDF points are scaled automatically). Lower to `144f`–`150f` for faster CI runs. |
| `minorPixelThreshold` | `10` | Per-channel RGB delta threshold to ignore sub-pixel anti-aliasing noise. |
| `tolerancePercent` | `0.001f` | Allowed percentage of differing pixels before failing the assertion. |
| `diffBlurRadius` | `1` | Blur radius applied when clustering visual diff regions. |
| `snapshotsDir` | `"src/test/resources/pdf-snapshots"` | Directory where baseline PDF snapshots are stored. |
| `snapshotsResultDir` | `"build/pdf-snapshots"` | Output directory for failure PNGs and the consolidated HTML report. |

---

## Comparison with JVM PDF Testing Alternatives

| Feature | `pdf-snapshot-testing` | `pdfcompare` | `PDFBox` (manual) | `ApprovalTests` (generic) |
| :--- | :---: | :---: | :---: | :---: |
| First-run automatic baseline creation | Yes | No | Manual | Yes |
| Bounding-box visual diff overlay | Yes | Pixel diff | Manual | External diff tool |
| Named region-based assertions | Yes (`PdfRegion`) | Exclusion rectangles | Manual | No |
| Native JUnit 5 `@TestFactory` + extension | Yes | No | No | JUnit adapter |
| Native Kotest extension & API | Yes | No | No | No |
| Consolidated HTML report + IDE `file://` links | Yes | No | No | No |
| Region text extraction assertion (`assertPdf`) | Yes | No | Manual | No |
| License | MIT | Apache-2.0 | Apache-2.0 | Apache-2.0 |

---

## Frequently Asked Questions (FAQ)

### How do I visually test generated PDFs in Spring Boot, OpenPDF, iText, or JasperReports?
Generate your PDF into a `ByteArray` (or `byte[]`) in memory and pass it directly to `assertPdfByFile("invoice.pdf", pdfBytes)` or `PdfSnapshotTest`. The library is decoupled from how the PDF was produced.

### How do I avoid flaky tests caused by dynamic timestamps, UUIDs, or invoice numbers?
Use `PdfSnapshotTest` with `.region(name, PdfRegion(x, yFromTop, width, height))` to snapshot only the deterministic layout regions of a page, and call `.drawRegionOverlay()` during setup to verify coordinates visually.

### How do I update a baseline snapshot after an intentional layout change?
Delete the baseline PDF in `src/test/resources/pdf-snapshots` (or replace it with the new verified output) and re-run the test. On a missing baseline, the engine automatically writes the newly generated PDF as the baseline.

### Why does visual snapshot testing fail across different OS environments (macOS vs Linux CI)?
Font rendering and anti-aliasing differ slightly between operating systems. Pin consistent embedded fonts in your PDF generator, run baseline generation in Docker/CI, or tune `dpi`, `minorPixelThreshold`, and `tolerancePercent` in `SnapshotConfig`.

### What does this library NOT do?
- It does **not** generate PDFs.
- It does **not** compare PDFs byte-by-byte.
- It does **not** validate PDF/A compliance or internal PDF object trees.
- It does **not** replace business logic unit tests.

---

## Multi-Module Architecture

- `pdf-snapshot-core`: pure PDF rendering, region scaling, text extraction, and bounding-box diff engine (framework-agnostic).
- `pdf-snapshot-runtime`: session context tracking, artifact serialization, and consolidated HTML report rendering.
- `pdf-snapshot-junit`: JUnit 5 extension (`@EnablePdfSnapshots`), `DynamicTest` builder, and assertion API (packages core + runtime).
- `pdf-snapshot-kotest`: Kotest lifecycle extension (`SnapshotKotestExtension`) and assertion API (packages core + runtime).

For AI agents and LLM tools, see [llms.txt](llms.txt) and [context7.json](context7.json).

---

## License

MIT
