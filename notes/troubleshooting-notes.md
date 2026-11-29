# Lab 36 – Troubleshooting Notes

## Overview

This document records issues encountered while building the synthetic OOXML sample and performing static package analysis.

The purpose is to document actual workflow problems, their causes, corrective actions, and validation methods.

---

## Issue 1 – Sample Creation in an Incorrect Nested Directory

### Problem

While creating the synthetic sample, directory creation and navigation commands were accidentally repeated.

The shell was located in a nested directory:

```text
sample-intake/build/sample-intake/build/
```

The DOCX file was therefore created at an unexpected location.

### Expected Location

```text
sample-intake/ooxml-lab-sample.docx
```

### Actual Initial Location

```text
sample-intake/build/sample-intake/ooxml-lab-sample.docx
```

### Detection

The expected file location was checked using:

```bash
ls -lh sample-intake/ooxml-lab-sample.docx
```

The command returned:

```text
No such file or directory
```

The file was located using:

```bash
find ~/malware-yara-labs/lab36 \
  -name "ooxml-lab-sample.docx" \
  -type f
```

### Resolution

The sample was moved to the intended intake directory:

```bash
mv ~/malware-yara-labs/lab36/sample-intake/build/sample-intake/ooxml-lab-sample.docx \
   ~/malware-yara-labs/lab36/sample-intake/ooxml-lab-sample.docx
```

### Validation

```bash
ls -lh ~/malware-yara-labs/lab36/sample-intake/ooxml-lab-sample.docx
```

The file was confirmed at the expected location.

### Lesson Learned

Verify the current working directory using:

```bash
pwd
```

before creating files or packaging sample contents.

Use directory listings and `find` when a file is not located where expected.

---

## Issue 2 – Attempting to Access `_rels/.rels` Directly

### Problem

A directory relationship path was entered directly into the shell:

```bash
_rels/.rels
```

The shell attempted to execute or resolve the path relative to the current directory.

### Error

```text
-bash: _rels/.rels: No such file or directory
```

### Cause

The relationship file existed inside the extracted package, not in the Lab 36 root directory.

### Resolution

The correct extracted-package path was used:

```bash
xmllint --format package-extraction/unpacked/_rels/.rels
```

### Lesson Learned

Use the full path to files inside the extracted package.

When working with OOXML relationship files, remember that their paths are relative to the package structure.

---

## Issue 3 – Confirming the Sample Was Actually a DOCX Package

### Problem

A file extension alone is insufficient to establish the actual file format.

### Resolution

Several independent checks were performed.

#### File Identification

```bash
file samples-original/ooxml-lab-sample.docx
```

Observed:

```text
Microsoft Word 2007+
```

#### ZIP Signature

```bash
xxd -l 16 working-copy/ooxml-lab-sample.docx
```

Observed signature:

```text
50 4b 03 04
```

#### ZIP Integrity

```bash
unzip -t working-copy/ooxml-lab-sample.docx
```

Observed:

```text
No errors detected in compressed data
```

### Lesson Learned

Combine file identification, signature inspection, archive listing, and integrity testing instead of relying only on the filename extension.

---

## Issue 4 – XML Files Were Not Initially Readable in a Convenient Format

### Problem

XML components were compactly formatted and difficult to inspect manually.

### Resolution

XML was formatted using:

```bash
xmllint --format input.xml
```

Formatted output was saved to the analysis directory.

Example:

```bash
xmllint --format \
  package-extraction/unpacked/word/document.xml \
  > analysis/document-formatted.xml
```

### Lesson Learned

Formatting XML makes package relationships, content types, document text, and metadata easier to review.

---

## Issue 5 – XML Validation Scope

### Problem

A successful XML validation could be misinterpreted as proof that the entire OOXML document was valid or safe.

### Resolution

The validation was performed using:

```bash
xmllint --noout input.xml
```

This check confirms XML well-formedness.

### Limitation

It does not establish:

- Full OOXML schema compliance
- Office application compatibility
- Document safety
- Absence of malicious content
- Absence of all possible suspicious features

### Lesson Learned

Document the scope of validation precisely. XML well-formedness and OOXML schema validation are different checks.

---

## Issue 6 – Searching for External URLs

### Problem

A basic URL search could return XML namespace declarations and relationship type URLs alongside actual external references.

### Resolution

The following checks were used together:

```bash
grep -Rni 'TargetMode="External"' \
  package-extraction/unpacked
```

And:

```bash
grep -RniE 'https?://|ftp://' \
  package-extraction/unpacked
```

### Interpretation

The first search specifically looked for relationships marked as external.

The second search was a broader URL-pattern search and could also return namespace declarations or relationship type URLs.

### Lesson Learned

A URL-pattern match alone does not establish that a document contains an external hyperlink. Inspect the relationship context and target mode.

---

## Issue 7 – Macro and Embedded-Object Checks

### Problem

A package can contain components beyond the primary document XML, so checking only `word/document.xml` would provide incomplete coverage.

### Resolution

The package was searched for macro-related strings and files:

```bash
grep -RniE 'vbaProject|macroEnabled|vbaData' \
  package-extraction/unpacked || true
```

Files were also checked for VBA project filenames and `.bin` extensions.

Embedded-object directories were checked using:

```bash
find package-extraction/unpacked -type d \
  \( -iname 'embeddings' -o -iname 'oleobject' \) \
  -print
```

### Lesson Learned

Check package-level content, filenames, directories, and relationship definitions. Absence of matches should be reported as limited to the performed checks.

---

## Issue 8 – Evidence Inventory and Report Validation

### Problem

A long report-creation command was started using a shell heredoc. The initial content was incomplete, and the shell interaction showed that the report needed to be edited and verified.

### Resolution

The report was opened for manual editing:

```bash
nano reports/ooxml-analysis-report.md
```

### Validation Recommended

After completing the report, verify its structure:

```bash
ls -lh reports/ooxml-analysis-report.md

head -n 30 reports/ooxml-analysis-report.md

tail -n 30 reports/ooxml-analysis-report.md

grep -n '^## ' reports/ooxml-analysis-report.md
```

### Lesson Learned

After creating long documentation files, validate the actual saved file instead of assuming the heredoc or editor operation produced the intended final content.

---

## General Lessons

- Verify the current directory before file creation.
- Avoid repeated directory creation/navigation commands without checking `pwd`.
- Use `find` to locate misplaced files.
- Preserve the original sample and analyze a separate working copy.
- Verify original and working-copy hashes.
- Inspect file signatures in addition to extensions.
- Validate archive integrity before extraction.
- Inspect relationships instead of relying on URL searches alone.
- Treat XML well-formedness as a limited validation result.
- Document negative findings with the scope of the checks performed.
- Validate long Markdown reports after creation.
- Keep observations, interpretations, conclusions, and unknowns separate.
