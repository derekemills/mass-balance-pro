MassBalance Pro UI/UX Specification
Introduction
This document defines the user experience goals, information architecture, user flows, and visual design specifications for MassBalance Pro's user interface. It serves as the foundation for visual design and frontend development, ensuring a cohesive and user-centered experience.

Change Log
Date	Version	Description	Author
2025-08-11	1.0	Initial draft of UI/UX Specification.	Sally (UX Expert)

Export to Sheets
Overall UX Goals & Principles
Target User Personas
Primary MVP Archetype: "Brenda, the 45-year-old owner of a small organic farm who currently uses a messy collection of spreadsheets and paper binders." We will design primarily for her, ensuring the experience is clear and accessible for someone who is not a technology power user.

Secondary: Certifiers who need quick, confident access to accurate reports.

Usability Goals
Ease of Learning: A new user can complete their initial setup and log their first transaction quickly and without confusion.

Efficiency of Use: The time it takes a user to prepare for an annual audit is reduced from weeks to hours.

Confidence & Trust: The interface provides clear feedback and status indicators, making users feel confident that they are always audit-ready.

Relief & Empowerment: The user should feel a tangible sense of relief and control after seeing their data organized and generating their first report, turning anxiety into empowerment.

Design Principles
Compliance Without Complication: Our primary goal is to abstract away regulatory complexity, presenting it to the user in the simplest way possible.

Audit-Ready, Always: The system should proactively guide users toward compliance, making them feel constantly prepared and secure.

Just What's Next: We will guide non-technical users through processes one step at a time, showing them only what is needed for their current action.

Information Architecture (IA)
Site Map / Screen Inventory
This diagram shows the relationship between the main screens of the application. The flow starts with public-facing pages and moves into the authenticated part of the app, with the Dashboard as the central hub.

Code snippet

graph TD
    subgraph "Public Area"
        A[Login / Sign-up]
    end

    subgraph "Authenticated App"
        B(Onboarding Wizard)
        C[Main Dashboard]
        D[Transactions Ledger]
        E[CSV Import Screen]
        F[Reports Screen]
        G[Settings / User Management]
    end

    A --&gt; B;
    B --&gt; C;
    A --&gt; C;
    C --&gt; D;
    C --&gt; F;
    C --&gt; G;
    D --&gt; E;
Navigation Structure
Primary Navigation: A simple, persistent navigation bar (likely a sidebar) that will be visible after the user logs in. It will contain the main action areas of the application:

Dashboard

Transactions Ledger

Reports

Secondary Navigation (User Menu): A dropdown menu typically located in the top-right corner, accessed by clicking the user's name or icon. It will contain:

Settings / User Management

Logout

Breadcrumb Strategy: For the MVP, we will not use breadcrumbs. The application's structure is flat enough that they are unnecessary and would add clutter to the interface.

User Flows
Flow: Onboarding and First Transaction
User Goal: For a new user to successfully create an account, set up their operation, and log their first transaction, so they can immediately see the value of the product.

Success Criteria: The user lands on their dashboard and can see a summary of the first transaction they just entered.

Flow Diagram:

Code snippet

graph TD
    A[Start: User Lands on Page] --&gt; B{Account Exists?};
    B --&gt;|No| C[Sign Up Form];
    B --&gt;|Yes| D[Login Form];
    C --&gt; E[Create Account];
    D --&gt; F[Authenticate];
    E --&gt; G{First Login?};
    F --&gt; G;
    G --&gt;|Yes| H[Start Onboarding Wizard];
    H --&gt; I[Enter Operation Details];
    I --&gt; J[Prompt for First Transaction];
    J --&gt; K[Fill Transaction Form];
    K --&gt; L[Save Transaction];
    L --&gt; M[End: View Dashboard with Data];
    G --&gt;|No| M;
Edge Cases & Error Handling:

If a user tries to sign up with an email that already exists, they will receive a clear error message and a link to the login page.

If a user closes their browser during the onboarding wizard, the system will detect the incomplete setup on their next login and resume the wizard from where they left off.

Flow: Generating an Audit Report (Refined)
User Goal: For a user to easily generate, preview, and download a compliant mass-balance report for a specific time period, and to access previously generated reports.

Success Criteria: The user successfully previews and downloads a correct CSV report, and a record of that report is available in their history for later access.

Flow Diagram:

Code snippet

graph TD
    A[Start: User on Dashboard] --&gt; B[Clicks 'Reports' Nav Link];
    B --&gt; C[View Reports Screen];
    C --&gt; D[Selects Date Range];
    D --&gt; E[Clicks 'Generate Preview'];
    E --&gt; F{Data Exists in Range?};
    F --&gt;|Yes| G[Show Report Preview &amp; Summary];
    G --&gt; H[User Clicks 'Download CSV'];
    H --&gt; I[Generate &amp; Download CSV File];
    I --&gt; J[Save Report to History];
    J --&gt; K[Show Success Message];
    K --&gt; L[End];
    F --&gt;|No| M[Show 'No Data' Message];
    M --&gt; L;
Edge Cases & Error Handling: The "Report History" will provide a snapshot of the report at the time it was generated, ensuring a consistent audit trail.

Flow: Adding a New Transaction
User Goal: For a user to quickly and accurately log a single new input or output transaction with minimal clicks.

Success Criteria: The user's new transaction is saved correctly and immediately reflected in their transaction ledger and mass-balance calculations.

Flow Diagram:

Code snippet

graph TD
    A[Start: User on Dashboard/Ledger] --&gt; B[Clicks 'Add New Transaction'];
    B --&gt; C[Transaction Form Modal Appears];
    C --&gt; D[Fills Out Required Fields];
    D --&gt; E[Clicks 'Save Transaction'];
    E --&gt; F{Is Data Valid?};
    F --&gt;|Yes| G[System Saves Record];
    G --&gt; H[Ledger View Updates];
    H --&gt; I[Show Success Toast];
    I --&gt; J[End];
    F --&gt;|No| K[Show Inline Validation Errors];
    K --&gt; D;
