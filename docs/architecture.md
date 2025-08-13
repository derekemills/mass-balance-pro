# MassBalance Pro - ARCHIVED Fullstack Architecture Document

## ⚠️ ARCHIVED DOCUMENT ⚠️

**This document has been archived and replaced with sharded architecture documents.**

Please refer to the [Architecture Shards](architecture_shards/README.md) directory for the current architecture documentation, which has been broken down into smaller, more focused documents that align with the user stories and technical areas.

## Why Sharding?

To improve efficiency and reduce cognitive load, the architecture documentation has been sharded into smaller, focused documents. This allows developers to load only the relevant architecture information for the user story they're implementing, rather than the entire monolithic document.

## Accessing Shards

The sharded architecture documents are organized by technical area and release:

- **Release 1 Shards**: Project Setup & Infrastructure, Supabase Integration, Vercel Deployment
- **Release 2 Shards**: Authentication System, User Management, UI Components
- **Release 3 Shards**: Data Models, API Specification, Core Workflows
- **Release 4 Shards**: Testing Strategy, Error Handling, Security

For a complete list of shards and their relationships, see [Architecture Shards README](architecture_shards/README.md).

## Original Document Content

The content below is the original architecture document that has now been sharded into the more manageable documents referenced above.

---

MassBalance Pro Fullstack Architecture Document

1. Introduction

This document outlines the complete fullstack architecture for MassBalance Pro, including backend systems, frontend implementation, and their integration. It serves as the single source of truth for AI-driven development, ensuring consistency across the entire technology stack. This unified approach combines what would traditionally be separate backend and frontend architecture documents, streamlining the development process.

Starter Template or Existing Project

Given our confirmed technology stack of Next.js, the most direct and reliable starting point is to use the official create-next-app starter template. This will provide a clean, correctly configured foundation for our project, aligned with best practices.

Change Log

Date	Version	Description	Author
2025-08-11	1.0	Initial draft of the architecture document.	Winston (Architect)

2. High Level Architecture

Technical Summary

The MassBalance Pro application will be built using a 

serverless architecture to align with the project's goals of low operational cost and high reliability. The system consists of a 

Next.js frontend and API layer hosted on Vercel, which interacts with a Supabase backend for database (Postgres), authentication, and real-time capabilities . This stack, managed within a 

monorepo, is designed for rapid development, robust security via Supabase's Row Level Security, and scalability for a solo founder.

High Level Overview

    Repository Structure: A Monorepo will be used to manage the Next.js application and any shared packages, simplifying dependency management and code sharing.

    Service Architecture: We will leverage a Backend as a Service (BaaS) model with Supabase providing the core backend functionality . The application logic will live in the Next.js application, both on the client-side and within serverless API routes.

    Data Flow: The user's browser interacts with the Next.js frontend hosted on Vercel. The frontend makes secure calls directly to Supabase for data and authentication, or to our own Next.js API routes for more complex operations.

High Level Project Diagram

Code snippet

