# Lab 36 – Investigation Notes

## Investigation Overview

This investigation examined a locally generated synthetic DOCX file to understand the internal structure of an Office Open XML document and identify components relevant to static document triage.

The analysis was performed in Ubuntu 24.04.5 running under WSL. The sample was not executed or opened in a desktop Office application.

## 1. Sample Provenance

The sample was generated locally from XML components and packaged into a DOCX archive.

The document was intentionally designed to include:

- Basic Word document XML
- Package content-type declarations
- Root package relationships
- Document-level relationships
- Core document properties
- Application properties
- An external hyperlink relationship

The external hyperlink was intentionally included for relationship-analysis practice.

## 2. Sample Identification

| Property | Finding |
|---|---|
| File name | `ooxml-lab-sample.docx` |
| Format | Microsoft Word 2007+ |
| Container | ZIP-based OOXML |
| Sample type | Synthetic benign fixture |
| Size | Approximately 3.1 KB |
| Execution | Not performed |

## 3. Integrity Verification

SHA256 was calculated for the original sample and the working copy.

```text
08bdb30404bb30422d46768caf69d3210b235aeb7ddd33734e6125ca9abba48d  samples-original/ooxml-lab-sample.docx

08bdb30404bb30422d46768caf69d3210b235aeb7ddd33734e6125ca9abba48d  working-copy/ooxml-lab-sample.docx
```

### Result

The hashes matched.

This confirmed that the working copy was byte-identical to the preserved original at the time of verification.

## 4. File Identification and ZIP Structure

The `file` utility identified the sample as:

```text
Microsoft Word 2007+
```

The initial bytes contained the ZIP signature:

```text
50 4b 03 04
```

ZIP integrity testing was performed using:

```bash
unzip -t working-copy/ooxml-lab-sample.docx
```

### Result

No errors were detected in the compressed data.

## 5. Package Inventory

The archive contained the following components:

```text
[Content_Types].xml
_rels/.rels
docProps/app.xml
docProps/core.xml
word/_rels/document.xml.rels
word/document.xml
```

The package was extracted into:

```text
package-extraction/unpacked/
```

The extracted package inventory contained six files.

## 6. Content-Type Analysis

The file:

```text
[Content_Types].xml
```

contained declarations for:

- XML files
- Relationship files
- Main Word document content
- Core document properties
- Extended application properties

The main document was declared using the WordprocessingML document content type.

No macro-enabled content type was identified during the performed inspection.

## 7. Root Relationship Analysis

The root relationship file:

```text
_rels/.rels
```

contained references to:

| Relationship | Target | Purpose |
|---|---|---|
| `rId1` | `word/document.xml` | Main document |
| `rId2` | `docProps/core.xml` | Core properties |
| `rId3` | `docProps/app.xml` | Extended properties |

These relationships connected the package root to the main document and metadata components.

## 8. Document Relationship Analysis

The document relationship file:

```text
word/_rels/document.xml.rels
```

contained one external hyperlink relationship.

Target:

```text
https://example.com/
```

Relationship mode:

```xml
TargetMode="External"
```

### Interpretation

The package contained an external relationship.

An external relationship is an investigation point because document relationships may reference remote resources. However, the presence of an external hyperlink does not independently establish malicious activity.

In this sample, the external relationship was intentionally created as part of the synthetic fixture.

The URL was not accessed.

## 9. Document Content Analysis

The main document file:

```text
word/document.xml
```

contained the following readable text:

```text
OOXML Package Structure Analysis - Lab 36

This is a benign synthetic document created for static analysis.

Example external relationship
```

The document also contained a hyperlink element referencing relationship ID `rId1`.

## 10. Metadata Analysis

### Core Properties

The following properties were observed:

| Property | Value |
|---|---|
| Title | Lab 36 OOXML Analysis Sample |
| Creator | Lab 36 Synthetic Sample |
| Subject | OOXML package structure analysis |
| Description | Benign synthetic document for static analysis. |

### Application Properties

| Property | Value |
|---|---|
| Application | Lab 36 Synthetic Generator |

### Interpretation

The metadata was consistent with the locally generated lab fixture.

Metadata can be useful during document triage, but values should not be treated as independently verified identity or provenance information.

## 11. Macro-Related Checks

The extracted package was searched for:

- `vbaProject`
- `macroEnabled`
- `vbaData`
- VBA-related filenames

No VBA-related files or indicators were identified during the performed checks.

This result is limited to the package contents and searches performed.

## 12. Embedded-Object Checks

The extracted package was checked for:

- `embeddings` directories
- OLE-related directories
- `.bin` files
- Embedded-object references
- Related package filenames

No embedded-object directories or `.bin` files were identified.

## 13. Media Checks

The package was checked for common media files, including:

- PNG
- JPG
- JPEG

No media files were identified.

## 14. Non-XML Component Checks

The extracted package was checked for files other than XML or relationship files.

No non-XML package components were identified.

## 15. XML Well-Formedness

The following six files were validated using `xmllint --noout`:

- `word/document.xml`
- `word/_rels/document.xml.rels`
- `docProps/app.xml`
- `docProps/core.xml`
- `[Content_Types].xml`
- `_rels/.rels`

### Result

No XML well-formedness errors were reported.

This confirms that the inspected files were well-formed XML. It does not establish full OOXML schema compliance.

## 16. Evidence Collection

Evidence and analysis artifacts were saved under:

```text
evidence/
analysis/
metadata/
logs/
```

The evidence inventory was recorded in:

```text
logs/lab36-evidence-inventory.txt
```

The extracted-file hashes were recorded in:

```text
evidence/extracted-file-hashes.txt
```

## 17. Findings Summary

### Confirmed Observations

- The sample was identified as Microsoft Word 2007+.
- The DOCX archive had a valid ZIP structure based on the integrity test.
- The original and working-copy hashes matched.
- The package contained six XML or relationship files.
- The document contained readable text.
- One external hyperlink relationship was identified.
- The external relationship targeted `https://example.com/`.
- The document contained synthetic metadata.
- No VBA-related indicators were identified in the performed checks.
- No embedded-object directories or `.bin` files were identified.
- No media files were identified.
- All six XML or relationship files passed XML well-formedness checks.

### Assessment

The examined sample was a synthetic benign test fixture.

The external hyperlink was intentionally included in the document. No malicious behavior was established through the static analysis performed.

### Unknowns and Limitations

- Full OOXML schema compliance was not tested.
- Dynamic behavior was not examined.
- The hyperlink was not accessed.
- Office application rendering was not evaluated.
- The checks do not establish the absence of every possible malicious technique.
- Metadata was created as part of the synthetic fixture and is not independently authenticated.

## 18. Final Conclusion

The investigation successfully demonstrated static inspection of an OOXML document package.

The analysis covered archive integrity, package inventory, XML structure, relationships, document text, metadata, external references, macro-related indicators, embedded objects, media, file types, and hashes.

The sample was synthetic and benign by design. The external hyperlink was intentional, and no malicious behavior was established through the performed checks.

The investigation demonstrates a repeatable approach to Office document triage while maintaining evidence integrity and clearly documenting analytical limitations.
