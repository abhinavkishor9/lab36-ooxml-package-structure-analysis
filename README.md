# Lab 36 – OOXML Package Structure Analysis

## Overview

This lab focuses on static analysis of an Office Open XML (OOXML) document by examining the internal structure of a synthetic Microsoft Word document (`.docx`).

The sample was created locally as a benign test fixture and packaged as a ZIP-based OOXML document. The investigation examined the document's package components, XML files, relationship definitions, document content, metadata, external references, and indicators associated with macros or embedded objects.

The objective was to understand how an Office document is structured internally and how analysts can inspect its components without opening or executing the document in a desktop Office application.

## Lab Objectives

- Understand the ZIP-based structure of DOCX/OOXML files.
- Identify package components and their purposes.
- Extract a document into a controlled analysis directory.
- Examine `[Content_Types].xml` and package relationships.
- Inspect document XML and recover readable text.
- Review document metadata and application properties.
- Identify external relationships and hyperlinks.
- Check for macro-related files and indicators.
- Check for embedded objects, media, and non-XML package components.
- Validate XML well-formedness.
- Preserve hashes and record evidence.
- Document findings, limitations, and troubleshooting.

## Environment

| Component | Details |
|---|---|
| Operating System | Ubuntu 24.04.5 LTS (WSL) |
| Analysis Type | Static analysis |
| Sample Type | Synthetic benign OOXML test fixture |
| Sample Format | Microsoft Word DOCX |
| Archive Utilities | zip, unzip |
| File Identification | file |
| XML Inspection | xmllint |
| Hashing | sha256sum |
| Execution | Not performed |

## Sample Information

| Attribute | Value |
|---|---|
| Sample Name | `ooxml-lab-sample.docx` |
| Sample Type | Synthetic benign test fixture |
| Creation Method | Locally generated XML files packaged using ZIP |
| File Format | Microsoft Word OOXML |
| External Relationship | `https://example.com/` |
| Execution Status | Not executed |
| Analysis Method | Static analysis |

### SHA256

```text
08bdb30404bb30422d46768caf69d3210b235aeb7ddd33734e6125ca9abba48d
```

The original and working-copy SHA256 hashes matched during verification.

## Analysis Performed

### 1. Sample Identification

- Identified the sample using `file`.
- Confirmed that the document was recognized as Microsoft Word 2007+.
- Examined the initial bytes of the file.
- Confirmed the ZIP signature.
- Tested archive integrity using `unzip -t`.

### 2. Package Structure Inspection

- Listed the package contents.
- Examined ZIP archive details.
- Extracted the package into a controlled directory.
- Created an inventory of extracted components.

### 3. XML Analysis

Inspected the following components:

- `[Content_Types].xml`
- `_rels/.rels`
- `word/document.xml`
- `word/_rels/document.xml.rels`
- `docProps/core.xml`
- `docProps/app.xml`

### 4. Relationship Analysis

Reviewed package-level relationships and document-level relationships.

The document contained an external hyperlink relationship pointing to:

```text
https://example.com/
```

The relationship was explicitly marked with:

```xml
TargetMode="External"
```

### 5. Document Content Analysis

Recovered readable text from the document XML and inspected hyperlink references.

### 6. Metadata Analysis

Reviewed:

- Document title
- Creator
- Subject
- Description
- Application property

### 7. Macro and Embedded-Object Checks

Checked for:

- VBA-related file names
- `vbaProject` indicators
- Macro-enabled content type indicators
- Embedded object directories
- OLE-related components
- `.bin` files
- Media files
- Non-XML package components

### 8. XML Well-Formedness

All six extracted XML/relationship files were checked using `xmllint --noout`.

No XML well-formedness errors were reported.

## Key Findings

- The sample was identified as a Microsoft Word OOXML document.
- The document was stored as a ZIP-based package.
- ZIP integrity testing completed without errors.
- The package contained six XML or relationship files.
- The main document content was readable from `word/document.xml`.
- The package contained a single external hyperlink relationship to `https://example.com/`.
- The external relationship was intentional and part of the synthetic sample.
- Document metadata contained synthetic lab-related values.
- No VBA-related files or indicators were identified during the performed checks.
- No embedded-object directories or `.bin` files were identified.
- No media files were identified.
- All extracted XML and relationship files passed well-formedness checks.

## Important Limitations

- The sample was synthetic and created specifically for this lab.
- No dynamic execution was performed.
- XML well-formedness does not establish complete OOXML schema compliance.
- The absence of identified macro or embedded-object indicators is limited to the checks performed.
- The external hyperlink was not accessed.
- Metadata values were controlled by the sample-generation process.
- The analysis does not establish how Microsoft Word or another Office application would render the document.
- Findings from a synthetic sample cannot be generalized to real-world malicious Office documents.

## Conclusion

This lab demonstrated how a DOCX file can be inspected as a structured ZIP package rather than relying solely on its appearance in a document viewer.

By examining package components, XML relationships, document content, metadata, external references, and embedded-object indicators, the investigation established a structured approach to Office document triage.

The sample was a benign synthetic fixture. The external hyperlink was intentional, and no malicious behavior was established through the static checks performed.

## Skills Demonstrated

- Office document static analysis
- OOXML package inspection
- ZIP archive analysis
- XML inspection and validation
- Relationship analysis
- Metadata analysis
- External-reference identification
- Macro and embedded-object triage
- SHA256 integrity verification
- Evidence preservation
- Investigation documentation
- Findings and limitations reporting
