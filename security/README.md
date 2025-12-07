# Security and Role-Based Access Control

This directory contains security role definitions and permission configurations for the Business Process Automation System.

## Security Roles

### 1. Employee
**Purpose**: Standard role for all employees

**Permissions**:
- Create new requests
- View own requests
- Update own requests (only when status is NEW)
- View approval history for own requests
- Read own user profile

**Use Case**: Default role assigned to all employees who need to submit requests

### 2. Approver
**Purpose**: Role for users who can approve requests

**Permissions**:
- All Employee permissions
- View requests assigned to them
- Approve/reject assigned requests
- View all user records (for routing)
- Create approval history records
- Read approver configuration

**Use Case**: Assigned to users who are designated approvers in the system

### 3. Department Manager
**Purpose**: Extended role for department managers

**Permissions**:
- All Approver permissions
- View all requests in their department
- Update requests in their department
- View all users in their department
- Manage approver configuration for their department

**Use Case**: Assigned to department managers who need visibility into all department requests

### 4. System Administrator
**Purpose**: Full administrative access

**Permissions**:
- Full access to all entities
- Create, read, update, delete all records
- Manage all system configurations
- Access to all security settings

**Use Case**: Assigned to IT administrators and system managers

## Row-Level Security

### Request Access Rules
1. **Own Requests**: Users can only see requests they created
2. **Assigned Requests**: Approvers can see requests assigned to them
3. **Department Requests**: Managers can see all requests in their department

### Approval History Access
- Users can view approval history for their own requests
- Approvers can view history for requests they're assigned to
- Managers can view history for department requests

### User Profile Access
- Users can only view their own profile
- Approvers and managers can view all user records (for routing)

## Field-Level Security

### Sensitive Fields
- **Rejection Reason**: Only visible to requestor and approvers
- **Amount**: Only visible to requestor and approvers (for purchase requests)

## Access Teams

Department-based teams provide additional access control:
- IT Department Team
- HR Department Team
- Finance Department Team

Teams automatically grant read access to department-specific data.

## Sharing Rules

### Automatic Sharing
1. **With Approver**: Requests are automatically shared with assigned approver
2. **With Manager**: Requests are shared with requestor's manager for visibility

## Setup Instructions

### Step 1: Create Security Roles
1. Navigate to Power Platform Admin Center
2. Go to Security → Security Roles
3. Create each role from `roles.json`
4. Assign privileges as defined

### Step 2: Configure Row-Level Security
1. Enable row-level security in Dataverse
2. Create security rules from `permissions.json`
3. Test access with different user roles

### Step 3: Set Up Field-Level Security
1. Configure field security profiles
2. Apply restrictions from `permissions.json`
3. Test field visibility

### Step 4: Create Access Teams
1. Create teams for each department
2. Assign team members
3. Configure team access

### Step 5: Configure Sharing Rules
1. Set up automatic sharing rules
2. Test sharing behavior
3. Monitor sharing activity

### Step 6: Assign Roles to Users
1. Assign appropriate roles to users
2. Verify role assignments
3. Test user access

## Best Practices

### Role Assignment
- Assign minimum required permissions
- Review role assignments regularly
- Remove roles when users change positions
- Document role assignments

### Security Auditing
- Enable audit logging
- Review access logs regularly
- Monitor permission changes
- Track sharing activities

### Testing
- Test with different user roles
- Verify row-level security
- Test field-level restrictions
- Validate sharing rules

## Troubleshooting

### Access Denied Errors
1. Verify user has appropriate role
2. Check row-level security rules
3. Verify field-level security
4. Check sharing permissions

### Data Not Visible
1. Verify row-level security conditions
2. Check user's department assignment
3. Verify sharing rules
4. Check team membership

### Permission Errors
1. Review security role privileges
2. Check entity permissions
3. Verify scope settings
4. Review audit logs

## Security Considerations

### Data Protection
- Sensitive data (amounts, rejection reasons) protected by field-level security
- Department-based access control
- Audit trail for all actions

### Compliance
- Role-based access control
- Principle of least privilege
- Regular access reviews
- Audit logging enabled

### Monitoring
- Track permission changes
- Monitor access patterns
- Review sharing activities
- Alert on suspicious activity

