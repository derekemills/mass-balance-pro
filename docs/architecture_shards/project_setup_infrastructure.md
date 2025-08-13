# MassBalance Pro - Project Setup & Infrastructure Architecture Shard

## Overview
This architecture shard covers the foundational setup and infrastructure for the MassBalance Pro application, including Next.js project initialization, monorepo structure, UI framework configuration, and development environment setup.

## Tech Stack Components
- **Frontend Framework**: Next.js (latest stable)
- **Frontend Language**: TypeScript (latest stable)
- **UI Component Library**: DaisyUI (latest stable)
- **CSS Framework**: Tailwind CSS (latest stable)
- **Monorepo Tool**: Built-in Next.js monorepo support

## Project Initialization

### Next.js Project Setup
- Use the official `create-next-app` starter template for a clean, correctly configured foundation
- Initialize with TypeScript support
- Follow monorepo conventions as defined in the overall architecture document

### Monorepo Structure
The project follows a monorepo structure to simplify dependency management and code sharing:
```
mass-balance-pro/
├── apps/
│   └── web/                      # The main Next.js application
├── packages/
│   ├── ui/                       # Shared UI components
│   ├── config/                   # Shared configurations (ESLint, TypeScript)
│   └── db/                       # Database schema and migrations
├── automation/
│   └── n8n/                      # Version-controlled n8n workflow JSON files
├── docs/                         # All project documentation
├── package.json
└── turbo.json
```

## UI Framework Configuration

### Tailwind CSS Setup
- Install and configure Tailwind CSS for utility-first styling
- Configure according to official documentation
- Ensure proper integration with Next.js

### DaisyUI Integration
- Install DaisyUI as a component library for Tailwind CSS
- Configure integration with Tailwind
- Enable theming capabilities for consistent UI design

## Development Environment

### Starter Template
Given our confirmed technology stack of Next.js, the most direct and reliable starting point is to use the official create-next-app starter template. This will provide a clean, correctly configured foundation for our project, aligned with best practices.

### Development Tools
- **Primary IDE**: VS Code with AI assistance
- **Package Manager**: npm or yarn
- **Version Control**: Git with GitHub integration
- **Testing Framework**: Jest for unit and integration tests

## Implementation Guidelines

### Project Structure
- Follow the monorepo conventions defined in the architecture document
- Organize code according to feature-based or domain-based separation
- Maintain clear separation between UI components, business logic, and data access layers

### Configuration Files
- Configure TypeScript with strict type checking
- Set up ESLint for code quality enforcement
- Configure Prettier for code formatting consistency
- Implement pre-commit hooks to enforce coding standards

## Dependencies and Integration

### Core Dependencies
- next: The React framework for production
- react: JavaScript library for building user interfaces
- react-dom: Entry point to the DOM for React
- typescript: JavaScript with syntax for types
- @types/react: Type definitions for React
- @types/node: Type definitions for Node.js
- @types/react-dom: Type definitions for React DOM
- tailwindcss: Utility-first CSS framework
- daisyui: Component library for Tailwind CSS

### Development Dependencies
- eslint: JavaScript linting utility
- eslint-config-next: ESLint configuration for Next.js
- prettier: Code formatter
- prettier-plugin-tailwindcss: Prettier plugin for Tailwind CSS
- jest: JavaScript testing framework
- @testing-library/react: Simple and complete React DOM testing utilities
- @testing-library/jest-dom: Custom jest matchers for the DOM

## Best Practices

### Code Organization
- Use a component-based architecture for UI development
- Implement the Wrapper Component Pattern for third-party UI components
- Follow consistent naming conventions for files and directories

### Development Workflow
- Use feature branches for development work
- Implement continuous integration with automated testing
- Follow a strict "server-side first" policy for business logic
- Use automated formatters (Prettier) and linters (ESLint) enforced by pre-commit hooks

## Related User Stories
This architecture shard supports the following user stories from the sharded backlog:

### Epic 1: Foundation & User Onboarding
- **Story 1.1.1: Initialize Next.js Project** - Directly supported by this shard
- **Story 1.1.2: Configure Tailwind CSS and DaisyUI** - Directly supported by this shard
- **Story 1.5.1: Create Dashboard Layout** - Supported by the UI framework configuration

## References
- Main Architecture Document: `docs/architecture.md`
- Sharded Backlog: `docs/sharded_backlog.md`
- Development Setup Guide: `docs/development_setup_guide.md`