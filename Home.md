# Microsoft 365 Usage Reports PowerShell Module

## Overview

This PowerShell script exports the Microsoft 365 usage reports using the [*Microsoft Graph API*](https://docs.microsoft.com/en-us/graph/overview?view=graph-rest-1.0) and [*ExchangeOnlineManagement PowerShell Module*](https://www.powershellgallery.com/packages/ExchangeOnlineManagement). The results are saved locally and can also be sent by email.

The reports that can be exported using this script are:

- Assigned Licenses Report Count
  - Exchange
  - SharePoint
  - OneDrive
  - Skype for Business
  - Teams
  - Yammer
- Microsoft 365
  - Users
  - Activations
- Exchange Reports
  - Mailbox Status (Active/Inactive)
  - Mailbox Provisioning (Created/Deleted)
  - Mailbox Quota
  - Email App Usage
  - Office 365 Groups Provisioning
  - Mail Traffic (Inbound/Outbound)
  - Spam and Malware Detection (Count)
  - ATP Mail Detection (ATP Safe Links, ATP Safe Attachments)
  - Top 10 Mail Senders
  - Top 10 Mail Recipients
  - Top 10 Spam Recipients
  - Top 10 Malware Recipients
  - Top 10 Malware Detected
- SharePoint Reports
  - Total, Active, Inactive Sites
  - Storage Used (Tenant)
- OneDrive Reports
  - Total, Active, Inactive Sites
  - Storage Used (Tenant)
- Microsoft Teams
  - Total Users
  - Active Users
  - Inactive Users
  - Guest Users
  - Total 1:1 Calls
  - Total Channel Messages
  - Total Private Chat Messages
  - Total Meetings
  - Total Audio Duration (minutes)
  - Total Video Duration (minutes)
  - Total Screen Sharing Duration (minutes)
  - Device Usage Distribution

## Requirements

- A registered Azure AD (OAuth) App with the following settings:

  > Annex: [*Register a New Azure AD App*](#register-a-new-azure-ad-app)

  - **API**: *Microsoft Graph*
    - **Permission Type**: *Application*
    - **Permission(s)**:
      - `Reports.Read.All` - For reading the usage reports.
      - `Directory.Read.All` - For getting the deleted Microsoft 365 Groups and users.
      - `Mail.Send` - For sending the report by email.
  - **API**: *Office 365 Exchange Online*
    - **Permission Type**: *Application*
    - **Permission(s)**:
      - `Exchange.ManageAsApp` - Exchange Online app-only access.
- Windows PowerShell or PowerShell 7+.
- A new or existing Exchange Online mailbox to use as the report email sender. This can be a shared mailbox without a license.
- The [*ExchangeOnlineManagement PowerShell Module*](https://www.powershellgallery.com/packages/ExchangeOnlineManagement/)
- The [Microsoft Graph PowerShell Module](https://learn.microsoft.com/en-us/powershell/microsoftgraph/get-started?view=graph-powershell-1.0)