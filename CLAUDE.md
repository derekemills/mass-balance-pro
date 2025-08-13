# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

MassBalance Pro is a compliance-first SaaS platform that automates USDA/NOP mass balance tracking for small to mid-sized organic farms, processors, and handlers. The platform helps replace manual spreadsheet-based workflows with purpose-built compliance automation.

## Technology Stack

- **Frontend**: Next.js 14+ with TypeScript
- **Backend**: Next.js API Routes + Supabase (PostgreSQL)
- **Authentication**: Supabase Auth
- **UI Framework**: Tailwind CSS + DaisyUI
- **Deployment**: Vercel (frontend) + Supabase (backend)
- **Testing**: Jest + React Testing Library
- **State Management**: React Context/Hooks
- **Repository Structure**: Monorepo

## Development Commands

### Setup & Installation
```bash
npm install          # Install dependencies
npm run dev         # Start development server (http://localhost:3000)
npm run build       # Build production version
npm run start       # Start production server
```

### Quality Assurance
```bash
npm run lint        # Run ESLint
npm run test        # Run Jest tests
npm run test:watch  # Run tests in watch mode
npm test -- --coverage  # Run tests with coverage report
```

### Database Operations
```bash
npx supabase start  # Start local Supabase instance
npx supabase db reset  # Reset local database
npx supabase gen types typescript --local  # Generate TypeScript types
```

## Project Structure

```
mass-balance-pro/
├── apps/
│   └── web/                    # Main Next.js application
│       ├── app/               # Next.js 14 App Router
│       ├── components/        # Reusable React components
│       ├── lib/              # Utility functions and configurations
│       └── types/            # TypeScript type definitions
├── packages/
│   ├── ui/                   # Shared UI components
│   ├── config/               # Shared configurations
│   └── db/                   # Database schema and migrations
├── docs/                     # Project documentation
└── automation/               # n8n workflow configurations
```

## Key Architecture Patterns

### Database Design
- **Multi-tenant**: Row Level Security (RLS) for data isolation
- **Audit Trail**: All transactions tracked with timestamps and user IDs
- **Mass Balance**: Automated reconciliation of inputs vs outputs per lot

### Authentication & Authorization
- Supabase Auth for user management
- Account-based multi-tenancy with user roles
- Row Level Security policies for data access control

### Component Architecture
- Wrapper components for third-party UI libraries
- Server components for data fetching where possible
- Client components only when interactivity is required

## Core Data Models

### Primary Entities
- **accounts**: Customer organizations (farms, processors, handlers)
- **profiles**: User profile information (extends Supabase auth.users)
- **user_roles**: Multi-tenant user permissions
- **products**: Organic products being tracked
- **lots**: Batches of products for traceability
- **transactions**: Input/output records for mass balance

### Business Logic
- Mass balance calculation: `total_inputs - total_outputs = current_inventory`
- Lot traceability: Complete supply chain visibility
- Audit report generation: CSV exports for compliance

## API Patterns

### Supabase Direct Access
Use Supabase client for simple CRUD operations:
```typescript
import { createClient } from '@supabase/supabase-js'
// Direct database operations with RLS protection
```

### Custom API Routes
Use Next.js API routes for complex business logic:
```typescript
// /api/reports/generate - Complex report generation
// /api/summaries/fraud-plan - Aggregated compliance data
```

## Development Guidelines

### Code Style
- Use TypeScript strictly (no `any` types)
- Follow Next.js 14 App Router patterns
- Implement proper error handling with try/catch
- Use server components by default, client components only when needed

### Security Requirements
- Never bypass Row Level Security
- Validate all user inputs
- Use environment variables for secrets
- Implement proper CORS policies

### Testing Strategy
- Unit tests for business logic functions
- Integration tests for API routes
- Component tests for UI interactions
- Aim for 80% code coverage minimum

### Database Operations
- Always use transactions for multi-table operations
- Include audit trails for all data modifications
- Implement soft deletes for compliance records
- Use database functions for complex calculations

## Compliance Features

### Mass Balance Tracking
- Automatic calculation of lot balances
- Real-time alerts for discrepancies
- Traceability back to certified suppliers

### Audit Reporting
- Pre-built USDA/NOP audit templates
- CSV export functionality
- Fraud prevention plan support data

### Data Import/Export
- CSV template for bulk data import
- Structured data validation
- Error reporting for failed imports

## Environment Configuration

### Required Environment Variables
```
NEXT_PUBLIC_SUPABASE_URL=your-supabase-project-url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-supabase-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
```

### Development Setup
1. Install Node.js 18+
2. Create Supabase project
3. Set up Vercel account
4. Configure environment variables
5. Run `npm install && npm run dev`

## MVP Feature Scope

### Release 1: Foundation
- Project scaffolding and deployment
- User authentication and account creation
- Basic dashboard shell
- Team member invitations

### Release 2: Core Engine
- Transaction recording (inputs/outputs)
- Mass balance calculations
- CSV data import functionality
- Transaction ledger views

### Release 3: Reporting & Compliance
- Audit report generation
- Fraud prevention plan support
- In-app help chatbot integration
- Export functionality

## Common Pitfalls to Avoid

- Don't bypass Row Level Security policies
- Don't put business logic in client components
- Don't ignore TypeScript errors
- Don't commit environment variables
- Don't use any external APIs without proper error handling
- Don't implement features outside the defined MVP scope

## Testing Requirements

Before deploying any feature:
1. Verify RLS policies work correctly
2. Test with multiple user accounts/organizations
3. Validate CSV import/export functionality
4. Ensure audit trail completeness
5. Confirm compliance report accuracy