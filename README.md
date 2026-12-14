# SolidRefactoringLab

COMP 019 · Activity 5

Run `dotnet run` in this folder with the .NET 10 SDK.

```text
Formatting report as a PDF...
Saving report data to Q1_Report.pdf...
```

The program simulates formatting and saving through console messages, as in the lab example.

## What changed

- **Single responsibility.** ReportManager asks a formatter to generate the report. ReportSaver handles saving.
- **Open/closed.** Each format implements IReportFormatter. To add another format, write a new formatter and select it in Main. ReportManager stays the same.

To try the other formats, change `new PdfFormatter()` in Main to `new WordFormatter()` or `new PlainTextFormatter()` and change the example filename to match.
