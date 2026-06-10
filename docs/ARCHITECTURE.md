# Report Studio Architecture

## Version

0.1

---

# Overview

Report Studio is a document generation platform for Odoo that enables users to create dynamic reports from reusable templates without custom development.

The architecture is designed to separate:

* Data Retrieval
* Template Processing
* Rendering
* Export Generation

This separation allows future support for:

* Excel Reports
* PDF Reports
* Word Documents
* Labels
* Email Templates

without changing the core architecture.

---

# High-Level Architecture

```text
+--------------------+
|     Odoo User      |
+----------+---------+
           |
           v
+--------------------+
|   Report Wizard    |
+----------+---------+
           |
           v
+--------------------+
| Execution Service  |
+----------+---------+
           |
           v
+--------------------+
|  Data Provider     |
+----------+---------+
           |
           v
+--------------------+
| Template Engine    |
+----------+---------+
           |
           v
+--------------------+
| Render Engine      |
+----------+---------+
           |
           v
+--------------------+
| Export Generator   |
+--------------------+
```

---

# Core Components

## 1. Template Management

Responsible for:

* Uploading templates
* Versioning templates
* Storing metadata
* Template validation

### Supported Formats

Initial:

* XLSX

Future:

* DOCX
* PDF
* HTML

---

## 2. Data Provider Layer

Responsible for retrieving data from Odoo.

The renderer should never directly access Odoo models.

### Responsibilities

* Execute domains
* Apply filters
* Resolve related fields
* Convert data into standard format

### Example Output

```python
{
    "company_name": "Trinity Tech",
    "report_date": "2026-06-10",
    "lines": [
        {
            "product": "Product A",
            "qty": 10
        }
    ]
}
```

---

## 3. Template Engine

Responsible for parsing placeholders.

### Supported Placeholders

Simple Field

```text
{{company_name}}
```

Nested Field

```text
{{partner.country}}
```

Collection

```text
{{#lines}}
{{product}}
{{qty}}
{{/lines}}
```

---

## 4. Render Engine

Responsible for:

* Replacing placeholders
* Expanding repeat blocks
* Preserving formatting
* Preserving formulas

Output:

```text
Filled Workbook Object
```

---

## 5. Export Generator

Responsible for converting rendered content into final documents.

### MVP

* XLSX

### Future

* PDF
* DOCX
* CSV

---

## 6. Execution Service

Coordinates the entire report generation process.

Workflow:

```text
Template
  ↓
Data Provider
  ↓
Template Engine
  ↓
Render Engine
  ↓
Export Generator
```

---

# Odoo Models

## report.studio.template

Stores report templates.

Fields:

```python
name
description
template_file
template_type
version
active
company_id
```

---

## report.studio.datasource

Defines data source configuration.

Fields:

```python
name
model_id
domain
active
```

---

## report.studio.execution

Stores generation history.

Fields:

```python
template_id
user_id
generated_at
status
file_attachment_id
```

---

## report.studio.schedule

Stores scheduled reports.

Fields:

```python
template_id
frequency
next_run
email_to
active
```

---

# Folder Structure

```text
report_studio/

├── models/
├── wizard/
├── services/
│   ├── execution_service.py
│   ├── template_service.py
│   ├── datasource_service.py
│
├── engines/
│   ├── parser.py
│   ├── renderer.py
│   ├── exporter.py
│
├── security/
├── views/
├── data/
├── tests/
└── static/
```

---

# Design Principles

## Platform First

Avoid module-specific logic.

Bad:

```python
stock_report_generator.py
```

Good:

```python
renderer.py
```

---

## Engine Isolation

Rendering logic must work outside Odoo.

The engine should be executable as:

```bash
python render.py
```

without Odoo.

---

## Extensibility

Future report types should be added through adapters.

Example:

```text
ExcelAdapter
PDFAdapter
WordAdapter
```

without modifying the core engine.

---

# Future Architecture

```text
Report Studio

├── Excel Engine
├── PDF Engine
├── Word Engine
├── Dashboard Engine
├── AI Assistant
└── Marketplace
```
