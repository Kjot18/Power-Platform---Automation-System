# New Request Screen

Screen for creating new business requests.

## Layout

### Header
- Back Button
- Title: "Submit New Request"
- Save Button (disabled until form is valid)

### Form Fields

1. **Request Type** (Required)
   - Control: Dropdown
   - Options: IT Ticket, Leave Request, Purchase Request
   - OnChange: Show/hide relevant fields based on selection

2. **Title** (Required)
   - Control: Text Input
   - Max Length: 200 characters

3. **Description** (Required)
   - Control: Text Input (multiline)
   - Max Length: 2000 characters

4. **Priority** (Required)
   - Control: Dropdown
   - Options: Low, Normal, High, Urgent
   - Default: Normal

5. **Department** (Required)
   - Control: Dropdown
   - Options: IT, HR, Finance, Operations, Sales, Marketing
   - Default: Current User's Department

6. **Category** (Optional)
   - Control: Text Input
   - Visible based on Request Type

### Conditional Fields

#### For IT Tickets:
- **Category**: Hardware, Software, Network, Other
- **Urgency**: Low, Medium, High

#### For Leave Requests:
- **Leave Type**: Vacation, Sick Leave, Personal, Bereavement, Other
- **Start Date**: Date Picker
- **End Date**: Date Picker
- **Total Days**: Calculated field

#### For Purchase Requests:
- **Category**: Equipment, Software, Services, Supplies, Other
- **Amount**: Currency Input
- **Vendor**: Text Input
- **Justification**: Text Input (multiline)

### Attachments
- File Upload Control
- Multiple files supported
- Max file size: 10MB per file

### Submit Button
- Creates record in Dataverse
- Triggers Power Automate flow for approval routing
- Shows success message
- Navigates back to HomeScreen

## Power FX Formulas

```powerfx
// Calculate leave days
TotalDays = DateDiff(StartDatePicker.SelectedDate, EndDatePicker.SelectedDate, Days) + 1

// Validate form
FormValid = !IsBlank(RequestTypeDropdown.Selected) && 
           !IsBlank(TitleInput.Text) && 
           !IsBlank(DescriptionInput.Text) && 
           !IsBlank(PriorityDropdown.Selected)

// Submit request
SubmitButton.OnSelect = 
    Set(NewRequest, {
        cr_requesttype: RequestTypeDropdown.Selected,
        cr_title: TitleInput.Text,
        cr_description: DescriptionInput.Text,
        cr_priority: PriorityDropdown.Selected,
        cr_department: DepartmentDropdown.Selected,
        cr_requestor: CurrentUser,
        cr_status: LookUp(cr_status, cr_statuscode = "NEW"),
        cr_category: CategoryInput.Text,
        cr_amount: If(RequestTypeDropdown.Selected = "Purchase Request", AmountInput.Value, Blank()),
        cr_startdate: If(RequestTypeDropdown.Selected = "Leave Request", StartDatePicker.SelectedDate, Blank()),
        cr_enddate: If(RequestTypeDropdown.Selected = "Leave Request", EndDatePicker.SelectedDate, Blank()),
        cr_leavetype: If(RequestTypeDropdown.Selected = "Leave Request", LeaveTypeDropdown.Selected, Blank())
    });
    Patch(cr_requests, NewRequest);
    Notify("Request submitted successfully!", NotificationType.Success);
    Navigate(HomeScreen, ScreenTransition.Fade)
```

