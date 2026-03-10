# Modular Report Generation System (SPI-based)

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-02303A?style=for-the-badge&logo=gradle&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-SPI_Modular-blue?style=for-the-badge)

This project is a highly extensible and reusable software system designed for generating structured reports in various formats. Developed as part of the **"Software Components"** course (2024/2025) at the **Faculty of Computer Science (RAF)**[cite: 2, 4, 5].

The core of the system is built on the **Service Provider Interface (SPI)** concept, allowing separate development and dynamic loading of reporting implementations at runtime.

## Architecture & Modules

The system is divided into multiple independent components connected via **Gradle**:

1.  **Reporting API**: The central specification containing abstract operations and common implementations for the reporting process[cite: 14].
2.  **Calculations Component**: A dedicated dependency that handles data operations (SUM, AVG, COUNT, MIN, MAX, and basic arithmetic between columns).
3.  **Implementation Components (SPI)**:
    * **Plain Text (TXT)**: Generates unformatted reports with fixed-width aligned columns.
    * **HTML & PDF**: Generates rich-text reports with CSS-like styling options (bold, italic, underlines, tables).
    * **Markdown**: Supports formatted reports using the Markdown standard.

## Key Features

### Diverse Data Sources
The system can ingest data from multiple sources:
* **Databases**: Direct connection and SQL query execution.
* **CSV Files**: Parsing and report generation from local files.
* **In-memory structures**: Lists and Maps.

### Advanced Reporting Logic
* **Table Formatting**: Support for headers, row numbering, and summaries[cite: 26, 27, 32].
* **Column Calculations**: Automatically generate data for columns based on arithmetic operations (+, -, *, /) of other columns[cite: 33, 34].
* **Summaries**: End-of-report summaries containing complex calculations (e.g., conditional COUNT, AVERAGE of numeric columns)[cite: 27, 29, 31].

### Command Line Interface (CLI)
A standalone CLI tool that utilizes the SPI to:
* Dynamically list all available reporting implementations (plugins).
* Connect to databases or local CSV files via command-line arguments.
* Allow users to define custom report criteria like headers, summaries, and formats.


## Tech Stack
* **Language**: Kotlin
* **Build Tool**: Gradle
* **Design Concept**: Service Provider Interface (SPI)
* **Data Formats**: HTML, PDF, Markdown, Plain Text


## Credits & Authors
* **Project Specification**: Dr. Bojana Dimić Surla, Full Professor
* **Implementation**: Vidan Stojic & Marko Stojicic
* **Institution**: Union University, Faculty of Computer Science (RAF)
