# Setup Guide

Complete step-by-step guide for setting up the Business Process Automation System.

## Prerequisites

### Required Licenses
- Power Apps per-user or per-app license
- Power Automate per-user or per-flow license
- Dataverse database (included with Power Apps)
- Power Pages license (optional, for public portal)
- Office 365 (for email notifications)
- Microsoft Teams (optional, for Teams notifications)

### Required Permissions
- Power Platform Administrator or Environment Maker role
- Dataverse System Administrator role
- Ability to create security roles
- Ability to configure Power Automate flows

## Step 1: Environment Setup

### 1.1 Create Power Platform Environment
1. Navigate to [Power Platform Admin Center](https://admin.powerplatform.microsoft.com)
2. Go to Environments
3. Click "New" to create a new environment
4. Configure:
   - **Name**: Business Process Automation
   - **Type**: Production or Sandbox
   - **Region**: Select appropriate region
   - **Enable Dataverse**: Yes
   - **Database**: Create new database
5. Click "Create"

### 1.2 Configure Environment Settings
1. Enable audit logging
2. Configure data loss prevention (DLP) policies
3. Set up backup schedules
4. Configure security settings

## Step 2: Create Dataverse Tables

### 2.1 Import Table Definitions
1. Navigate to [Power Apps Maker Portal](https://make.powerapps.com)
2. Select your environment
3. Go to Tables
4. For each table in `dataverse/schema/`:
   - Click "New table"
   - Import from JSON or create manually
   - Configure attributes as defined

### 2.2 Create Tables

#### Users Table (`cr_users`)
1. Create new table named "Users"
2. Add attributes from `dataverse/schema/Users.json`
3. Set primary key: `cr_userid`
4. Configure relationships

#### Requests Table (`cr_requests`)
1. Create new table named "Requests"
2. Add attributes from `dataverse/schema/Requests.json`
3. Set primary key: `cr_requestid`
4. Configure auto-numbering for `cr_requestnumber`
5. Set up relationships to Users and Status

#### Status Table (`cr_status`)
1. Create new table named "Status"
2. Add attributes from `dataverse/schema/Status.json`
3. Import default status records
4. Set primary key: `cr_statusid`

#### Approvers Table (`cr_approvers`)
1. Create new table named "Approvers"
2. Add attributes from `dataverse/schema/Approvers.json`
3. Set primary key: `cr_approverid`
4. Configure relationships

#### Approval History Table (`cr_approvalhistory`)
1. Create new table named "Approval History"
2. Add attributes from `dataverse/schema/ApprovalHistory.json`
3. Set primary key: `cr_approvalhistoryid`
4. Configure relationships

### 2.3 Configure Relationships
1. Go to Relationships in each table
2. Create relationships as defined in `dataverse/relationships.json`
3. Configure cascade behaviors
4. Test relationships

### 2.4 Import Default Data
1. Import default status records
2. Create initial user records
3. Set up approver configurations
4. Verify data integrity

## Step 3: Configure Security Roles

### 3.1 Create Security Roles
1. Navigate to Security → Security Roles
2. Create roles from `security/roles.json`:
   - Business Process Automation - Employee
   - Business Process Automation - Approver
   - Business Process Automation - Department Manager
   - Business Process Automation - System Administrator

### 3.2 Assign Privileges
1. For each role, assign entity privileges
2. Configure scope (User, BusinessUnit, Organization)
3. Set up row-level security rules
4. Configure field-level security

### 3.3 Assign Roles to Users
1. Go to Users
2. Select users
3. Assign appropriate roles
4. Verify role assignments

## Step 4: Create Power Apps Canvas App

### 4.1 Create New App
1. Navigate to Power Apps Studio
2. Create new Canvas App from blank
3. Name: "Business Process Automation - Request Portal"
4. Select tablet or phone format

### 4.2 Add Data Sources
1. Add Dataverse connection
2. Connect to tables:
   - cr_requests
   - cr_users
   - cr_status
   - cr_approvers
   - cr_approvalhistory

### 4.3 Create Screens
1. Create HomeScreen (see `power-apps/canvas-app/screens/HomeScreen.md`)
2. Create RequestListScreen
3. Create NewRequestScreen
4. Create RequestDetailScreen
5. Create ApprovalScreen (optional)

### 4.4 Configure App Logic
1. Set up variables (CurrentUser, SelectedRequest)
2. Configure formulas
3. Set up navigation
4. Configure data filtering

### 4.5 Test and Publish
1. Test all screens
2. Test form submissions
3. Test approval workflows
4. Publish app
5. Share with users

## Step 5: Deploy Power Automate Flows

### 5.1 Import Flows
1. Navigate to [Power Automate](https://make.powerautomate.com)
2. Go to My flows → Import
3. Import each flow from `power-automate/flows/`:
   - approval-workflow.json
   - email-notification.json
   - teams-notification.json
   - reminder-notification.json

### 5.2 Configure Connections
1. Set up Dataverse connection
2. Set up Office 365 Outlook connection
3. Set up Microsoft Teams connection (if using)
4. Test all connections

### 5.3 Configure Flow Settings
1. Update connection references
2. Set Teams team/channel IDs (for Teams flows)
3. Configure recurrence (for reminder flow)
4. Set up error handling

### 5.4 Test Flows
1. Test approval workflow with sample request
2. Test email notifications
3. Test Teams notifications
4. Test reminder flow
5. Verify all actions complete successfully

### 5.5 Activate Flows
1. Turn on each flow
2. Monitor initial runs
3. Check for errors
4. Adjust as needed

## Step 6: (Optional) Set Up Power Pages Portal

### 6.1 Create Power Pages Site
1. Navigate to Power Pages
2. Create new site
3. Select template or start from blank
4. Configure site settings

### 6.2 Configure Authentication
1. Set up Azure AD B2C (for authenticated access)
2. Configure anonymous access (if needed)
3. Set up user registration
4. Test authentication flows

### 6.3 Create Portal Pages
1. Create pages from `power-pages/portal-config.json`
2. Configure forms
3. Set up search functionality
4. Configure file uploads

### 6.4 Configure Permissions
1. Set entity permissions
2. Configure row-level security
3. Set up web roles
4. Test access

### 6.5 Customize and Publish
1. Apply branding
2. Customize styling
3. Test all pages
4. Publish site

## Step 7: Initial Configuration

### 7.1 Set Up Users
1. Import or create user records
2. Link to Azure AD users
3. Assign departments
4. Set manager relationships

### 7.2 Configure Approvers
1. Create approver records
2. Set up approval routing rules
3. Configure approval levels
4. Set amount thresholds (for purchase requests)

### 7.3 Set Up Status Records
1. Verify default status records exist
2. Add custom statuses if needed
3. Configure status colors
4. Set up status workflow

### 7.4 Test End-to-End
1. Submit test request
2. Verify approval routing
3. Test approval/rejection
4. Verify notifications
5. Check approval history

## Step 8: User Training and Rollout

### 8.1 Create Documentation
1. User guide (see `docs/user-guide.md`)
2. Training materials
3. FAQ document
4. Video tutorials (optional)

### 8.2 Conduct Training
1. Train end users
2. Train approvers
3. Train administrators
4. Provide support resources

### 8.3 Phased Rollout
1. Pilot with small group
2. Gather feedback
3. Make adjustments
4. Full rollout

## Troubleshooting

### Common Issues

#### Dataverse Tables Not Appearing
- Verify table creation completed
- Check environment selection
- Refresh browser
- Verify permissions

#### Flows Not Triggering
- Check flow status (should be On)
- Verify trigger conditions
- Check connection status
- Review flow run history

#### App Not Loading Data
- Verify data source connections
- Check security roles
- Verify row-level security
- Test with different user

#### Notifications Not Sending
- Verify email connection
- Check recipient email addresses
- Review flow run history
- Check spam folders

## Post-Setup Checklist

- [ ] All Dataverse tables created
- [ ] Relationships configured
- [ ] Security roles created and assigned
- [ ] Power Apps app published and shared
- [ ] Power Automate flows active
- [ ] Initial users configured
- [ ] Approvers set up
- [ ] Test requests submitted and approved
- [ ] Notifications working
- [ ] Documentation complete
- [ ] Users trained
- [ ] Support process established

## Next Steps

1. Monitor system usage
2. Gather user feedback
3. Make improvements
4. Add additional request types
5. Expand approval workflows
6. Integrate with other systems

