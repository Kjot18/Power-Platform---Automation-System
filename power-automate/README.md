# Power Automate Flows

This directory contains Power Automate flow definitions for the Business Process Automation System.

## Flows

### 1. Approval Workflow (`approval-workflow.json`)
**Trigger**: When a request is created or modified in Dataverse

**Functionality**:
- Automatically routes requests to appropriate approvers based on:
  - Request type
  - Department
  - Approval level
  - Amount (for purchase requests)
- Handles multi-level approvals
- Updates request status
- Creates approval history records
- Sends notifications to approvers

**Key Actions**:
- Determine approver based on routing rules
- Update request with approver assignment
- Create approval history entries
- Route to next approver if multi-level approval required
- Mark as fully approved when all levels complete

### 2. Email Notification (`email-notification.json`)
**Trigger**: When request status changes

**Functionality**:
- Sends email notifications based on status:
  - **NEW**: Confirmation to requestor
  - **PENDING**: Notification to approver
  - **APPROVED**: Confirmation to requestor
  - **REJECTED**: Notification with reason to requestor
  - **Other**: Status update notification

**Key Actions**:
- Determine recipients based on status
- Format email content dynamically
- Send via Office 365 Outlook connector

### 3. Teams Notification (`teams-notification.json`)
**Trigger**: When high-priority requests are created or status changes

**Functionality**:
- Posts messages to Teams channels for high-priority requests
- Sends adaptive cards to approvers for pending requests
- Includes action buttons (Approve/Reject) in cards

**Key Actions**:
- Check request priority
- Post to Teams channel (for High/Urgent priority)
- Send adaptive card to approver (for pending requests)

### 4. Reminder Notification (`reminder-notification.json`)
**Trigger**: Daily recurrence (runs every 24 hours)

**Functionality**:
- Finds requests pending for more than 2 days
- Sends reminder emails to approvers
- Sends Teams notifications for requests pending more than 3 days

**Key Actions**:
- Query pending requests older than 2 days
- Calculate days pending
- Send reminder emails
- Send Teams notifications for long-pending requests

## Setup Instructions

### Prerequisites
1. Power Automate license
2. Connections configured:
   - Dataverse (Common Data Service)
   - Office 365 Outlook
   - Microsoft Teams

### Import Flows

1. **Open Power Automate**
   - Navigate to https://make.powerautomate.com
   - Select your environment

2. **Import Each Flow**
   - Click "My flows" → "Import"
   - Upload the JSON file
   - Configure connections:
     - Select existing connections or create new ones
     - Map to your Dataverse environment
     - Configure Teams team/channel IDs

3. **Configure Flow Settings**
   - Update connection references
   - Set Teams team and channel IDs (for Teams flows)
   - Configure recurrence schedule (for reminder flow)
   - Test each flow

4. **Activate Flows**
   - Turn on each flow after testing
   - Monitor flow runs in the analytics dashboard

## Flow Dependencies

```
Request Created/Modified
    ↓
Approval Workflow
    ↓
Email Notification
    ↓
Teams Notification (if high priority)
    ↓
Reminder Notification (daily check)
```

## Customization

### Approval Routing Rules
Modify the `Determine_approver` action in `approval-workflow.json` to:
- Add custom routing logic
- Include amount thresholds
- Add category-based routing
- Implement parallel approvals

### Notification Templates
Customize email and Teams message templates:
- Update HTML email templates
- Modify adaptive card layouts
- Add company branding
- Include custom fields

### Reminder Thresholds
Adjust reminder timing:
- Change days pending threshold
- Modify recurrence frequency
- Add escalation rules

## Testing

### Test Scenarios
1. **New Request Submission**
   - Submit a new request
   - Verify approver assignment
   - Check email notifications

2. **Approval Process**
   - Approve a request
   - Verify status update
   - Check notification delivery

3. **Rejection Process**
   - Reject a request
   - Verify status and reason
   - Check notification delivery

4. **Multi-Level Approval**
   - Submit request requiring multiple approvals
   - Verify routing to each level
   - Check completion handling

5. **Reminder Flow**
   - Create test request pending > 2 days
   - Verify reminder delivery
   - Check Teams notification for > 3 days

## Monitoring

- **Flow Analytics**: Monitor success/failure rates
- **Run History**: Review individual flow runs
- **Error Handling**: Set up alerts for flow failures
- **Performance**: Monitor flow execution times

## Troubleshooting

### Common Issues
1. **Connection Errors**: Verify all connections are active
2. **Permission Errors**: Check Dataverse security roles
3. **Email Not Sending**: Verify Office 365 connection
4. **Teams Notifications Failing**: Check Teams connection and permissions

### Debug Tips
- Enable flow run history
- Check action outputs
- Review error messages
- Test individual actions

