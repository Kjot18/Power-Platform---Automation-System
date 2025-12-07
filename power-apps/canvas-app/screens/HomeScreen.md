# Home Screen

Main navigation screen for the Business Process Automation app.

## Layout

### Header
- App Title: "Business Process Automation"
- User Profile Button (top right)
- Notifications Icon

### Navigation Cards
1. **Submit New Request**
   - Icon: Plus
   - Action: Navigate to NewRequestScreen
   - Color: Primary Blue

2. **My Requests**
   - Icon: List
   - Action: Navigate to RequestListScreen with filter "My Requests"
   - Shows count badge

3. **Pending Approvals**
   - Icon: Check Circle
   - Action: Navigate to RequestListScreen with filter "Pending Approvals"
   - Shows count badge (only visible if user has approval permissions)

4. **Request History**
   - Icon: History
   - Action: Navigate to RequestListScreen with filter "All"

### Quick Stats (if applicable)
- Total Requests (this month)
- Pending Approvals
- Completed Requests

## Controls

```powerfx
// Set CurrentUser on screen load
OnVisible = Set(CurrentUser, GetCurrentUser)

// Navigate to New Request
NewRequestButton.OnSelect = Navigate(NewRequestScreen, ScreenTransition.Fade)

// Navigate to My Requests
MyRequestsButton.OnSelect = Navigate(RequestListScreen, ScreenTransition.Fade, {FilterType: "MyRequests"})

// Navigate to Pending Approvals
PendingApprovalsButton.OnSelect = Navigate(RequestListScreen, ScreenTransition.Fade, {FilterType: "PendingApprovals"})
```

## Data Sources
- cr_users (for current user)
- cr_requests (for counts)

