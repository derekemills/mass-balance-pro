# MassBalance Pro - UI Components Architecture Shard

## Overview
This architecture shard covers the UI component architecture for the MassBalance Pro application, including the component-based development approach, use of DaisyUI component library, styling with Tailwind CSS, and implementation of the Wrapper Component Pattern for long-term flexibility.

## Component-Based UI Development

### Architecture Principles
- **Component-Based Development**: Using Next.js (React) with the DaisyUI component library enables rapid, consistent, and maintainable UI development
- **Wrapper Component Pattern**: We wrap third-party UI components in our own internal components to provide long-term flexibility
- **Reusability**: Components are designed to be reusable across different parts of the application
- **Consistency**: Components follow consistent design patterns and styling guidelines

### Component Hierarchy
1. **Layout Components**: Page layouts, navigation, headers, footers
2. **Form Components**: Input fields, forms, validation components
3. **Data Display Components**: Tables, cards, lists, charts
4. **Navigation Components**: Menus, breadcrumbs, pagination
5. **Feedback Components**: Alerts, modals, loading indicators
6. **Utility Components**: Buttons, icons, tooltips

## Tech Stack Components

### UI Component Library
- **DaisyUI**: Pre-built components for Tailwind CSS that massively accelerate UI development
- **Wrapper Components**: Custom components that wrap DaisyUI components for added functionality and flexibility

### CSS Framework
- **Tailwind CSS**: Utility-first CSS framework that enables rapid and consistent styling
- **Custom Styling**: Additional CSS classes for project-specific styling needs

### State Management
- **React Context/Hooks**: Built-in React state management sufficient for MVP needs
- **Component State**: Local state management within components
- **Form State**: Form-specific state management with validation

## Implementation Guidelines

### Component Structure
- **Single Responsibility**: Each component should have a single, well-defined purpose
- **Props Interface**: Define clear props interfaces for type safety
- **Default Props**: Provide sensible default values for optional props
- **Component Documentation**: Document component usage, props, and examples

### Styling Approach
- **Tailwind CSS Classes**: Use Tailwind CSS utility classes for styling
- **Responsive Design**: Implement responsive design with Tailwind's breakpoints
- **Consistent Spacing**: Use consistent spacing and padding throughout the application
- **Color Palette**: Follow a defined color palette for consistent branding

### Wrapper Component Pattern
- **Third-Party Wrapping**: Wrap third-party components to abstract implementation details
- **Custom Functionality**: Add project-specific functionality to wrapped components
- **Consistent API**: Provide a consistent API across similar components
- **Easy Replacement**: Enable easy replacement of third-party libraries if needed

### Component Examples

#### Button Component
```jsx
// components/Button.jsx
import React from 'react';

const Button = ({ 
  children, 
  variant = 'primary', 
  size = 'md', 
  disabled = false, 
  onClick,
  ...props 
}) => {
  const baseClasses = "btn";
  const variantClasses = {
    primary: "btn-primary",
    secondary: "btn-secondary",
    accent: "btn-accent",
    ghost: "btn-ghost"
  };
  const sizeClasses = {
    sm: "btn-sm",
    md: "btn-md",
    lg: "btn-lg"
  };
  
  const classes = [
    baseClasses,
    variantClasses[variant],
    sizeClasses[size],
    disabled ? "btn-disabled" : ""
  ].join(" ");
  
  return (
    <button 
      className={classes} 
      onClick={onClick}
      disabled={disabled}
      {...props}
    >
      {children}
    </button>
  );
};

export default Button;
```

#### Form Input Component
```jsx
// components/Input.jsx
import React from 'react';

const Input = ({ 
  label, 
  type = 'text', 
  error, 
  helperText, 
  ...props 
}) => {
  return (
    <div className="form-control">
      {label && (
        <label className="label">
          <span className="label-text">{label}</span>
        </label>
      )}
      <input
        type={type}
        className={`input input-bordered ${error ? 'input-error' : ''}`}
        {...props}
      />
      {helperText && (
        <label className="label">
          <span className="label-text-alt">{helperText}</span>
        </label>
      )}
      {error && (
        <label className="label">
          <span className="label-text-alt text-error">{error}</span>
        </label>
      )}
    </div>
  );
};

export default Input;
```

