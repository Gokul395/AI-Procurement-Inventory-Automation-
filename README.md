# AI-Powered Procurement & Inventory Management Automation

An AI-powered procurement automation project that streamlines Purchase Order (PO) and Goods Received Note (GRN) processing using n8n, OpenAI, OCR, JavaScript and Google Sheets.

## Project Overview

This project demonstrates an integrated AI-powered procurement and inventory management solution built using three n8n automation workflows. It automates purchase order extraction, goods received note processing and low-stock monitoring. The system uses OCR, AI-based data extraction, JavaScript validation and Google Sheets integration to streamline procurement operations, improve data consistency and maintain inventory visibility.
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

- Automated purchase order PDF data extraction.
- PO line-item and supplier information processing.
- Purchase order quantity and financial validation.
- Automated procurement register updates.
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

Automates purchase order PDF processing using OCR, OpenAI and n8n.

- Accepts PO PDF documents through an upload form.
- Extracts supplier details, PO information and line items using OCR and AI.
- Structures extracted procurement data using JavaScript.
- Checks existing PO records to identify duplicate submissions.
- Validates line amounts, subtotal and grand total calculations.
- Assigns PASS or REVIEW status based on validation results.
- Separately processes PO header information and line items.
- Stores purchase order data in Google Sheets.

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
- Purchase order line-item amount validation (quantity × unit rate).
- Subtotal, GST and grand total reconciliation.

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

## Testing and Results

### 1. Purchase Order Extraction and Validation Test

Tested using a synthetic purchase order: `GAM/PO/26-27/0028`.

- Successfully extracted supplier information and four purchase order line items.
- All four line-item amount calculations passed.
- Calculated subtotal matched the extracted subtotal of ₹51,951.70.
- GST reconciliation passed at ₹9,351.31.
- Grand total validation passed at ₹61,303.01.
- Successfully stored the purchase order in `PO_Register`.
- Successfully stored all four line items in `PO_Line_Items`.
- Overall validation result: **PASS**.

### 2. Goods Receipt Note (GRN) Extraction and Validation Test

Tested using synthetic GRN records across three purchase orders.

- Successfully processed three GRNs containing seven line-item records.
- Extracted GRN, supplier, purchase order and item information.
- Validated ordered quantities against received quantities.
- Tracked previous and current receipts separately.
- Calculated cumulative received and pending quantities.
- Supported partial receipt scenarios.
- Recorded accepted quantities separately from physical received quantities.
- Successfully populated `GRN_Register` and `GRN_Line_Items`.
- All seven line-item validation statuses passed.
- Delivery performance tracking was marked as `NOT TRACKED`.

**Overall observed validation result: PASS.**

### 3. Automated Low Stock Alert Test

Tested using the synthetic inventory dataset containing 60 inventory records.

- Retrieved 60 inventory records from Google Sheets.
- Compared `Available_Stock` against `Reorder_Level`.
- Identified a low-stock item when available stock was less than or equal to its reorder level.
- Tested using item `G26-0023` (SS316 HEX NUT M12).
- Available stock: 2 units.
- Reorder level: 3 units.
- Successfully filtered the qualifying inventory record.
- Aggregated the low-stock item details.
- Successfully generated and sent an automated Gmail notification.
- Verified that the received email contained the correct item code, description, available stock and reorder level.

**Overall test result: PASS.**

### 3. Inventory Monitoring and Low Stock Alerts
Testing of inventory balance calculations, reorder-level monitoring and automated low-stock notifications.

Detailed test cases and results will be documented for each workflow using synthetic procurement data.