graph TD
    A[User's Browser] --> B[Next.js Frontend on Vercel];
    B --> C[Next.js API Routes on Vercel];
    B --> D[Supabase (Auth & Realtime)];
    C --> E[Supabase (Database - Postgres)];
    D --> E;
    subgraph "External Services"
        F[n8n for Automation]
    end
    E --> F;

Architectural and Design Patterns

    Serverless Architecture: Using Vercel and Supabase allows us to build a robust application without managing traditional servers.

    Backend as a Service (BaaS): Abstracting the database and authentication to Supabase dramatically accelerates development and provides enterprise-grade security .

Component-Based UI: Using Next.js (React) with the DaisyUI component library enables rapid, consistent, and maintainable UI development.

    Wrapper Component Pattern: We will wrap third-party UI components in our own internal components to provide long-term flexibility.

    Data Model for Extensibility: Including a user_roles table from the start provides a foundation for future cross-organizational features without requiring a major database redesign.

3. Tech Stack

This table is the definitive source of truth that will guide all development work.
Category	Technology	Version	Purpose	Rationale
Frontend Language	TypeScript	latest stable	Primary language for frontend code	Provides type safety and scalability.
Frontend Framework	Next.js	latest stable	React framework for UI and API routes	A modern, high-performance choice.
UI Component Library	DaisyUI	latest stable	Pre-built components for Tailwind CSS	Massively accelerates UI development.
State Management	React Context/Hooks	(built-in)	Manages application state	Sufficient for MVP needs.
Backend Language	TypeScript	latest stable	Primary language for API routes	Consistent with the frontend.
Backend Framework	Next.js API Routes	(built-in)	For custom server-side logic	Integrated into our frontend framework.
API Style	REST / RPC	(built-in)	Communication with backend	Provided by Next.js and Supabase.
Database	PostgreSQL	latest stable	Primary data store	Robust and scalable SQL database via Supabase.
Authentication	Supabase Auth	latest stable	User sign-up, login, and management	Secure authentication solution out of the box.
Frontend Testing	Jest / RTL	latest stable	Unit & Integration tests for UI	Industry standard for React.
Backend Testing	Jest	latest stable	Unit & Integration tests for API routes	Consistent with frontend tooling.
CI/CD	Vercel	(integrated)	Continuous integration & deployment	Native integration with Next.js.
Monitoring	Vercel Analytics	(built-in)	Basic usage and performance	Sufficient for the MVP at no extra cost.
Logging	Vercel / Supabase Logs	(built-in)	Capturing application logs	Integrated into our core platforms.
CSS Framework	Tailwind CSS	latest stable	Utility-first CSS framework	Enables rapid and consistent styling.

4. Data Models

This section defines the core entities of the application.

Foundational Models

    Account (Organization): Represents a single customer entity (a farm, processor, etc.).

    User: Handles authentication, linked to Supabase Auth.

    Profile: Stores personal information about a user (display name, avatar url).

    UserRole: Connects Users to Accounts and defines their permissions.

Business Models

    Supplier: Stores information about certified organic suppliers.

    Product: Defines the types of organic goods a user is tracking.

    Lot: Groups transactions related to a specific batch of a product for traceability.

    Transaction: The core record representing a single input or output for a specific product lot.

    Report: Stores a record of a previously generated audit report for the "Report History" feature.

5. API Specification

Our architecture uses a hybrid approach:

    Supabase Auto-Generated API: For all standard CRUD (Create, Read, Update, Delete) operations, we will use the Supabase JS client library for speed and simplicity.

    Custom REST API (Next.js): For complex business logic, we will create our own secure API endpoints.

YAML

openapi: 3.0.0
info:
  title: MassBalance Pro Custom API
  version: 1.0.0
servers:
  - url: /api
paths:
  /reports/generate:
    post:
      summary: Generate and Download Audit Report
      description: Creates a mass-balance audit report as a CSV file for a given date range.
  /summaries/fraud-plan:
    get:
      summary: Get Fraud Plan Support Summaries
      description: Retrieves key data summaries to help a user create their fraud prevention plan.

6. Components

This diagram shows the high-level logical components and their interactions.
Code snippet

graph TD
    subgraph "Our System Boundary"
        subgraph "Vercel Platform"
            subgraph "Frontend Application"
                direction LR
                AA[UI / View Components]
                AB[State Management]
                AC[API Client Service]
            end
            B[Custom API]
        end

        subgraph "Railway Platform"
            E[Automation Engine (n8n)]
        end
    end

    subgraph "External Platforms"
        C[Supabase Auth Platform]
        D[Supabase Database Platform]
    end

    F[User] -- HTTPS/Browser --> AA;
    AA -- Interacts with --> AB;
    AB -- Uses --> AC;
    AC -- REST API Call --> B;
    AC -- Supabase JS Client --> C;
    AC -- Supabase JS Client --> D;
    B -- SQL via Supabase Admin --> D;
    D -- Webhook/Query --> E;

7. External APIs

    USDA Organic Integrity Database API: To programmatically verify the certification status of suppliers. Access is contingent on a successful application for an API key.

    Transactional Email Service: To send critical application emails, such as compliance alerts. We will prioritize using Supabase's integrated email functionality.

    Help Desk / Chatbot Service: To provide in-app customer support. The specific service is to be determined.

8. Core Workflows

Workflow 1: Adding a New Transaction

This flow uses the direct-to-database pattern via the Supabase client for simple, secure data entry.
Code snippet

sequenceDiagram
    participant User
    participant FrontendApp as Frontend Application
    participant SupabaseAuth as Supabase Auth
    participant SupabaseDB as Supabase Database

    User->>+FrontendApp: Fills and submits "Add Transaction" form
    FrontendApp->>+SupabaseAuth: Sends request with user's auth token (JWT)
    SupabaseAuth-->>-FrontendApp: Validates token
    FrontendApp->>+SupabaseDB: Attempts to insert new transaction data
    SupabaseDB-->>-FrontendApp: Checks Row Level Security policy & inserts data
    FrontendApp-->>-User: Updates UI with new transaction & success message

Workflow 2: Generating an Audit Report

This flow uses our Custom API for complex, secure business logic that shouldn't live on the client.
Code snippet

sequenceDiagram
    participant User
    participant FrontendApp as Frontend Application
    participant CustomAPI as Custom API (Next.js)
    participant SupabaseDB as Supabase Database

    User->>+FrontendApp: Selects date range and clicks "Generate Report"
    FrontendApp->>+CustomAPI: POST /api/reports/generate with date range
    CustomAPI->>+SupabaseDB: Securely queries transactions within date range
    SupabaseDB-->>-CustomAPI: Return transaction data
    CustomAPI->>CustomAPI: Process data and format into CSV
    CustomAPI-->>-FrontendApp: Return CSV file in response
    FrontendApp-->>User: Triggers browser download of the CSV file

9. Database Schema

This is the SQL DDL for creating the core tables in our PostgreSQL database.
SQL

-- 1. Accounts (Organizations)
CREATE TABLE accounts (
  id uuid PRIMARY KEY DEFAULT uuid_generate_v4(),
  name text NOT NULL
);

-- 2. User Profiles (extends Supabase auth.users)
CREATE TABLE profiles (
  id uuid PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  display_name text
);

-- 3. User Roles (join table for multi-tenancy)
CREATE TABLE user_roles (
  user_id uuid NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  account_id uuid NOT NULL REFERENCES accounts(id) ON DELETE CASCADE,
  role text NOT NULL DEFAULT 'member',
  PRIMARY KEY (user_id, account_id)
);

-- etc... (Includes all tables as defined previously)

10. Source Tree

This monorepo structure organizes our applications, shared packages, and automation workflows.
Plaintext

mass-balance-pro/
├── apps/
│   └── web/                      # The main Next.js application
├── packages/
│   ├── ui/                       # Shared UI components (our MbpButton, etc.)
│   ├── config/                   # Shared configurations (ESLint, TypeScript)
│   └── db/                       # Database schema and migrations
├── automation/
│   └── n8n/                      # Version-controlled n8n workflow JSON files
├── docs/                         # All project documentation
├── package.json
└── turbo.json

11. Infrastructure and Deployment

We will use a modern CI/CD model powered by Vercel and GitHub. Pull requests will generate Preview Deployments, and merges to the main branch will trigger Production Deployments. Rollbacks will be handled via Vercel's one-click feature.

12. Error Handling Strategy

Our strategy is centered on a central error handling middleware in our Next.js API. All errors will be caught and logged in a structured JSON format, and users will only be shown generic, helpful error messages with a unique request ID for support.

13. Coding Standards

Our standards are designed to be minimal and enforceable, focusing on project-specific rules to guide the AI Developer Agent. This includes a strict "server-side first" policy for business logic and the use of automated formatters (Prettier) and linters (ESLint) enforced by pre-commit hooks.

14. Test Strategy

Our MVP strategy focuses on a broad base of unit tests and targeted integration tests, enforced by a CI/CD pipeline that checks for 80% code coverage before a pull request can be merged. A manual end-to-end test script will be used to validate critical user flows before deployment.

15. Security

The architecture is centered on Supabase's Row Level Security (RLS) to ensure strict data isolation between customer accounts. All secrets will be managed via environment variables, and we will use Dependabot to monitor for package vulnerabilities.

16. Checklist Results Report

    Overall Architecture Readiness: High.

    Final Decision: READY FOR DEVELOPMENT.