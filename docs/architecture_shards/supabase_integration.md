# MassBalance Pro - Supabase Integration Architecture Shard

## Overview
This architecture shard covers the integration of Supabase services into the MassBalance Pro application, including authentication, database connectivity, and backend functionality. Supabase serves as our Backend as a Service (BaaS) platform, providing enterprise-grade security and rapid development capabilities.

## Tech Stack Components
- **Backend Platform**: Supabase (latest stable)
- **Database**: PostgreSQL (via Supabase)
- **Authentication**: Supabase Auth (latest stable)
- **Real-time Capabilities**: Supabase Realtime
- **Storage**: Supabase Storage (if needed for future features)

## Service Architecture
We leverage a Backend as a Service (BaaS) model with Supabase providing the core backend functionality. The application logic lives in the Next.js application, both on the client-side and within serverless API routes.

### Supabase Services Used
1. **Authentication Service**: For user sign-up, login, and session management
2. **Database Service**: PostgreSQL database with Row Level Security (RLS)
3. **Realtime Service**: For real-time data updates (if needed)
4. **Storage Service**: For file storage (if needed for future features)

## Authentication Integration

### Supabase Auth Setup
- Configure Supabase Auth for email/password authentication
- Enable Row Level Security for multi-tenant data isolation
- Set up session management with JWT tokens
- Configure email templates for user communications

### Authentication Flow
1. User signs up with email and password
2. Supabase creates user account and sends verification email
3. User verifies email and logs in
4. Supabase returns JWT token for session management
5. Client stores token securely (HTTP-only cookies recommended)
6. Token is included in requests to Supabase for authenticated operations

### Integration with Next.js
- Use Supabase JavaScript client library in Next.js application
- Implement authentication context/provider for state management
- Protect routes that require authentication
- Handle token refresh automatically

## Database Integration

### Database Schema
The database schema is defined in the Data Models architecture shard. Key tables include:
- accounts: Organization entities
- users: User authentication (linked to Supabase auth.users)
- profiles: User profile information
- user_roles: User-to-account permissions
- products: Organic products being tracked
- lots: Product batches for traceability
- transactions: Input/output records
- suppliers: Certified organic suppliers
- reports: Generated audit reports

### Row Level Security (RLS)
- RLS policies are enabled on all tables to ensure data isolation
- Users can only access data belonging to their own account
- Policies are defined using Postgres row-level security features
- Security definer functions are used for complex access control logic

### Database Connection
- Use Supabase JavaScript client for direct database access from client
- For complex operations, use Next.js API routes with Supabase admin client
- Connection pooling is handled automatically by Supabase
- Environment variables store connection credentials securely

## Implementation Guidelines

### Supabase Client Configuration
- Initialize Supabase client with project URL and anon key
- Use service role key only in server-side code (Next.js API routes)
- Configure client with appropriate settings for your application

### Error Handling
- Handle Supabase errors appropriately in the UI
- Implement retry logic for transient failures
- Log errors for debugging and monitoring
- Show user-friendly error messages

### Security Best Practices
- Never expose service role key to client-side code
- Use RLS policies to enforce data access controls
- Validate and sanitize all user input
- Use parameterized queries to prevent SQL injection
- Rotate credentials regularly

## Dependencies and Integration

### Core Dependencies
- @supabase/supabase-js: Supabase client library for JavaScript
- Environment variables for Supabase credentials

### Integration Points
- Next.js frontend makes direct calls to Supabase for data and authentication
- Next.js API routes use Supabase admin client for complex operations
- Authentication context provides Supabase client to components
- Database schema migrations are managed through Supabase dashboard or CLI

## Related User Stories
This architecture shard supports the following user stories from the sharded backlog:

### Epic 1: Foundation & User Onboarding
- **Story 1.1.3: Set up Supabase Integration** - Directly supported by this shard
- **Story 1.2.1: Implement Sign Up Page** - Supported by Supabase Auth integration
- **Story 1.2.2: Implement Login Page** - Supported by Supabase Auth integration
- **Story 1.2.3: Implement Authentication State Management** - Supported by Supabase Auth integration
- **Story 1.3.1: Create Invite User Form** - Supported by Supabase Auth invitation system
- **Story 1.3.2: Implement Invitation Email System** - Supported by Supabase Auth email functionality

### Epic 2: Core Mass-Balance & Traceability Engine
- **Story 2.1.1: Create Products Table** - Supported by Supabase database integration
- **Story 2.1.2: Create Transactions Table** - Supported by Supabase database integration
- **Story 2.1.3: Document Database Schema** - Supported by Supabase database schema
- **Story 2.2.1: Create Transaction Form** - Supported by Supabase data access
- **Story 2.2.2: Implement Transaction Submission** - Supported by Supabase data access
- **Story 2.2.3: Validate Transaction Data** - Supported by Supabase data access
- **Story 2.3.1: Create Transactions Ledger Page** - Supported by Supabase data access
- **Story 2.3.2: Implement Ledger Sorting** - Supported by Supabase data access
- **Story 2.4.1: Implement Running Balance Calculation** - Supported by Supabase data access
- **Story 2.4.2: Display Mass Balance Summary on Dashboard** - Supported by Supabase data access
- **Story 2.4.3: Flag Negative Balances** - Supported by Supabase data access
- **Story 2.5.3: Implement CSV Parsing and Validation** - Supported by Supabase data access
- **Story 2.5.4: Implement CSV Data Import** - Supported by Supabase data access

### Epic 3: Audit Reporting & User Support
- **Story 3.1.1: Create Reports Page** - Supported by Supabase data access
- **Story 3.2.1: Implement Report Data Fetching** - Supported by Supabase data access
- **Story 3.3.2: Implement Supplier Summary Data Collection** - Supported by Supabase data access
- **Story 3.3.3: Display Supplier Summary Data** - Supported by Supabase data access

## References
- Main Architecture Document: `docs/architecture.md`
- Sharded Backlog: `docs/sharded_backlog.md`
- Data Models Architecture Shard: `docs/architecture_shards/data_models.md` (to be created)
- API Specification Architecture Shard: `docs/architecture_shards/api_specification.md` (to be created)