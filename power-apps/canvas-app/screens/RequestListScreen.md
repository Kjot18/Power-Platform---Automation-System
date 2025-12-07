# Request List Screen

Screen for displaying and filtering requests.

## Layout

### Header
- Back Button
- Title: Dynamic based on filter ("My Requests", "Pending Approvals", "All Requests")
- Filter Button
- Refresh Button

### Filter Bar
- Search Box (search by title, description, request number)
- Request Type Filter (Dropdown)
- Status Filter (Dropdown)
- Priority Filter (Dropdown)
- Date Range Filter

### Request List
- Gallery Control
- Each item shows:
  - Request Number
  - Title
  - Request Type (with icon)
  - Status (colored badge)
  - Priority
  - Submitted Date
  - Current Approver (if applicable)
  - Action buttons (View, Edit if owner)

### Empty State
- Message: "No requests found"
- Button: "Create New Request"

## Power FX Formulas

```powerfx
// Filter requests based on context
FilteredRequests = Switch(
    FilterType,
    "MyRequests", Filter(cr_requests, cr_requestor.cr_userid = CurrentUser.cr_userid),
    "PendingApprovals", Filter(cr_requests, cr_approver.cr_userid = CurrentUser.cr_userid And cr_status.cr_statuscode = "PENDING"),
    "All", cr_requests
)

// Apply search filter
SearchedRequests = If(
    !IsBlank(SearchBox.Text),
    Filter(FilteredRequests, 
        cr_title = SearchBox.Text || 
        cr_description = SearchBox.Text || 
        cr_requestnumber = SearchBox.Text
    ),
    FilteredRequests
)

// Apply additional filters
FinalFilteredRequests = Filter(SearchedRequests,
    If(!IsBlank(RequestTypeFilter.Selected), cr_requesttype = RequestTypeFilter.Selected, true) &&
    If(!IsBlank(StatusFilter.Selected), cr_status.cr_statusid = StatusFilter.Selected.cr_statusid, true) &&
    If(!IsBlank(PriorityFilter.Selected), cr_priority = PriorityFilter.Selected, true)
)

// Gallery items
RequestGallery.Items = FinalFilteredRequests

// Navigate to detail
RequestCard.OnSelect = Set(SelectedRequest, ThisItem); Navigate(RequestDetailScreen, ScreenTransition.Fade, {Request: ThisItem})
```

