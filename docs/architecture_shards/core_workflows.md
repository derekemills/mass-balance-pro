# MassBalance Pro - Core Workflows Architecture Shard

## Overview
This architecture shard covers the core business workflows for the MassBalance Pro application, including adding new transactions and generating audit reports. These workflows represent the primary value proposition of the application and are critical for meeting USDA/NOP mass balance audit requirements.

## Workflow 1: Adding a New Transaction

### Workflow Description
This workflow enables users to record new input or output transactions for their organic products, maintaining an accurate audit trail for USDA/NOP compliance.

### Participants
- **User**: The organic operation user adding a transaction
- **Frontend Application**: The MassBalance Pro web application
- **Supabase Auth**: Authentication service for validating user credentials
- **Supabase Database**: Database for storing transaction data

### Workflow Steps
1. User navigates to the transaction entry form
2. User fills in transaction details:
   - Product selection
   - Lot number
   - Transaction date
   - Quantity (input or output)
   - Source/destination information
3. User submits the form
4. Frontend Application sends request with user's auth token (JWT)
5. Supabase Auth validates the token
6. Frontend Application attempts to insert new transaction data
7. Supabase Database checks Row Level Security policy and inserts data
8. Frontend Application updates UI with new transaction and success message

### Implementation Considerations
- **Form Validation**: Validate all required fields before submission
- **Data Validation**: Ensure lot numbers follow consistent format and quantities are positive
- **Error Handling**: Handle database errors gracefully and provide user feedback
- **Real-time Updates**: Update UI immediately after successful submission
- **Audit Trail**: Ensure all transaction data is stored for compliance purposes

### Security Considerations
- **Authentication**: Ensure only authenticated users can add transactions
- **Authorization**: Ensure users can only add transactions to their own account
- **Data Integrity**: Validate data before storing in database
- **Input Sanitization**: Sanitize user input to prevent injection attacks

## Workflow 2: Generating an Audit Report

### Workflow Description
This workflow enables users to generate mass-balance audit reports as CSV files for a given date range, supporting USDA/NOP compliance requirements.

### Participants
- **User**: The organic operation user generating a report
- **Frontend Application**: The MassBalance Pro web application
- **Custom API (Next.js)**: Custom API endpoints for complex business logic
- **Supabase Database**: Database for retrieving transaction data

### Workflow Steps
1. User navigates to the reports page
2. User selects date range for the report
3. User clicks "Generate Report"
4. Frontend Application sends POST request to `/api/reports/generate` with date range
5. Custom API securely queries transactions within date range from Supabase Database
6. Supabase Database returns transaction data
7. Custom API processes data and formats into CSV
8. Custom API returns CSV file in response
9. Frontend Application triggers browser download of the CSV file

### Implementation Considerations
- **Date Range Validation**: Validate selected date range
- **Data Filtering**: Filter data by user account through Row Level Security
- **Performance**: Optimize database queries for large datasets
- **File Formatting**: Ensure CSV format meets audit requirements
- **User Feedback**: Show loading indicators during report generation

### Security Considerations
- **Authentication**: Ensure only authenticated users can generate reports
- **Authorization**: Ensure users can only access their own data
- **Data Protection**: Protect sensitive data in generated reports
- **Rate Limiting**: Implement rate limiting for report generation

## Workflow 3: CSV Data Import

### Workflow Description
This workflow enables users to import existing transaction data from CSV files, reducing manual data entry for onboarding.

### Participants
- **User**: The organic operation user importing data
- **Frontend Application**: The MassBalance Pro web application
- **Custom API (Next.js)**: Custom API endpoints for CSV processing
- **Supabase Database**: Database for storing imported transaction data

### Workflow Steps
1. User navigates to the CSV import page
2. User downloads CSV template
3. User fills out CSV template with their data
4. User uploads completed CSV file
5. Frontend Application sends file to custom API endpoint
6. Custom API parses and validates CSV data
7. Custom API imports valid rows into Supabase Database
8. Custom API returns success/error counts
9. Frontend Application displays import results to user

### Implementation Considerations
- **File Validation**: Validate uploaded file format and size
- **Data Validation**: Validate CSV data against required schema
- **Error Handling**: Identify and report invalid rows with clear error messages
- **Batch Processing**: Process large files in batches to avoid timeouts
- **Progress Tracking**: Show import progress to user

### Security Considerations
- **Authentication**: Ensure only authenticated users can import data
- **Authorization**: Ensure users can only import data to their own account
- **Data Sanitization**: Sanitize imported data to prevent injection attacks
- **File Type Validation**: Validate file type to prevent malicious uploads

## Related User Stories
This architecture shard supports the following user stories from the sharded backlog:

### Epic 2: Core Mass-Balance & Traceability Engine
- **Story 2.2.1: Create Transaction Form** - Supported by Adding New Transaction workflow
- **Story 2.2.2: Implement Transaction Submission** - Supported by Adding New Transaction workflow
- **Story 2.2.3: Validate Transaction Data** - Supported by Adding New Transaction workflow
- **Story 2.5.3: Implement CSV Parsing and Validation** - Supported by CSV Data Import workflow
- **Story 2.5.4: Implement CSV Data Import** - Supported by CSV Data Import workflow

### Epic 3: Audit Reporting & User Support
- **Story 3.2.1: Implement Report Data Fetching** - Supported by Generating an Audit Report workflow
- **Story 3.2.2: Format Report Data as CSV** - Supported by Generating an Audit Report workflow
- **Story 3.2.3: Implement CSV Download Functionality** - Supported by Generating an Audit Report workflow

## References
- Main Architecture Document: `docs/architecture.md`
- Sharded Backlog: `docs/sharded_backlog.md`
- Supabase Integration Architecture Shard: `docs/architecture_shards/supabase_integration.md`
- API Specification Architecture Shard: `docs/architecture_shards/api_specification.md`