# MassBalance Pro - User Management Architecture Shard

## Overview
This architecture shard covers the user management functionality for the MassBalance Pro application, including user invitation, role management, and team collaboration features. It builds upon the Authentication System and Supabase Integration architecture shards to provide a complete user management solution.

## User Invitation Flow

### Invitation Creation
1. Account owner navigates to user management section
2. Account owner enters email address of person to invite
3. Frontend validates email format
4. Frontend calls Supabase Auth to create invitation
5. Supabase sends invitation email to recipient
6. Invitation is stored in the database with pending status

### Invitation Acceptance
1. Invited user receives email with invitation link
2. User clicks link and is directed to invitation acceptance page
3. If user doesn't have an account, they create one
4. If user has an account, they log in
5. Frontend calls backend to accept invitation
6. Backend updates user's account membership
7. User is added to the organization with appropriate permissions
8. User is redirected to the dashboard

### Invitation Management
1. Account owners can view pending invitations
2. Account owners can revoke pending invitations
3. Account owners can view team members
4. Account owners can remove team members (future feature)

## Implementation Components

### Invite User Form
- Form component for entering email addresses
- Client-side validation for email format
- Integration with Supabase Auth invitation system
- Success/error handling and user feedback

### Invitation Email System
- Custom email templates for invitations
- Integration with Supabase Auth email functionality
- Tracking of invitation status (pending, accepted, expired)
- Resend invitation capability

### User Role Management
- UserRole table in database for managing permissions
- Default role assignment for new users
- Role-based access control (currently single role, but extensible)
- Account owner identification and special permissions

### Team Management Interface
- Dashboard section for viewing team members
- Interface for managing invitations
- User-friendly display of user roles and status
- Actions for revoking invitations and managing team members

## Security Considerations

### Invitation Security
- Validate invitation links to prevent unauthorized access
- Expire invitation links after a set period
- Prevent invitation reuse
- Log invitation activities for audit purposes

### Role-Based Access Control
- Implement proper authorization checks
- Prevent unauthorized role changes
- Validate user permissions for sensitive operations
- Audit role changes and access attempts

### Data Protection
- Protect user email addresses and personal information
- Implement proper data access controls
- Log user management activities
- Comply with privacy regulations

## Implementation Guidelines

### Invite User Form Implementation
- Create form with email input field
- Implement client-side email validation
- Handle Supabase Auth invitation creation
- Show appropriate success/error messages
- Update UI to reflect new invitation

### Invitation Acceptance Implementation
- Create invitation acceptance page
- Validate invitation token
- Handle user authentication (login or sign-up)
- Update database with accepted invitation
- Add user to organization with appropriate role
- Redirect to dashboard on success

### User Role Management Implementation
- Implement UserRole database table operations
- Create functions for role assignment and validation
- Implement account owner identification
- Handle role-based UI rendering

### Team Management Interface Implementation
- Create dashboard components for team management
- Implement invitation listing and management
- Create team member listing
- Implement invitation revocation functionality

## Integration with Supabase

### Supabase Auth Integration
- Use Supabase Auth invitation system
- Customize invitation email templates
- Track invitation status through Supabase
- Handle invitation acceptance flow

### Database Integration
- UserRole table for managing user permissions
- Account membership tracking
- Invitation status tracking
- Team member listing and management

## Related User Stories
This architecture shard supports the following user stories from the sharded backlog:

### Epic 1: Foundation & User Onboarding
- **Story 1.3.1: Create Invite User Form** - Directly supported by this shard
- **Story 1.3.2: Implement Invitation Email System** - Directly supported by this shard
- **Story 1.3.3: Implement Invitation Acceptance Flow** - Directly supported by this shard

## Future Considerations
- Implementation of multiple user roles with different permissions
- User removal functionality
- Invitation expiration and automatic cleanup
- Bulk invitation capabilities
- Integration with external identity providers

## References
- Main Architecture Document: `docs/architecture.md`
- Sharded Backlog: `docs/sharded_backlog.md`
- Supabase Integration Architecture Shard: `docs/architecture_shards/supabase_integration.md`
- Authentication System Architecture Shard: `docs/architecture_shards/authentication_system.md`