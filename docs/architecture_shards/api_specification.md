# MassBalance Pro - API Specification Architecture Shard

## Overview
This architecture shard defines the API specification for the MassBalance Pro application. It covers both the Supabase auto-generated API for standard CRUD operations and custom REST API endpoints for complex business logic.

## API Architecture Approach
Our architecture uses a hybrid approach:
- **Supabase Auto-Generated API**: For all standard CRUD (Create, Read, Update, Delete) operations, we use the Supabase JS client library for speed and simplicity.
- **Custom REST API (Next.js)**: For complex business logic, we create our own secure API endpoints within Next.js API routes.

## Supabase Auto-Generated API

### Usage Guidelines
- Use the Supabase JavaScript client library for direct database operations
- Suitable for simple CRUD operations on individual records
- Leverages Row Level Security for data isolation
- Provides real-time capabilities for subscribed data changes

### Common Operations
1. **SELECT**: Retrieve records from database tables
2. **INSERT**: Create new records in database tables
3. **UPDATE**: Modify existing records in database tables
4. **DELETE**: Remove records from database tables

### Implementation Examples
```javascript
// Example: Fetching products for the authenticated user
const { data, error } = await supabase
  .from('products')
  .select('*')
  .eq('account_id', userAccountId);

// Example: Creating a new transaction
const { data, error } = await supabase
  .from('transactions')
  .insert([
    {
      account_id: userAccountId,
      product_id: productId,
      lot_id: lotId,
      transaction_type: 'input',
      transaction_date: transactionDate,
      quantity: quantity,
      source_destination: sourceDestination
    }
  ]);
```

## Custom REST API Endpoints

### Endpoint Design Principles
- Use RESTful conventions for endpoint design
- Implement proper HTTP status codes
- Return consistent JSON response formats
- Include proper error handling and validation
- Secure endpoints with authentication checks

### API Base URL
All custom API endpoints are accessible under the `/api` path in the Next.js application.

### Defined Endpoints

#### Generate and Download Audit Report
- **Endpoint**: `POST /api/reports/generate`
- **Description**: Creates a mass-balance audit report as a CSV file for a given date range
- **Request Body**:
  ```json
  {
    "dateRangeStart": "2023-01-01",
    "dateRangeEnd": "2023-12-31"
  }
  ```
- **Response**: CSV file download

#### Get Fraud Plan Support Summaries
- **Endpoint**: `GET /api/summaries/fraud-plan`
- **Description**: Retrieves key data summaries to help a user create their fraud prevention plan
- **Response**:
  ```json
  {
    "suppliers": [
      {
        "name": "Supplier Name",
        "totalVolumeReceived": 1000,
        "lastTransactionDate": "2023-12-01"
      }
    ]
  }
  ```

### Implementation Guidelines

#### Next.js API Routes
- Create API routes in the `pages/api` directory
- Implement proper error handling with try/catch blocks
- Use Supabase admin client for server-side database operations
- Validate request parameters and body data
- Implement authentication checks for protected endpoints

#### Security Considerations
- Never expose Supabase service role key to client-side code
- Validate all input parameters to prevent injection attacks
- Implement rate limiting for API endpoints
- Use HTTPS for all API communications
- Log API requests for monitoring and debugging

#### Error Handling
- Return appropriate HTTP status codes (200, 400, 401, 403, 500, etc.)
- Include error messages in JSON response format
- Log errors for debugging and monitoring
- Implement retry logic for transient failures

## Data Flow Patterns

### Direct-to-Database Pattern
For simple operations, the frontend makes direct calls to Supabase:
```
Frontend Application -> Supabase JS Client -> Supabase Database
```

### Custom API Pattern
For complex operations, the frontend calls our custom API:
```
Frontend Application -> Custom API (Next.js) -> Supabase Admin Client -> Supabase Database
```

## Implementation Examples

### Custom API Route Implementation
```javascript
// pages/api/reports/generate.js
import { supabase } from '../../lib/supabaseClient';

export default async function handler(req, res) {
  if (req.method !== 'POST') {
    return res.status(405).json({ message: 'Method not allowed' });
  }

  try {
    const { dateRangeStart, dateRangeEnd } = req.body;
    
    // Validate input
    if (!dateRangeStart || !dateRangeEnd) {
      return res.status(400).json({ message: 'Missing required parameters' });
    }

    // Fetch data from Supabase
    const { data, error } = await supabase
      .from('transactions')
      .select('*')
      .gte('transaction_date', dateRangeStart)
      .lte('transaction_date', dateRangeEnd);

    if (error) {
      throw error;
    }

    // Process data and generate CSV
    const csv = generateCSV(data);
    
    // Return CSV file
    res.setHeader('Content-Type', 'text/csv');
    res.setHeader('Content-Disposition', 'attachment; filename=report.csv');
    res.status(200).send(csv);
  } catch (error) {
    console.error('Error generating report:', error);
    res.status(500).json({ message: 'Internal server error' });
  }
}
```

## Related User Stories
This architecture shard supports the following user stories from the sharded backlog:

### Epic 2: Core Mass-Balance & Traceability Engine
- **Story 2.4.1: Implement Running Balance Calculation** - May use custom API for complex calculations
- **Story 2.5.3: Implement CSV Parsing and Validation** - May use custom API for complex parsing

### Epic 3: Audit Reporting & User Support
- **Story 3.1.1: Create Reports Page** - Supported by custom API endpoints
- **Story 3.2.1: Implement Report Data Fetching** - Supported by custom API endpoints
- **Story 3.2.2: Format Report Data as CSV** - Supported by custom API endpoints
- **Story 3.2.3: Implement CSV Download Functionality** - Supported by custom API endpoints
- **Story 3.3.2: Implement Supplier Summary Data Collection** - Supported by custom API endpoints
- **Story 3.3.3: Display Supplier Summary Data** - Supported by custom API endpoints
- **Story 3.3.4: Implement Supplier Summary Export** - Supported by custom API endpoints

## References
- Main Architecture Document: `docs/architecture.md`
- Sharded Backlog: `docs/sharded_backlog.md`
- Supabase Integration Architecture Shard: `docs/architecture_shards/supabase_integration.md`
- Data Models Architecture Shard: `docs/architecture_shards/data_models.md`