Design Considerations: For the MVP, we can have a "Manage Products" link near the product dropdown that takes users to the Settings page where new products can be added.

Wireframes & Mockups
Primary Design Files
Design Tool: Figma

Link: [A link to our project's Figma file will be placed here once created]

All visual designs, from low-fidelity wireframes to high-fidelity mockups, will be created and maintained in a central Figma project.

Key Screen Layouts: Main Dashboard
Purpose: To provide the user with an immediate, at-a-glance overview of their compliance status and direct access to their most common tasks.

Conceptual Layout (A simple two-column design):

Main Content Area (Left Side):

Compliance Status: A prominent, color-coded banner at the top (e.g., a green checkmark stating "You are Audit-Ready!").

Actionable Alerts: A list of any product lots with discrepancies or negative balances that require the user's attention.

Recent Activity: A feed showing the last 5-10 transactions that were logged.

Action Sidebar (Right Side):

Primary Actions: Large, clear buttons for "Add New Transaction" and "Generate Audit Report."

Quick Summary: A small panel with key metrics (e.g., "Total Products Tracked," "Lots in Balance").

Component Library / Design System
Design System Approach
We will use the open-source DaisyUI component library, built on top of Tailwind CSS. To ensure long-term flexibility and reduce technical debt, we will create our own internal library of components (e.g., <MbpButton>, <MbpTable>) that "wrap" the DaisyUI components. Our developers will only use these internal Mbp components.

A "Component Sheet" will be created in Figma, showing each core component styled with the MBP theme and providing usage notes.

Core Components
Button: For all user actions (Primary, Secondary variants).

Input Field: For all forms (text, number, date).

Navigation: The main application sidebar and user menu.

Card: A container for dashboard widgets.

Table: To display the Transactions Ledger.

Modal: For focused tasks like adding transactions.

Notification / Toast: For user feedback after actions.

Data Visualization / Chart: For displaying summary data on the dashboard.

Branding & Style Guide
Visual Identity
The visual identity for MassBalance Pro will be the trailblazer for the larger Organic Sentinel brand. The style should be professional, clean, and trustworthy, using the logo and color palette as the foundation.

Color Palette
Color Type	Hex Code	Usage
Primary Green	#4EAF69	Primary call-to-action buttons, active states, highlights.
Secondary Accent	#3B82F6	Secondary actions, informational banners, selected states.
Deep Charcoal	#2C2C2C	Main text, dark backgrounds, structural elements.
White	#FFFFFF	Primary background color, text on dark backgrounds.
Black	#000000	High-contrast text, borders.
Success	#22C55E	Positive feedback, confirmation messages.
Warning	#FBBF24	Cautions, important notices.
Error	#EF4444	Errors, destructive actions, negative balances.

Export to Sheets
Typography
Font Family: Inter.

Type Scale:

H1: 30px, Bold

H2: 24px, Bold

H3: 20px, Semi-Bold

Body: 16px, Regular

Small: 14px, Regular

Iconography
Icon Library: Heroicons.

Usage Guidelines: We will primarily use the "Outline" style for all icons. The "Solid" style will be reserved for active or selected states to provide clear visual feedback.

Spacing & Layout
Grid System: We will use a standard 8px grid system for consistency.

Spacing Scale: We will leverage Tailwind's built-in spacing scale.

Accessibility Requirements
Compliance Target
Standard: WCAG 2.1 Level AA.

Key Requirements
Visual: All text must have a contrast ratio of at least 4.5:1; all interactive elements must have a clear focus state; text must be resizable to 200%.

Interaction: All functionality must be usable with a keyboard alone; all elements must have proper labels for screen readers; touch targets will be sufficiently large.

Content: All meaningful images will have descriptive alt text; the application will use a logical heading structure; all form fields will have associated labels.

Testing Strategy
Automated Tools: Integrate an automated accessibility checker (like axe-core) into the development process.

Manual Testing: Perform manual keyboard-only navigation and basic screen reader checks on all critical user flows.

Responsiveness Strategy
Breakpoints
We will use the standard breakpoints provided by the Tailwind CSS framework (Mobile, Tablet: 768px, Desktop: 1024px, Wide: 1280px).

Adaptation Patterns
Our approach is Desktop-first. Multi-column layouts will collapse to a single column on mobile. The main sidebar navigation will collapse into a "hamburger" menu on mobile.

Animation & Micro-interactions
Motion Principles
Purposeful: Animation will only be used to provide feedback or guide focus.

Subtle & Quick: All transitions will be fast (under 300ms) and gentle.

Accessible: We will support the prefers-reduced-motion accessibility feature.

Key Animations
Gentle transitions for hover and focus states.

Subtle fade-in for modal windows.

Clean loading indicators.

Performance Considerations
Performance Goals
Page Load: Main content visible in under 2.5 seconds.

Interaction Response: UI responds to input in under 100 milliseconds.

Animation Smoothness: Maintain a consistent 60 frames per second (FPS).

Design Strategies
We will use image optimization, lazy loading, code splitting (via Next.js), and optimistic UI updates to achieve these goals.

Next Steps
Immediate Actions
Final review of this complete UI/UX Specification by all stakeholders.

Begin creating high-fidelity mockups for all core screens in Figma.

Official handoff to the Architect to begin the frontend architecture document.

Design Handoff Checklist
[x] All user flows documented

[x] Component inventory complete

[x] Accessibility requirements defined

[x] Responsive strategy clear

[x] Brand guidelines incorporated

[x] Performance goals established