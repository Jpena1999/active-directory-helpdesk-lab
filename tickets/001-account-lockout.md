# Ticket #001: Account lockout (Closed)

- **Issue:** Jamie Carter (jcarter, HR) couldn't log in and had a meeting in 15 minutes.
- **Identity verified by:** Me (admin), using MFA (simulated).
- **Cause:** 5 failed login attempts reached the account lockout threshold.

## Steps taken
1. Verified Jamie's identity.
2. Confirmed the failed attempts with Jamie (simulated).
3. Checked Event ID 4740 in Event Viewer and Wazuh.
   - Time: 12/28/2026, 10:00:31 PM Eastern
   - Source computer: WIN-9HNASHPO29V
4. Unlocked the account.

## Resolution
Ran `Unlock-ADAccount jcarter` in PowerShell. Confirmed password is accepted and account is no longer locked. Interactive sign-in on the DC is blocked by design (error 1385).

## Prevention/follow-up
Jamie to use a company-approved password manager and check devices for old saved passwords.
