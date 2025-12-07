# Request Detail Screen

Screen for viewing and managing individual request details.

## Layout

### Header
- Back Button
- Request Number (prominent)
- Status Badge (colored)
- More Actions Menu (if user has permissions)

### Request Information Section
- **Request Type**: Badge with icon
- **Title**: Large text
- **Description**: Expandable text area
- **Priority**: Badge
- **Department**: Text
- **Category**: Text (if applicable)

### Requestor Information
- Name
- Email
- Department
- Submitted Date

### Request-Specific Details

#### IT Tickets:
- Category
- Urgency
- Assigned To (IT staff)

#### Leave Requests:
- Leave Type
- Start Date
- End Date
- Total Days
- Remaining Balance (if available)

#### Purchase Requests:
- Amount
- Vendor
- Justification
- Budget Code (if applicable)

### Approval Section
- Current Status
- Current Approver (with avatar)
- Approval History (expandable timeline)
- Approval Comments

### Actions Section

#### For Requestor:
- Edit (if status allows)
- Cancel (if status allows)
- View Attachments
- Download PDF

#### For Approver:
- Approve Button
- Reject Button
- Request More Info Button
- Delegate Button

### Attachments Section
- List of attached files
- Download buttons
- Upload new attachments (if allowed)

### Comments Section
- Timeline of comments
- Add new comment (if allowed)

## Power FX Formulas

```powerfx
// Load request details
OnVisible = Set(SelectedRequest, Param("Request"))

// Check if user is approver
IsApprover = SelectedRequest.cr_approver.cr_userid = CurrentUser.cr_userid

// Check if user is requestor
IsRequestor = SelectedRequest.cr_requestor.cr_userid = CurrentUser.cr_userid

// Check if can edit
CanEdit = IsRequestor && SelectedRequest.cr_status.cr_statuscode = "NEW"

// Approve action
ApproveButton.OnSelect = 
    Patch(cr_requests, SelectedRequest, {
        cr_status: LookUp(cr_status, cr_statuscode = "APPROVED"),
        cr_approvalcomments: ApprovalCommentsInput.Text
    });
    // Trigger Power Automate flow
    'Power Automate'.StartApprovalWorkflow.Run(SelectedRequest.cr_requestid);
    Navigate(RequestListScreen, ScreenTransition.Fade)

// Reject action
RejectButton.OnSelect = 
    Patch(cr_requests, SelectedRequest, {
        cr_status: LookUp(cr_status, cr_statuscode = "REJECTED"),
        cr_rejectionreason: RejectionReasonInput.Text
    });
    'Power Automate'.StartApprovalWorkflow.Run(SelectedRequest.cr_requestid);
    Navigate(RequestListScreen, ScreenTransition.Fade)
```

