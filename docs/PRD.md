MassBalance Pro Product Requirements Document (PRD)
1. Goals and Background Context
Background Context
MassBalance Pro is a compliance-first SaaS platform designed to automate USDA/NOP mass balance tracking for small to mid-sized farms, processors, and handlers. The primary problem it solves is the high labor cost and risk of non-compliance associated with manual, spreadsheet-based record-keeping. Organic-certified operations face significant challenges in meeting stringent audit requirements, especially with the new Strengthening Organic Enforcement (SOE) rule. Existing tools are often too expensive, too complex, or lack the specific, audit-focused capabilities needed, creating a clear gap in the market for this specialized solution.

Goals
Reduce the labor hours users spend on manual record-keeping by at least 50%.

Increase user confidence and peace of mind by ensuring they are always audit-ready.

Reduce the time required to prepare for an annual audit from weeks to hours.

Capture a significant market share of small to mid-sized organic operations.

Generate predictable recurring revenue through an affordable SaaS subscription model.

Change Log
Date	Version	Description	Author
2025-08-11	1.0	Initial PRD draft created from Project Brief.	John (PM)

Export to Sheets
2. Requirements (Final MVP Scope)
Functional
FR1: The system must automate the tracking of inputs and outputs to conduct mass-balance audits, ensuring that the quantities of organic product produced or purchased account for all organic products and ingredients used, stored, sold, or transported.

FR2: The system must provide real-time traceability and reconciliation of materials, with records sufficient to be traceable back to the last certified operation in the supply chain.

FR3: The system must feature a simplified compliance dashboard that visualizes key mass-balance data and audit readiness status.

FR4: The system must provide a downloadable CSV template and an import function to allow users to upload their existing tracking data in a structured format.

FR5: The system must include an in-app help chatbot for first-line customer support.

FR6: The system must provide pre-built templates for generating and exporting audit-ready reports, including all necessary audit trail documentation.

FR7: The system must support multi-user access per account, with a single, shared permission level.

FR8: The system must provide data exports and summaries that support the creation of an operator's Organic Fraud Prevention Plan.

FR9: The system must provide a simple, guided onboarding flow for new users to complete their initial setup and enter their first record.

Non-Functional
NFR1: The user interface must be simple and intuitive, requiring minimal training.

NFR2: The system must be highly reliable and available to ensure users are always audit-ready.

NFR3: The system's infrastructure and operational costs must be low to support an affordable subscription model.

NFR4: The system must deliver dashboard updates and alerts with minimal latency.

NFR5: The system must be a secure, multi-tenant SaaS platform to protect user data.

3. User Interface Design Goals
Overall UX Vision
The user experience for MassBalance Pro must be clean, efficient, and confidence-inspiring. For a non-technical audience already burdened by complex compliance rules, the software should feel like a simple, purpose-built tool that removes anxiety, not adds to it. The primary goal is to guide the user to a state of being "audit-ready" with minimal friction.

Key Interaction Paradigms
Guided Workflows: The system will guide users through key tasks like entering new transactions or generating a report, especially during onboarding.

Dashboard-centric: The main dashboard will be the user's central hub, providing an at-a-glance view of their compliance status.

Direct Data Manipulation: Users will primarily interact with a simple ledger or table of their inputs and outputs, with clear forms for adding and editing data.

Report Generation: A simple, wizard-like interface will allow users to select an audit template and export the required data.

Core Screens and Views
This is a conceptual list of the essential screens needed to deliver the MVP's value:

Login / Sign-up

Onboarding Wizard (for first-time users)

Main Dashboard

Transactions Ledger (for viewing, adding, and editing inputs/outputs)

CSV Import Screen

Reports Screen

Settings / User Management Screen

Accessibility
WCAG AA

Branding
The look and feel should be professional, clean, and trustworthy, using a simple color palette to inspire confidence and clarity. Specific branding guidelines are to be determined.

Target Device and Platforms
Web Responsive (Desktop-first, with functional tablet and mobile views)

4. Technical Assumptions (Final)
Repository Structure
Decision: Monorepo

Rationale: A single repository will house the Next.js application and any related packages, simplifying development, dependency management, and code sharing for a solo founder.

Service Architecture & Backend Platform
Decision: Serverless using Supabase

Rationale: Supabase will provide the secure, audit-grade Postgres database, authentication, and backend functions. Its built-in Row Level Security is critical for multi-tenant compliance and defensibility. This serverless approach aligns with our low-cost (NFR3) and reliability (NFR2) requirements.

Testing Requirements
Decision: Unit + Integration

