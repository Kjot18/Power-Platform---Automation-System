# Power Pages Portal

Public-facing portal for the Business Process Automation System, allowing external users and employees to submit and track requests without requiring access to the main Power Apps application.

## Features

### Public Access
- Submit requests without authentication (optional)
- Track requests by request number
- View request status and history
- Download attachments

### Authenticated Access
- View personal request history
- Submit requests with pre-filled user information
- Receive email notifications
- Access detailed approval history

## Portal Pages

### 1. Home Page (`/`)
- Hero section with call-to-action buttons
- Feature overview
- Quick links to common actions

### 2. Submit Request (`/submit-request`)
- Dynamic form based on request type
- Conditional fields for different request types
- File upload support
- Validation and error handling

### 3. Track Request (`/track-request`)
- Search by request number
- View request details
- Check approval status
- View approval history

### 4. Request Details (`/request-details`)
- Complete request information
- Status timeline
- Approval history
- Attachments
- Comments (if enabled)

### 5. Request Confirmation (`/request-confirmation`)
- Success message
- Request number display
- Next steps guidance

### 6. My Requests (`/my-requests`)
- Personal request list (authenticated users only)
- Filter and search
- Status indicators
- Quick actions

## Setup Instructions

### Prerequisites
1. Power Pages license
2. Dataverse environment with tables created
3. Azure AD B2C (for authentication, optional)

### Step 1: Create Power Pages Site
1. Navigate to Power Platform Admin Center
2. Create new Power Pages site
3. Select template or start from blank
4. Configure site settings

### Step 2: Configure Authentication
1. **For Anonymous Access**:
   - Enable anonymous access in site settings
   - Configure permissions for anonymous users

2. **For Authenticated Access**:
   - Set up Azure AD B2C
   - Configure identity provider
   - Set up user registration

### Step 3: Create Portal Pages
1. Import page configurations from `portal-config.json`
2. Create each page using the configuration
3. Configure form fields and layouts
4. Set up conditional logic

### Step 4: Configure Data Sources
1. Connect to Dataverse tables
2. Set up entity permissions
3. Configure row-level security
4. Test data access

### Step 5: Customize Styling
1. Apply theme colors
2. Customize fonts and layouts
3. Add company branding
4. Test responsive design

### Step 6: Configure Web Templates
1. Create status badge template
2. Create request type icon template
3. Add custom CSS/JavaScript if needed

### Step 7: Test and Publish
1. Test all pages and forms
2. Verify authentication flows
3. Test file uploads
4. Verify notifications
5. Publish site

## Customization

### Forms
- Modify form fields in `portal-config.json`
- Add custom validation rules
- Configure conditional field visibility
- Customize submit actions

### Styling
- Update theme colors
- Modify CSS in site settings
- Add custom JavaScript
- Configure responsive breakpoints

### Permissions
- Configure entity permissions
- Set up row-level security
- Define field-level security
- Configure web role permissions

## Security Considerations

### Data Access
- Anonymous users can only create requests
- Authenticated users can view their own requests
- Approvers can view assigned requests (if configured)
- Admin users have full access

### File Uploads
- File size limits (10MB default)
- File type restrictions
- Virus scanning (if configured)
- Storage in Dataverse

### Authentication
- Email verification required
- Password complexity rules
- Account lockout policies
- Multi-factor authentication (optional)

## Integration

### Power Automate
- Trigger flows on form submission
- Send notifications
- Update request status
- Create approval records

### Power Apps
- Link to Canvas App (for internal users)
- Share data via Dataverse
- Unified user experience

### External Systems
- REST API endpoints
- Webhook integrations
- Third-party authentication
- Data export capabilities

## Monitoring

### Analytics
- Page views and traffic
- Form submission rates
- User engagement metrics
- Error tracking

### Performance
- Page load times
- Form submission times
- File upload performance
- API response times

## Troubleshooting

### Common Issues
1. **Form Not Submitting**: Check entity permissions
2. **Files Not Uploading**: Verify file size and type restrictions
3. **Authentication Errors**: Check Azure AD B2C configuration
4. **Data Not Displaying**: Verify row-level security settings

### Debug Tips
- Enable portal diagnostics
- Check browser console
- Review Dataverse audit logs
- Test with different user roles

## Best Practices

1. **User Experience**
   - Keep forms simple and intuitive
   - Provide clear error messages
   - Show progress indicators
   - Mobile-responsive design

2. **Security**
   - Implement proper authentication
   - Use row-level security
   - Validate all inputs
   - Sanitize file uploads

3. **Performance**
   - Optimize page load times
   - Minimize data queries
   - Cache static content
   - Use CDN for assets

4. **Maintenance**
   - Regular security updates
   - Monitor performance
   - Collect user feedback
   - Update documentation

