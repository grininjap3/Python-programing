# Python Programming Assignment 4 — CO4 (Files, Exceptions, Modules & Packages)

**Student:** CH Venkata Puneeth  
**Register Number:** 1925260234  
**Total:** 50 marks  

## Assignment overview
This assignment focuses on robust file processing, exception handling, modular design, packages, and a college-fest registration desk that consolidates department files.

## Task 1 — File-processing design review (6 marks)
For a fragile hostel-mess bill script: use `with open(...)`, stream line-by-line, validate each line before conversion, catch expected errors specifically (FileNotFoundError, ValueError, UnicodeDecodeError), retain rejected lines with line numbers/reasons, and avoid partial outputs when possible. Whole-file loading is O(file size) memory; streaming requires constant extra memory (excluding accumulated results).

## Task 2 — Attendance processing design (8 marks)
Read each monthly biometric file once. Validate student IDs and dates/status, accumulate totals in a dictionary keyed by student ID, then write the summary. Avoid rereading all records for every student; one-pass accumulation is more efficient than repeated rescans.

**Pseudocode**
```
initialize attendance totals
for each monthly file:
    open safely
    for each record:
        validate student ID and date/status
        update totals for that student
write summary file
```

## Task 3 — Error handling (9 marks)
Use a custom `InvalidRecord` exception for validation failures. Use try for risky operations, except for expected failures, else for the success path, and finally for cleanup/logging. Avoid broad silent except blocks.

## Task 4 — File and exception forensics (7 marks)
Repair log defects such as missing newlines, overwriting instead of appending, and files not being closed. Use context managers, append mode, explicit newline separators, structured error messages, and consistent log formatting.

## Task 5 — Utility organized four ways (7 marks)
Compare a single script, reusable module, multiple modules, and a package. Modules/packages improve separation of concerns, reuse, testability, and maintainability as complexity grows. Keep functions focused and imports explicit.

## Task 6 — College fest registration desk (13 marks)
Consolidate five department files into a master list, event-wise lists, and a summary. Handle duplicate registrations, invalid emails, damaged rows, missing files, and log rejected records.

**Suggested package structure**
```
fest_registration/
    __init__.py
    main.py
    reader.py
    validators.py
    merger.py
    reports.py
    data/department_files/
    output/
        master_list.csv
        event_lists/
        summary.txt
        errors.log
```

**Pipeline:** safely read each department file → validate columns/IDs/email/events → detect duplicates → skip damaged records with reason → continue when a file is missing while logging → merge accepted records → generate master list, event lists and summary → write outputs safely.

## Key concepts
Context managers, streaming, CSV parsing, validation, custom exceptions, try/except/else/finally, logging, modular design, package imports, complexity and reliability.

## Evidence note
Console mockups are illustrative. Run the programs and capture genuine terminal screenshots before final submission if required.