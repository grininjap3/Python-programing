# Python Programming Assignment 5 — CO5 (Data Acquisition, Cleaning, Analysis & AI Applications)

**Student:** CH Venkata Puneeth  
**Register Number:** 1925260234  
**Total:** 50 marks  

## Case study
A city air-quality monitoring network has 12 stations collecting hourly PM2.5, PM10, NO2, and temperature readings. Daily CSV data may contain blanks/NA, negative or unrealistic values, duplicates, and two stations reporting Fahrenheit. Citizen complaints also require sentiment analysis and summarization. Clean readings are stored in SQLite.

## Part A — Design and explanation (25 marks)

### A1 — Data acquisition design (7 marks)
Use a consistent CSV schema: date, hour, station ID, PM2.5, PM10, NO2, temperature. Validate IDs, date/hour, numeric fields, and missing values. Use SQLite stations and readings tables. CSV is useful for interchange; SQL supports indexed lookups, constraints, and aggregations.

### A2 — Cleaning and normalization (5 marks)
Treat blank and NA tokens as missing; reject negative pollutant values and assignment-defined unrealistic extremes (example rule: values over 999); remove duplicate station/date/hour records; convert Fahrenheit to Celsius for the two affected stations. Min-max normalization is (x-min)/(max-min); z-score is (x-mean)/standard deviation. Guard against zero range/standard deviation.

### A3 — Analysis and visualization (5 marks)
Use time-series lines, station-comparison bars, scatter plots, histograms, and box plots. Calculate daily summaries and compare Python-loop aggregation with SQL GROUP BY.

### A4 — Debugging and profiling (4 marks)
Use print for quick inspection, assertions for invariants, logging for diagnostics, and pdb for interactive debugging. Measure with time.perf_counter, timeit, and cProfile. Avoid production print noise.

### A5 — AI application design (4 marks)
Design a lexicon-based sentiment classifier with negation handling, an extractive summarizer, and a rule-based chatbot that queries the database. Compare a machine-learning option where appropriate.

## Part B — Implementation and engineering (25 marks)

### B1 — Cleaning pipeline (7 marks)
Read CSV, validate rows, filter missing/NA/negative/>999 values, normalize readings, insert records into SQLite using executemany, run queries, generate charts, and instrument timing.

**Illustrative filtering helper**
```python
def valid_value(value):
    if value is None or str(value).strip().upper() in {"", "NA"}:
        return False
    try:
        number = float(value)
    except (TypeError, ValueError):
        return False
    return 0 <= number <= 999
```

### B2 — Adversarial data (5 marks)
Test missing columns, wrong delimiters, encoding errors, empty files, malformed rows, and SQL-injection-like text. Use parameterized SQL placeholders (not string interpolation), batch insertion with executemany, and log failures while allowing the pipeline to continue where possible.

### B3 — Loops vs pandas vs SQL (8 marks)
Calculate daily averages using Python loops, pandas, and SQL. Benchmark with station counts 1, 12, and 120 and 8,760 hourly records per station; profile with cProfile and compare time, memory, and maintainability.

**Caution:** Timing tables in the sample report are placeholders/illustrative. Run actual benchmarks and replace them with measured data.

### B4 — Final engineering decision (5 marks)
Evaluate sentiment/summarization on 50 complaints, report agreement/accuracy, compare indexed query timings, and explain scaling to 100 more stations and 50,000 complaints/month. Production decision should address validation, parameterized SQL, logs, tests, monitoring, and limitations of lexicon-based sentiment.

## Pipeline
```
CSV acquisition → schema/row validation → cleaning/missing handling/deduplication
→ unit normalization (Fahrenheit to Celsius) → SQLite storage
→ SQL summaries + loop/pandas comparisons → charts and profiling
→ complaint sentiment, summaries, and chatbot query layer
```

## Concepts covered
Acquisition, schema validation, CSV robustness, missing values and outliers, unit conversion, normalization, SQLite/indexes/parameterized SQL, batch inserts, aggregation, visualization, profiling, sentiment analysis, summarization, and chatbot design.

## Evidence note
Console mockups are illustrative. Capture real terminal output, charts, profiler results, and benchmark timings from actual execution for final submission.