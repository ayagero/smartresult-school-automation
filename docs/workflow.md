# SmartResult — Application Workflow

## Overview

SmartResult automates repetitive student result retrieval and PDF generation through an existing school portal.

The application uses browser automation to access student result pages and generate individual PDF documents.

## 1. Launch the Application

The user launches the SmartResult Windows executable.

The application starts its bundled Chromium browser environment.

## 2. Manual Portal Authentication

The user signs in to the school portal manually.

This keeps authentication under the user's control and avoids storing portal credentials in the application.

## 3. Navigate to the Student List

After signing in, the user navigates to the student information or student list page.

SmartResult selects the available page size for bulk processing and waits for the portal to reload.

## 4. Retrieve Student Records

The application collects the result-selection links for the students displayed in the portal.

The class name is detected from the page heading.

## 5. Select Academic Session and Term

The application dynamically retrieves the academic sessions available in the portal.

The user selects:

- Academic session
- Academic term (First, Second or Third Term)

## 6. Generate Individual PDFs

SmartResult processes the collected student result links.

For each student, it uses Chromium and the Chrome DevTools Protocol to generate an individual PDF document.

The browser's manual print dialog is not required.

## 7. Organise Generated Results

The generated PDFs are organised automatically by academic session, class and term.

Example:

```text
Documents/
└── SmartResult_Results/
    └── 2026-2027_JSS Three A/
        └── First Term/
            ├── Student One.pdf
            ├── Student Two.pdf
            └── processing_log.csv
```

Duplicate filenames are handled by adding a suffix rather than overwriting an existing file.

## 8. Processing Log

A CSV processing log is maintained in the output folder to provide a record of processing activity.

## Processing Modes

SmartResult supports two processing approaches:

- **Test mode:** Processes the first two students to verify the workflow.
- **Full-class mode:** Processes the complete collected student list.

## Workflow Summary

```text
Launch Application
        |
        v
Sign in to School Portal
        |
        v
Open Student List
        |
        v
Collect Student Result Links
        |
        v
Select Session and Term
        |
        v
Generate Individual PDFs
        |
        v
Organise Output Files
        |
        v
Maintain CSV Processing Log
```

## Important Note

The current implementation is designed around a specific school portal structure. It is not yet a universal automation solution for every school management platform.