Rationale: This provides a strong baseline of confidence for a compliance tool, ensuring both individual logic and component interactions are verified without the heavy initial overhead of a full end-to-end testing suite, which can be added later.

Additional Technical Assumptions

Frontend Framework: Next.js with TypeScript.


UI Library: Tailwind CSS + DaisyUI.


Automation Engine: Self-hosted n8n.

Hosting: Vercel for Frontend; Supabase for Backend.


Primary Development IDE: VS Code with AI assistance from Codeium, Claude Pro, ChatGPT Plus, and Kilo Code for managing BMAD-Method agent modes.

5. Epic List
Epic 1: Foundation & User Onboarding
Goal: Establish the core application infrastructure, user accounts with multi-user support, and a guided onboarding flow to get new users set up and activated successfully.

Epic 2: Core Mass-Balance & Traceability Engine
Goal: Implement the primary data tracking, reconciliation, and structured CSV import features that form the heart of the compliance engine.

Epic 3: Audit Reporting & User Support
Goal: Provide users with the tools to generate audit-ready reports from their data, get in-app assistance via the chatbot, and access summaries that support their fraud prevention plan.

6. Epic Details
Epic 1: Foundation & User Onboarding
Expanded Goal: This epic lays the critical groundwork for the entire MassBalance Pro application. It focuses on establishing the essential technical infrastructure, creating a secure user account system, and implementing a frictionless onboarding experience. By the end of this epic, a new user will be able to sign up, create an account for their operation, invite team members, and be guided through the initial setup, landing on a functional dashboard ready for data entry.

Story 1.1: Project Scaffolding and Initial Deployment
As a Founder, I want the initial Next.js monorepo created and connected to Supabase and Vercel, so that a foundation for development and continuous deployment exists.
Acceptance Criteria:

A new Next.js project with TypeScript is initialized within a monorepo structure.

Tailwind CSS and DaisyUI are installed and configured correctly.

The project is successfully connected to the Supabase backend.

The project is deployed to Vercel, and continuous deployment from the main branch is enabled.

The project is stored in a GitHub repository.

Story 1.2: User Account Creation and Login
As a new user, I want to sign up for an account using my email and password and then log in, so that I can access the application securely.
Acceptance Criteria:

A functional sign-up page exists that integrates with Supabase Auth.

A functional login page exists that integrates with Supabase Auth.

Users can successfully create a new account and are automatically logged in.

Existing users can log in and out of the application.

Basic error handling for incorrect login or existing email is implemented.

Story 1.3: Invite Team Members
As an account owner, I want to invite other team members to my account via email, so that they can also access and manage our operation's data.
Acceptance Criteria:

An "Invite User" form exists within the application.

The form sends a valid invitation email to the specified address using Supabase Auth.

The invited user can click a link in the email to accept the invitation and join the account.

All users associated with a single account share the same permission level.

Story 1.4: Guided Onboarding Wizard
As a new user, I want a step-by-step guided flow after my first login, so that I can correctly configure my operation's basic details and learn where to start.
Acceptance Criteria:

An onboarding wizard or modal sequence triggers automatically upon a user's first login.

The wizard collects essential operation details (e.g., Farm/Operation Name).

The wizard provides a brief, high-level tour of the main UI elements.

Upon completion, the user is directed to the main dashboard.

Story 1.5: Simplified Dashboard Shell
As a user, I want to see a simple, clean dashboard after logging in, so that I have a central starting point for all my activities.
Acceptance Criteria:

A main dashboard page exists and is protected, requiring a user to be logged in.

The dashboard displays a welcome message to the user.

The dashboard contains clear navigation links to the (future) Transactions Ledger and Reports pages.

The layout is visually clean and professional, but contains no real data visualizations yet.

Epic 2: Core Mass-Balance & Traceability Engine
Expanded Goal: This epic delivers the core value proposition of MassBalance Pro. We will build the essential features for users to track their organic inputs and outputs, conduct mass-balance reconciliations, and import their existing data via a structured CSV file. By the end of this epic, the application will be a functional compliance tool capable of managing a user's complete audit trail.

Story 2.1: Data Model for Inputs, Outputs, and Lots
As a Developer, I need the Supabase database schema created to store organic inputs, outputs, products, and lot numbers, so that all compliance data can be accurately and securely recorded.
Acceptance Criteria:

A products table is created in Supabase to store product information.

A transactions table is created with columns for product ID, lot number, date, quantity in, quantity out, and source/destination notes.

Row Level Security policies are enabled on all new tables to ensure a user can only access data belonging to their own account.

The database schema is documented.

Story 2.2: Record New Input and Output Transactions
As a user, I want a simple form to record new input and output transactions for my organic products, so that I can keep my inventory records up to date.
Acceptance Criteria:

