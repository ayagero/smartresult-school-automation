# SmartResult — Technical Overview

## 1. Architecture

SmartResult is a Python desktop automation application built around an existing web-based school management portal.

It uses Playwright to control a Chromium browser, retrieve student result pages and generate PDF documents.

### High-level architecture

```text
              USER
                |
                v
       SMARTRESULT APPLICATION
                |
                v
       PLAYWRIGHT AUTOMATION
                |
                v
       CHROMIUM BROWSER
                |
                v
       SCHOOL MANAGEMENT PORTAL
                |
                v
       STUDENT RESULT PAGES
                |
                v
       PDF GENERATION
                |
                v
       OUTPUT ORGANISATION
                |
          +-----+------+
          |            |
          v            v
      PDF FILES     CSV LOG
```

## 2. Technology Stack

### Python
Used for application logic, workflow coordination, file management and user interaction.

### Playwright
Provides browser automation, including page navigation, element interaction and retrieval of student result links.

### Chromium
Provides the browser environment used to access the portal and render student results.

### Chrome DevTools Protocol (CDP)
The `Page.printToPDF` command is used to generate PDF documents directly from browser-rendered result pages.

### CSV
Used to maintain processing records.

### PyInstaller
Packages the Python application and its dependencies into a distributable Windows application.

## 3. Browser Automation

The application uses Playwright's synchronous Python API.

The user performs portal authentication manually before the automation begins.

The browser profile is maintained in the application's local application-data directory to support the browser workflow.

## 4. Dynamic Data Retrieval

Academic sessions are retrieved from the portal's session selection element rather than being permanently hardcoded into the application.

This allows the application to work with sessions added to the portal, subject to compatibility with the portal's structure.

The class name is also retrieved dynamically from the student information page heading.

## 5. PDF Generation

Individual student result pages are rendered using Chromium.

The application uses the Chrome DevTools Protocol's `Page.printToPDF` method to generate PDF documents without requiring manual interaction with the browser print dialog.

## 6. File Management

Generated PDFs are organised by:

- Academic session
- Class
- Academic term

The application also handles duplicate filenames to prevent existing files from being overwritten.

## 7. Deployment

The application was initially developed as a Python script.

PyInstaller was used to package the application and its dependencies. The Playwright Chromium browser was bundled so that the target computer does not need a separate Python or Playwright installation.

The application is distributed as a folder containing the executable and its supporting files.

A self-extracting archive can also be used to simplify deployment.

## 8. Design Considerations

The implementation prioritises:

- Reuse of the existing school portal.
- Manual user authentication.
- Reduced repetitive interaction.
- Individual PDF output.
- Structured file organisation.
- Duplicate-file protection.
- Compatibility with the bundled browser environment.

## 9. Current Limitations

- The application depends on the availability and structure of the school portal.
- Changes to the portal's HTML structure may require code updates.
- An active portal connection is required during processing.
- The current interface is console-based rather than a graphical desktop interface.
- Broader compatibility across different school portals has not yet been implemented.

## 10. Future Technical Improvements

- Graphical user interface.
- Better error recovery and retry mechanisms.
- Detailed processing summaries.
- Configurable portal integration.
- Automated compatibility testing.
- Improved application update management.

---

*Technical documentation for SmartResult School Result Automation.*
