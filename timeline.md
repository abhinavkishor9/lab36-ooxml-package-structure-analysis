# Lab 36 – Timeline

## OOXML Package Structure Analysis

This timeline records the sequence of actions performed during the lab.

| Phase | Activity | Result |
|---|---|---|
| 1 | Created Lab 36 directory structure | Analysis workspace established |
| 2 | Updated Ubuntu package repositories | Repository update completed |
| 3 | Installed `zip` and `libxml2-utils` | Required tools installed; `unzip` and `file` already available |
| 4 | Verified tool versions | Tool availability confirmed |
| 5 | Created synthetic OOXML XML components | Package components generated locally |
| 6 | Packaged the XML components into a DOCX archive | Synthetic DOCX created |
| 7 | Checked the expected sample location | Sample was not initially present at expected path |
| 8 | Located the misplaced sample | File found in nested directory |
| 9 | Moved the sample to the intake directory | Correct sample location established |
| 10 | Recorded sample provenance | Synthetic origin and intended external reference documented |
| 11 | Copied the sample into original and working-copy directories | Sample preservation workflow established |
| 12 | Calculated SHA256 hashes | Original and working copy matched |
| 13 | Identified file format | Microsoft Word 2007+ |
| 14 | Inspected ZIP signature | ZIP signature observed |
| 15 | Tested archive integrity | No compressed-data errors detected |
| 16 | Listed ZIP package contents | Package inventory established |
| 17 | Extracted the package | Six package files extracted |
| 18 | Inspected content-type declarations | Main document and metadata content types identified |
| 19 | Inspected root relationships | Main document and metadata relationships identified |
| 20 | Inspected document relationships | External hyperlink relationship identified |
| 21 | Formatted and inspected document XML | Readable document text recovered |
| 22 | Inspected core and application metadata | Synthetic metadata values identified |
| 23 | Searched for external references | Intentional external relationship confirmed |
| 24 | Checked for macro-related indicators | No VBA-related indicators identified during performed checks |
| 25 | Checked for embedded objects | No embedded-object directories or `.bin` files identified |
| 26 | Checked for media files | No media files identified |
| 27 | Checked for non-XML package components | No non-XML files identified |
| 28 | Validated XML well-formedness | All six XML/relationship files passed |
| 29 | Recorded package file sizes and types | Evidence files created |
| 30 | Calculated extracted-file hashes | Extracted component hashes recorded |
| 31 | Created evidence inventory | Evidence and analysis artifact inventory recorded |
| 32 | Created investigation report | Report file initiated and edited for completion/validation |

## Final Status

- Sample generation: Completed
- Sample preservation: Completed
- Integrity verification: Completed
- Package extraction: Completed
- XML and relationship inspection: Completed
- Metadata inspection: Completed
- External-reference inspection: Completed
- Macro and embedded-object checks: Completed
- XML well-formedness validation: Completed
- Evidence collection: Completed
- Report creation: Initiated; final saved contents should be verified

## Investigation Conclusion

The static analysis of the synthetic DOCX sample was completed.

The investigation established the package structure, identified the intentional external hyperlink, inspected metadata and document content, and recorded the results of macro, embedded-object, media, and XML checks.

No malicious behavior was established through the checks performed.