A "Transactions Ledger" page is created in the application.

A form exists on the page to add a new transaction.

The form allows selecting a product, entering a lot number, date, and either a quantity in or a quantity out.

Submitting the form correctly saves a new record to the transactions table in Supabase.

After submission, the ledger view updates to show the new transaction.

Story 2.3: View and Manage Transaction Ledger
As a user, I want to view all my input and output transactions in a clear, sortable ledger, so that I can review and manage my audit trail.
Acceptance Criteria:

The "Transactions Ledger" page displays all transactions for the user's account in a table format.

The table clearly displays columns for date, product, lot number, quantity in, and quantity out.

The user can sort the transaction data by any column.

Story 2.4: Calculate and Display Mass Balance
As a user, I want the system to automatically calculate the mass balance for each of my product lots, so that I can see if my inputs and outputs reconcile.
Acceptance Criteria:

The main dashboard is updated to display a summary of mass-balance statuses (e.g., "5 lots in balance, 1 lot with discrepancy").

The "Transactions Ledger" view shows a calculated running balance for each lot.

Lots with a negative balance (more outputs than inputs) are clearly flagged visually (e.g., with a red warning icon).

Story 2.5: Import Existing Data via CSV Template
As a new user, I want to upload a CSV file of my existing transaction data, so that I can quickly get my account set up without extensive manual entry.
Acceptance Criteria:

A page or modal exists for CSV import.

A downloadable CSV template file is provided for the user.

The system successfully parses a correctly formatted CSV file and creates new records in the transactions table.

After an upload, a summary message is displayed to the user (e.g., "150 records successfully imported, 3 records failed").

The system provides clear, user-friendly error messages for any rows that fail to import.

Epic 3: Audit Reporting & User Support (Refined)
Expanded Goal: This epic focuses on delivering the final, crucial outputs of the system and ensuring users are supported. We will build the functionality to generate compliant audit reports, provide summaries to help users document their fraud prevention plans, and integrate an in-app chatbot for immediate assistance. By the end of this epic, the user will not only be able to track their data but also confidently present it to an auditor and get help when they need it.

Story 3.1: Select and Generate Audit Report
As a user, I want to select a pre-built audit report template and generate it for a specific date range, so that I can prepare for my compliance audit.
Acceptance Criteria:

A "Reports" page is created and linked in the main navigation.

The page allows the user to select from a list of available report templates (for MVP, a "Standard Mass-Balance Audit" template is the only option).

The user can specify a start and end date for the report.

A "Generate Report" button is present and functional.

While the report is generating, a loading indicator is displayed to the user. If an error occurs, a user-friendly error message is shown.

Story 3.2: Export Report Data as a CSV File
As a user, I want to download my generated audit report as a properly formatted CSV file, so that I can easily save it and share it with my certifier or auditor.
Acceptance Criteria:

Clicking "Generate Report" fetches all relevant transactions from Supabase within the specified date range.

The system correctly formats the fetched data into a CSV structure.

The CSV file is automatically downloaded to the user's computer.

The exported CSV file must contain the following columns in order: Transaction_Date, Product_Name, Lot_Number, Quantity_In, Quantity_Out, Source_Destination, Running_Balance.

Story 3.3: View Summaries for Fraud Prevention Plan
As a user, I want to view and export key data summaries, so that I can easily document my fraud prevention plan for my Organic System Plan (OSP).
Acceptance Criteria:

A new section titled "Fraud Plan Support" is available on the "Reports" page.

The system displays a summary table of all suppliers that includes: Supplier_Name, Total_Volume_Received, and Date_of_Last_Transaction.

A button allows the user to export these summaries as a simple CSV or text file.

Story 3.4: Integrate In-App Help Chatbot
As a user, I want to access an in-app help chatbot from anywhere in the application, so that I can get immediate answers to my questions.
Acceptance Criteria:

A suitable third-party chatbot service with a viable free tier has been selected and an account has been created.

The chatbot widget is successfully integrated into the application's UI.

The widget is visible and accessible on all pages without disrupting the user's workflow.

A basic FAQ document with at least 5 common questions and answers is created and linked from the chatbot's welcome message.

7. Checklist Results Report
Executive Summary
Overall PRD Completeness: 100%

MVP Scope Appropriateness: Just Right. The scope is lean but delivers a "Minimum Lovable Product."

Readiness for Next Phase: Ready. The PRD is comprehensive and provides a solid foundation for the UX Expert and Architect.

Critical Gaps or Concerns: None. Our iterative refinement process has addressed potential ambiguities and risks upfront.

Final Decision
READY FOR ARCHITECT & UX-EXPERT