## Design System

### Color Palette
- **Primary**: #007bff (Bootstrap blue for trust and professionalism)
- **Secondary**: #6c757d (Neutral gray for supporting elements)
- **Accent**: #28a745 (Green for success and positive actions)
- **Warning**: #ffc107 (Yellow for warnings and cautions)
- **Error**: #dc3545 (Red for errors and destructive actions)

### Typography
- **Font Family**: System UI fonts for readability and performance
- **Font Sizes**: Consistent scale from xs to 5xl
- **Font Weights**: Regular, medium, and bold for hierarchy

### Spacing
- **Scale**: 0, 0.5, 1, 1.5, 2, 3, 4, 5, 6, 8, 10, 12, 16, 20, 24, 32, 40, 48, 56, 64 (in 0.25rem units)
- **Consistency**: Use consistent spacing throughout the application

## Responsive Design

### Breakpoints
- **Small (sm)**: 640px
- **Medium (md)**: 768px
- **Large (lg)**: 1024px
- **Extra Large (xl)**: 1280px
- **2X Large (2xl)**: 1536px

### Responsive Patterns
- **Mobile-First**: Design for mobile devices first, then enhance for larger screens
- **Flexible Grids**: Use CSS Grid and Flexbox for flexible layouts
- **Adaptive Components**: Components that adapt to different screen sizes
- **Touch-Friendly**: Ensure interactive elements are touch-friendly

## Accessibility

### WCAG Compliance
- **AA Level**: Meet WCAG 2.1 AA level accessibility standards
- **Semantic HTML**: Use semantic HTML elements for proper structure
- **ARIA Labels**: Provide ARIA labels for interactive elements
- **Keyboard Navigation**: Ensure all functionality is accessible via keyboard

### Color Contrast
- **Text Contrast**: Minimum 4.5:1 contrast ratio for normal text
- **Large Text**: Minimum 3:1 contrast ratio for large text
- **UI Components**: Minimum 3:1 contrast ratio for UI components

## Related User Stories
This architecture shard supports the following user stories from the sharded backlog:

### Epic 1: Foundation & User Onboarding
- **Story 1.1.2: Configure Tailwind CSS and DaisyUI** - Directly supported by this shard
- **Story 1.4.1: Create Onboarding Wizard Structure** - Supported by UI component architecture
- **Story 1.4.2: Collect Operation Details** - Supported by form components
- **Story 1.4.3: Provide UI Tour** - Supported by UI component architecture
- **Story 1.4.4: Implement Onboarding Completion** - Supported by UI component architecture
- **Story 1.5.1: Create Dashboard Layout** - Supported by layout components
- **Story 1.5.2: Implement Basic Dashboard Content** - Supported by UI component architecture

### Epic 2: Core Mass-Balance & Traceability Engine
- **Story 2.2.1: Create Transaction Form** - Supported by form components
- **Story 2.3.1: Create Transactions Ledger Page** - Supported by data display components
- **Story 2.3.2: Implement Ledger Sorting** - Supported by data display components
- **Story 2.5.1: Create CSV Import Page** - Supported by form and file upload components

### Epic 3: Audit Reporting & User Support
- **Story 3.1.1: Create Reports Page** - Supported by layout and data display components
- **Story 3.1.2: Implement Date Range Selection** - Supported by form components
- **Story 3.3.1: Create Fraud Plan Support Section** - Supported by layout components

## References
- Main Architecture Document: `docs/architecture.md`
- Sharded Backlog: `docs/sharded_backlog.md`
- Project Setup & Infrastructure Architecture Shard: `docs/architecture_shards/project_setup_infrastructure.md`