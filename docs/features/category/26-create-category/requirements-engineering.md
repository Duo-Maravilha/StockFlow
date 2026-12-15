# US CAT-01 - Create a category

## 1. Context

This document contains documentation about US CAT-01.

## 2. Requirements Engineering

### 2.1. User Story Description

**US CAT-01** - As a Admin, I want to create product categories to associate a category to a product.

### 2.2. Specifications and Clarifications | Acceptance Criteria

* **AC1:** The category name must be unique, not null and 100 max length. 
* **AC2:** On creation the category must be active.
* **AC3:** The date must be stored when creating category for audit and historical.

### 2.3. Found out Dependencies

n/a

### 2.4. Input and Output Data

**Input Data:**

* Typed data:
    * a Name

**Output Data:**

* (In)Success of the operation

### 2.5. System Sequence Diagram (SSD)

![System Sequence Diagram - CAT-01](img/cat01-system-sequence-diagram.svg)

### 2.6 Other Relevant Remarks

* n/a