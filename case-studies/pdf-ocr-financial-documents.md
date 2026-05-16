# Case Study: PDF OCR Financial Documents

## Executive Summary

The PDF OCR Financial Documents project was created to automate document review workflows involving scanned PDFs.

The project combines PDF rendering, OCR, text cleaning, AI-assisted extraction, Excel output generation and page-reference matching between spreadsheets and PDF files.

---

## Business Problem

Scanned PDFs create operational bottlenecks because the text is not selectable or easily searchable.

Manual workflows often require:

- Opening each PDF;
- Reading documents visually;
- Copying names, values and dates into Excel;
- Searching large PDF packages page by page;
- Validating spreadsheet rows against source documents;
- Tracking which items were found and which were not.

This is slow and error-prone, especially when dealing with many documents.

---

## Solution Built

The project includes two workflows:

### OCR + AI Extraction

Converts scanned PDFs into structured outputs.

```mermaid
flowchart TD
    A[Scanned PDF] --> B[PDF Rendering]
    B --> C[Tesseract OCR]
    C --> D[Text Cleaning]
    D --> E[AI-Assisted Extraction]
    E --> F[Excel / CSV Output]
```

### Excel vs PDF Page Checker

Finds the PDF page corresponding to each spreadsheet row.

```mermaid
flowchart TD
    A[Excel Control Sheet] --> B[Normalize Name / Value / Period]
    C[PDF Pages] --> D[Text Extraction / OCR Fallback]
    B --> E[Fuzzy Matching]
    D --> E
    E --> F[Page Reference Output]
```

---

## Technical Stack

| Layer | Tools |
|---|---|
| Language | Python |
| PDF Processing | PyMuPDF |
| OCR | Tesseract, pytesseract |
| Image Handling | Pillow |
| Data Processing | Pandas |
| Excel Output | OpenPyXL |
| Matching | Regex, normalization, fuzzy matching |
| AI Extraction | API-based extraction layer |

---

## Business Impact

| Area | Impact |
|---|---|
| Manual Work Reduction | Reduces visual inspection and manual typing. |
| Search Efficiency | Finds relevant PDF pages automatically. |
| Data Structuring | Converts scanned text into spreadsheet-ready data. |
| Auditability | Saves OCR outputs, fallback files and logs. |
| Exception Handling | Flags unmatched records for manual review. |
| Scalability | Processes many documents with consistent logic. |

---

## Key Lessons

- OCR quality depends heavily on scan quality and DPI.
- Logs and fallback files are essential for reviewing extraction failures.
- Fuzzy matching is useful when OCR text is imperfect.
- AI extraction should be treated as a structured assistant, not an unchecked source of truth.

---

## Public-Safe Scope

The public version excludes:

- Real PDFs;
- Legal case data;
- Client names;
- Production Excel files;
- API keys;
- Private paths;
- Generated outputs from real documents.
