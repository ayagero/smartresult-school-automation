# SmartResult — School Result Automation

**Automating repetitive student result processing and PDF generation.**

## Application Preview

### Application Running
![SmartResult application running](screenshots/5.png)

### Browser Automation
![SmartResult browser automation](screenshots/2.png)

### Generated Results Organisation
![Organised student result PDFs](screenshots/8.png)

### Sample Generated Result
![Sample generated student result](screenshots/9.png)

### Standalone Windows Application
![SmartResult standalone Windows application](screenshots/1.png)

SmartResult is a Python-based Windows desktop application developed to simplify the process of retrieving and printing student academic results from a school portal.

The project started with a practical challenge: manually accessing and printing individual student results was repetitive and time-consuming. SmartResult was developed to automate that workflow and organise the generated results into structured PDF files.

## The Problem

In the school environment where this project originated, result printing involved accessing student records individually and printing results one after another.

During result processing periods, some teachers had to remain at school late into the evening while waiting for class results to be printed.

This presented an opportunity to automate the repetitive parts of the process.

## The Solution

I developed SmartResult using Python and Playwright to automate browser interactions, retrieve student result pages and generate individual PDF documents.

The application works with the existing school portal rather than replacing it.

The user logs in manually, navigates to the student list, selects an academic session and term, and allows the application to process the students' results.

## Key Features

- **Bulk student processing:** Processes student records from the portal's paginated list.
- **Dynamic academic sessions:** Retrieves available academic sessions directly from the portal.
- **Term selection:** Supports First, Second and Third Term.
- **Individual PDF generation:** Generates a separate PDF document for each student.
- **Automatic file organisation:** Organises generated results by academic session, class and term.
- **Meaningful filenames:** Uses student names for generated PDF filenames.
- **Duplicate protection:** Prevents files with identical names from overwriting one another.
- **Processing log:** Maintains a CSV record of processing activity.
- **Test mode:** Allows a small test run before processing an entire class.

## How It Works

1. The user launches the Windows application.
2. The browser opens and the user signs in to the school portal.
3. The user navigates to the student information page.
4. SmartResult collects the student result links.
5. The user selects an academic session and term.
6. The application generates individual PDF documents.
7. The PDFs are automatically organised into folders.
8. A CSV processing log is maintained.

## Output Organisation

Generated results follow a structured folder arrangement:

```text
Documents/
└── Alfurqan_Results/
    └── 2026-2027_JSS Three A/
        └── First Term/
            ├── Student One.pdf
            ├── Student Two.pdf
            ├── Student Three.pdf
            └── processing_log.csv
```

*The folder and student names above are illustrative examples.*

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Application development |
| Playwright | Browser automation |
| Chromium | Browser execution and PDF rendering |
| Chrome DevTools Protocol | PDF generation |
| CSV | Processing logs |
| PyInstaller | Packaging into a standalone Windows application |
| WinRAR SFX | Self-extracting distribution package |

## From Python Script to Desktop Application

The initial solution was developed as a Python script.

After demonstrating that the workflow worked, the school expressed interest in retaining the application for future use.

I therefore packaged it into a standalone Windows application using PyInstaller and bundled the required Playwright browser files.

This removed the need for a separate Python and Playwright installation on the target computer.

## Testing and Results

The application was tested during development using both a small test run and a complete class-processing run.

The tests confirmed that the application could:

- Retrieve student result links.
- Process the selected academic session and term.
- Generate individual PDF files.
- Organise the output correctly.
- Maintain a processing log.

The solution reduced the need for repetitive manual browser navigation and individual printing.

**Note:** A formal before-and-after time study has not yet been conducted, so no quantified time-saving claim is made.

## My Role

I initiated the project after identifying a practical problem in the school result-processing workflow.

I independently developed the solution, using AI assistance during development and troubleshooting.

My responsibilities included:

- Identifying the problem and defining the automation workflow.
- Developing the Python automation script.
- Implementing PDF generation and file organisation.
- Testing and troubleshooting the application.
- Packaging the solution as a standalone Windows application.

## Challenges and Lessons

Some of the challenges addressed during development included:

- Handling page reloads when changing the number of students displayed.
- Retrieving academic sessions dynamically.
- Collecting the correct student result links.
- Generating PDFs without relying on the browser's manual print dialog.
- Preventing duplicate filenames from overwriting existing files.
- Bundling Chromium and application dependencies for deployment.

The project reinforced an important lesson: practical software development begins with understanding a real problem and building a solution around the people experiencing it.

## Future Improvements

Potential improvements include:

- A graphical application interface.
- Improved error handling and recovery.
- Processing progress indicators and summaries.
- Easier installation and update management.
- Compatibility testing across more Windows computers and school environments.

## Project Status

**Completed and tested.**

The current implementation was developed around a specific school portal workflow. It is not yet a universal result-processing system for every school platform.

## Acknowledgement

Developed independently with AI assistance.

---

*SmartResult — Turning repetitive school administration tasks into automated workflows.*
