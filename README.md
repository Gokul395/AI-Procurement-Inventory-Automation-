# AI-Powered Procurement & Inventory Management Automation

An AI-powered procurement automation project that streamlines Purchase Order (PO) and Goods Received Note (GRN) processing using n8n, OpenAI, OCR, JavaScript and Google Sheets.

## Project Overview

This project demonstrates how AI and workflow automation can simplify procurement document processing, improve data validation and maintain accurate inventory records in a manufacturing environment.

The workflow extracts structured information from GRN documents, validates it against purchase order records, detects discrepancies and automatically updates procurement and inventory registers.
## Business Problem

Traditional procurement and goods receipt processes often involve manual document handling, data entry and verification. This can lead to duplicate records, quantity discrepancies, delayed inventory updates and limited visibility of outstanding purchase orders.

## Project Objectives

- Automate PO and GRN document data extraction using OCR and AI.
- Validate supplier details and received quantities against purchase orders.
- Detect duplicate GRNs and quantity discrepancies.
- Track physical receipts, accepted quantities and pending quantities.
- Automatically update inventory records using accepted quantities.
- Improve procurement data accuracy and inventory visibility.
## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and integration |
| OCR.space | Extracting text from GRN PDF documents |
| OpenAI | AI-powered document data extraction |
| JavaScript | Data validation and quantity calculations |
| Google Sheets | Procurement and inventory data management |

## Key Features

- Automated GRN document processing.
- AI-based structured data extraction.
- Duplicate GRN detection.
- Supplier and PO quantity validation.
- Physical receipt and accepted quantity tracking.
- Automated inventory updates.
- Outstanding purchase quantity calculations.

## Workflow Architecture

The project consists of three n8n automation workflows:

### 1. AI Purchase Order Extraction
- Accepts purchase order PDF documents.
- Extracts supplier details, PO information and line items using OCR and AI.
- Structures and records extracted procurement data in Google Sheets.

### 2. AI GRN Extraction
- Accepts GRN PDF documents through an n8n form.
- Extracts document details and receipt quantities using OCR and AI.
- Detects duplicate GRNs and validates supplier and quantity information against purchase orders.
- Updates GRN registers and inventory records using accepted quantities.

### 3. Automated Low Stock Alert
- Monitors inventory balances against predefined reorder levels.
- Identifies materials requiring replenishment.
- Triggers automated low-stock notifications to support timely purchasing decisions.

## Key Validation Controls

- Duplicate document detection.
- Supplier and purchase order matching.
- Ordered versus received quantity validation.
- Accepted quantity versus physical receipt validation.
- Cumulative receipt and outstanding quantity calculations.
- Inventory reorder-level monitoring.

## System Architecture

```mermaid

flowchart TD
    subgraph PO["Workflow 1: AI Purchase Order Extraction"]
        A[Purchase Order PDF] --> B[OCR and AI Extraction]
        B --> C[PO Register]
    end

    subgraph GRN["Workflow 2: AI GRN Extraction"]
        D[GRN PDF] --> E[OCR and AI Extraction]
        E --> F[Duplicate Detection and Validation]
        F --> G[GRN Registers]
    end

    subgraph INV["Workflow 3: Automated Low Stock Alert"]
        H[Inventory Master] --> I[Stock Level Monitoring]
        I --> J[Low Stock Alert]
    end

    C -.-> F
    G -.-> H

```

## Dataset and Data Structure

The project uses a synthetic manufacturing procurement dataset designed to demonstrate end-to-end procurement and inventory automation.

The dataset includes:

- Purchase Order Register
- Purchase Order Line Items
- Goods Received Note Register
- GRN Line Items
- Supplier Master
- Inventory Master

### Key Inventory Metrics

- Opening Stock
- Total Purchase Order Quantity
- Accepted Received Quantity
- Issued Quantity
- Available Stock
- Outstanding Purchase Quantity
- Reorder Level
- Stock Status
- Inventory Value

**Note:** All demonstration transactions and supplier records are synthetic and are not actual company transaction data.
