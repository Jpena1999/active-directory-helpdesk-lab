# Ticket #002: New-hire onboarding (Pending follow-up)

- **Issue:** Morgan Lee starts Monday in Sales and needs an account with access to the Sales shared folder.
- **Request approved by:** Alex, Sales Manager

## Steps taken
1. Created the Sales OU and security group.
2. Created `mlee` with a temporary password, to be changed at first logon.
3. Added `mlee` to the GG_Sales group.
4. Gave GG_Sales Change (share) and Modify (NTFS) on `C:\Shares\Sales`.
5. Removed general Users access.
6. Verified group membership in PowerShell.

## Resolution
Account and group-based access are ready for Monday.

## Follow-up
On 1/4, confirm Morgan can sign in, change the password and save a file in the Sales folder.
