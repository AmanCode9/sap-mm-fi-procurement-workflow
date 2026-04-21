# Development and Documentation of a Vendor-to-Invoice Procurement Workflow in SAP

Capstone project documentation for a simulated SAP procurement cycle covering vendor master setup, purchase order creation, goods receipt, and invoice verification. This project demonstrates how SAP standardizes procurement transactions, improves traceability, and connects Materials Management (MM) with Financial Accounting (FI) in a structured enterprise workflow.

## Project Overview

This repository contains the academic capstone documentation and supporting assets for a vendor-to-invoice procurement workflow in SAP. The work is focused on business process understanding, transaction flow, and MM-FI integration rather than large-scale custom development.

## Problem Statement

In many organizations, procurement activities are handled through fragmented tools, delayed approvals, and disconnected records across departments. This often causes inconsistent vendor data, purchase order mismatches, weak material tracking, and poor visibility into invoice status. This project addresses that issue by documenting a structured SAP-based workflow that connects vendor data, purchasing transactions, goods movement, and invoice verification in one controlled process.

## Solution / Key Features

- Centralized vendor master data for reusable and consistent supplier records
- Structured purchase order creation with material, quantity, plant, delivery, and pricing details
- Goods receipt posting linked to the purchase order for stock confirmation
- Invoice verification against earlier procurement records
- MM-FI integration for end-to-end operational and accounting visibility
- Screenshot-backed process documentation for academic review and validation

## SAP Modules / Tech Stack

| Component | Purpose |
| --- | --- |
| SAP GUI | Business interface used to execute the documented workflow |
| SAP MM | Supports purchasing, goods movement, and procurement document flow |
| SAP FI | Supports invoice-related accounting visibility and control |
| SAP ABAP Context | Helps explain transaction behavior, validation, and enterprise screen logic |
| Master Data | Vendor and material records that form the base layer of the process |

## Process Flow

1. **Vendor Master Setup**  
   Create and maintain supplier information as the starting point for procurement.
2. **Purchase Order Creation**  
   Record material, quantity, pricing, plant, and delivery details in a controlled purchasing document.
3. **Goods Receipt Posting**  
   Confirm material arrival against the purchase order and update stock visibility.
4. **Invoice Verification**  
   Validate invoice details against procurement records before accounting completion.

## Repository Contents

- `docs/sap-procurement-workflow-documentation.pdf` - Final academic project documentation
- `assets/screenshots/` - Placeholder folder for SAP workflow screenshots

## Screenshots

Add screenshots to `assets/screenshots/` using these suggested names:

- `01-vendor-master.png`
- `02-purchase-order.png`
- `03-goods-receipt.png`
- `04-invoice-verification.png`

Once screenshots are available, they can be embedded in this section for review and demonstration.

## Future Improvements

- Extend the workflow to include purchase requisition and payment processing for a fuller procure-to-pay cycle
- Add custom ALV-based reporting for open purchase orders, goods receipts, and invoice status
- Introduce role-based validation and approval controls
- Explore SAP Fiori-style interfaces for improved usability and accessibility
- Add analytics dashboards for vendor performance, spend analysis, and process monitoring

## Author Details

- **Name:** Aman Patra
- **Roll Number:** 2305680
- **Program:** B.Tech in Computer Science Engineering
- **University:** KIIT University
- **Academic Year:** 2025-2026
- **GitHub:** [AmanCode9](https://github.com/AmanCode9)
- **Contact Placeholder:** Add email / LinkedIn if required
