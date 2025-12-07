# Power Apps Canvas App

## Overview

The Business Process Automation Canvas App provides an intuitive interface for employees to submit and manage business requests.

## App Structure

### Screens
1. **HomeScreen**: Main navigation hub
2. **RequestListScreen**: Browse and filter requests
3. **NewRequestScreen**: Create new requests
4. **RequestDetailScreen**: View and manage request details
5. **ApprovalScreen**: Approve/reject requests (for approvers)

### Components
- **RequestCard**: Reusable card for displaying request summaries
- **StatusBadge**: Visual status indicator with color coding
- **ApprovalButton**: Standardized approval action button

## Data Connections

### Dataverse Tables
- `cr_requests`: Main requests table
- `cr_users`: User information
- `cr_status`: Status definitions
- `cr_approvers`: Approval routing configuration
- `cr_approvalhistory`: Approval audit trail

## Key Features

### Request Submission
- Dynamic form based on request type
- File attachment support
- Validation and error handling
- Auto-assignment of requestor

### Request Management
- Real-time status updates
- Filter and search capabilities
- Approval workflow integration
- Comment and attachment management

### Approval Workflow
- Visual approval interface
- One-click approve/reject
- Comment requirements
- Delegation support

## Setup Instructions

1. **Create Canvas App**
   - Open Power Apps Studio
   - Create new Canvas App from blank
   - Name: "Business Process Automation - Request Portal"

2. **Add Data Sources**
   - Add Dataverse connection
   - Connect to tables: cr_requests, cr_users, cr_status, cr_approvers

3. **Import Screens**
   - Use the screen definitions in `screens/` folder
   - Implement controls as described

4. **Configure Variables**
   - Set up app-level variables
   - Configure CurrentUser lookup

5. **Connect Power Automate**
   - Add Power Automate flows as actions
   - Configure flow triggers

6. **Test and Publish**
   - Test all screens and workflows
   - Publish app
   - Share with users

## Customization

### Themes
- Primary Color: #0078D4 (Microsoft Blue)
- Success Color: #107C10 (Green)
- Warning Color: #FFAA44 (Orange)
- Error Color: #D13438 (Red)

### Responsive Design
- Optimized for tablet and mobile
- Adaptive layouts
- Touch-friendly controls

## Security

- Row-level security based on user roles
- Department-based filtering
- Approval permissions enforcement

