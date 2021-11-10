# Security/Privacy Proposal

## Protecting the Data

### Multi-Factor Authentication (MFA)
Setting up MFA for OHA users, we can choose to have users respond to a notification from the Salesforce Authenticator mobile app or enter a code they get from a security token to access their account. MFA adds an extra layer of protection so that even if a user’s credentials are compromised, the user’s account can still be protected.
### Restricting IP Ranges
For an additional layer of access security, we can require users to log in to Salesforce from an IP address in an approved range of addresses. This usually means the addresses that belong to your corporate virtual private network (VPN). The goal of this control is to prevent anyone who tries to log in from outside the designated range of addresses from getting in. By combining MFA login requirements with IP address range restrictions, we are adding two additional layers of security to protect our Salesforce accounts from malicious actors. Trusted IP address ranges can be adjusted org-wide or for specific user profiles.

If you would like access to our Salesforce instance, please attempt to login at
https://hiapo42-dev-ed.my.salesforce.com/

username: teamuser@purplemaia.org
password: Hi@po$2021

In all likelihood, your IP address will not be within the acceptable range of addresses allowed to access this particular org or instance. Please Slack "@Keahi Selhorst" and we will respond promptly with a verification code needed to log in with System Administrator privileges. Mahalo

### Data Encryption
Platform Encryption gives the data a whole new layer of security while preserving critical platform functionality. The selected data is encrypted at rest using an advanced key derivation system.

## Secure Identity and Access Management

### Registration/Email Confirmation
By having potential website visitors register and confirm a valid email, we can assign those visitors special permissions and visibility standards to better communicate the status of cases in progress and to track previous inquiries and conversation histories.

### Profile/User Access
Permissions and Permission sets can be assigned to groups, users, and/or specific profiles within an organization. Proper management of user access gives users precise windows in which to create, edit, read, and delete data at all levels, including the field, object, and file organizational level.

