# Product Requirements Document

# Report Studio

## Version

0.1 MVP

---

# 1. Executive Summary

Report Studio is a no-code report generation platform for Odoo that enables business users, consultants, and administrators to create dynamic Excel-based reports without requiring developer involvement.

Users can upload an Excel template, map Odoo data fields, configure repeating sections, apply filters, and generate formatted reports directly from Odoo.

The platform is designed as a generic reporting framework rather than a module-specific reporting solution, allowing future expansion across all Odoo applications.

---

# 2. Problem Statement

Many Odoo implementations require custom reports.

Current workflow:

1. Business requests report.
2. Functional consultant designs format.
3. Developer creates XLSX export logic.
4. Customer requests revisions.
5. Developer updates code.

This process creates:

* High implementation cost
* Long delivery cycles
* Dependency on developers
* Poor report maintainability

Report Studio eliminates the need for custom development in most reporting scenarios.

---

# 3. Product Vision

Enable users to create enterprise-grade reports without writing code.

The system should allow users to:

* Design report layouts using Excel
* Connect layouts to Odoo data
* Generate reports dynamically
* Reuse templates
* Share templates across organizations

---

# 4. Goals

## Business Goals

* Reduce custom report development effort
* Create reusable reporting framework
* Generate recurring SaaS revenue
* Reduce project implementation cost

## User Goals

* Build reports independently
* Use familiar Excel interface
* Maintain report templates internally
* Generate reports instantly

---

# 5. Target Users

## Primary Users

* Odoo Administrators
* Functional Consultants
* Business Analysts
* Operations Managers

## Secondary Users

* Accountants
* Inventory Managers
* Manufacturing Managers
* Sales Managers

---

# 6. Core Concepts

## Template

An uploaded Excel file that defines report structure.

Example:

```text
Stock Movement Report.xlsx
```

---

## Data Source

An Odoo model used to populate data.

Examples:

```python
stock.move
sale.order
purchase.order
account.move
mrp.production
crm.lead
```

---

## Mapping

Connection between Excel cells and Odoo fields.

Example:

```text
A1 → company_id.name

B5 → product_id.name

C5 → quantity
```

---

## Repeat Block

A section that repeats automatically for each record.

Example:

```text
Product
Quantity
Date
```

Generates:

```text
Product A
10
01/01/2026

Product B
20
02/01/2026
```

---

# 7. MVP Scope

## Included Features

### Template Upload

Users can:

* Upload XLSX templates
* Update templates
* Archive templates

---

### Data Source Selection

Users can select:

* Any Odoo model
* Related fields
* Nested relations

Examples:

```python
partner_id.name
product_id.categ_id.name
warehouse_id.name
```

---

### Cell Mapping

Users can:

* Select Excel cells
* Map Odoo fields
* Configure data type

Supported Types:

* Text
* Number
* Currency
* Date
* Datetime
* Boolean

---

### Repeat Block Engine

Users can:

* Define repeating rows
* Generate unlimited records
* Preserve formatting

---

### Filter Builder

Users can configure report filters.

Examples:

```text
Date From
Date To
Warehouse
Product
Customer
Salesperson
```

---

### Report Generation

Users can:

* Preview report
* Download XLSX
* Generate on demand

---

# 8. Future Scope

## Phase 2

### Formula Support

Preserve existing Excel formulas.

Example:

```excel
=SUM(B10:B500)
```

---

### Multiple Sheets

Support:

```text
Summary
Details
Analytics
```

---

### Charts

Generate:

* Bar Charts
* Line Charts
* Pie Charts

---

### Conditional Formatting

Examples:

```text
Stock < Reorder Quantity
```

Highlight rows automatically.

---

### Pivot Blocks

Allow grouped reports without Excel Pivot Tables.

---

### Scheduled Reports

Generate automatically:

* Daily
* Weekly
* Monthly

Send through:

* Email
* Odoo Inbox

---

### Report Marketplace

Organizations can share templates internally.

---

# 9. Non-Functional Requirements

## Performance

Report generation:

* <5 seconds for 5,000 records
* <20 seconds for 50,000 records

---

## Scalability

Support:

* Multi-company
* Multi-user
* Large datasets

---

## Security

Access controlled by Odoo ACL.

Users can only access records they already have permission to view.

---

## Compatibility

Supported Versions:

* Odoo 18
* Odoo 19
* Future versions

---

# 10. Technical Architecture

## Module Structure

```text
Report-Stucio
report_studio
  ├── models
  ├── wizard
  ├── security
  ├── views
  ├── services
  ├── engine
  ├── templates
  └── tests
```

---

## Main Models

### report.studio.template

```python
name
description
model_id
template_file
active
company_id
```

---

### report.studio.mapping

```python
template_id
sheet_name
cell_reference
field_path
data_type
```

---

### report.studio.repeat.block

```python
template_id
sheet_name
start_row
end_row
source_model
```

---

### report.studio.filter

```python
template_id
field_name
field_type
required
```

---

# 11. Technology Stack

## Backend

```python
Odoo Framework
Python
OpenPyXL
```

---

## Frontend

```javascript
OWL
Odoo Web Client
```

---

## Storage

```text
ir.attachment
PostgreSQL
```

---

# 12. Estimated Development Effort

## MVP

| Component           | Estimated Time |
| ------------------- | -------------- |
| Architecture        | 5 Days         |
| Template Engine     | 10 Days        |
| Mapping Engine      | 10 Days        |
| Repeat Block Engine | 15 Days        |
| Report Wizard       | 7 Days         |
| UI Development      | 10 Days        |
| Testing             | 10 Days        |
| Documentation       | 3 Days         |

### Total

Approximately:

8–12 Weeks

For One Experienced Odoo Developer

---

# 13. Team Estimate

## Trinity Team

2 Odoo Developers

Expected Duration:

6–8 Weeks

---

# 14. Success Metrics

* 80% reduction in custom report requests
* Report creation under 15 minutes
* No developer involvement for standard reports
* Support at least 10 report categories from a single engine

---

# 15. Long-Term Vision

Report Studio becomes the reporting layer for Odoo.

Instead of building individual report modules, organizations build reusable report templates that can be shared, versioned, and generated dynamically across all business applications.
