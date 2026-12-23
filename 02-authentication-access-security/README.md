# Lab 02 — Authentication and Access Security

**Platform:** Microsoft Entra ID P2  
**Environment:** Personal IAM Lab  
**Project Type:** Simulated Enterprise Environment  
**Status:** Completed

## Project Overview

In this project, I configured, tested, and troubleshot authentication and access security in Microsoft Entra ID.

The goal was to protect user accounts, prevent unauthorized access, help employees recover their accounts securely, and prevent administrators from being locked out.

## Technical Skills Demonstrated

- Multifactor Authentication (MFA)
- Microsoft Authenticator registration
- Self-Service Password Reset (SSPR)
- Group-based access management
- Conditional Access policies
- What If and report-only testing
- Emergency access accounts
- Administrative password reset
- Temporary Access Pass (TAP)
- MFA re-registration and recovery
- Session revocation
- Sign-in and audit log analysis
- Authentication troubleshooting

## 1. Self-Service Password Reset (SSPR)

I configured and tested SSPR to allow employees to reset their passwords without contacting the IT help desk.

**Result:** Audit logs confirmed that the password reset was successful.

![SSPR Verification](screenshots/01-sspr-verification.png)

**Business Value:** Reduces help desk tickets and allows employees to return to work faster.

## 2. Emergency Access Management

I created two emergency administrator accounts and a dedicated security group to help prevent administrative lockouts.

I configured Conditional Access exclusions and used the What If tool to check whether the policies would apply to emergency accounts.

![Emergency Access Exclusions](screenshots/02-emergency-access-exclusions.png)

**Security Consideration:** The Global Administrator roles were shown as eligible assignments. Permanent active assignments still need to be verified to ensure the accounts are ready for emergencies.

## 3. Conditional Access Policies

I created four Conditional Access policies to improve authentication security.

I started with a pilot group and report-only testing before enabling the policies.

| Policy | Purpose | Result |
|---|---|---|
| CA-001-Require-MFA-Pilot | Require MFA for pilot users | Verified |
| CA-002-Require-MFA-All-Users | Require MFA for targeted users | Verified |
| CA-003-Block-Legacy-Authentication | Block older authentication methods | Enabled; blocking not tested |
| CA-004-Block-Device-Code-Flow | Block device code authentication | Enabled; blocking not tested |

![Conditional Access Policies](screenshots/03-conditional-access-policies.png)

**Business Value:** Helps protect employee accounts and reduce unauthorized access.

## 4. Policy Enforcement and Testing

I reviewed sign-in logs to check whether the Conditional Access policies were working as expected.

**Result:** Both MFA policies were successfully applied during the recorded sign-in.

![MFA Policy Enforcement](screenshots/04-mfa-policy-enforcement.png)

I also reviewed an emergency account sign-in to check the policy exclusions.

**Result:** None of the four policies applied to the recorded emergency account sign-in.

![Emergency Access Validation](screenshots/05-emergency-access-validation.png)

**Business Value:** Helps protect user accounts while reducing the risk of administrative lockouts.

## 5. Authentication and Account Recovery

I practiced recovering a user account by performing the following tasks:

- Resetting the user's password.
- Creating a Temporary Access Pass.
- Requiring MFA re-registration.
- Revoking existing sessions.
- Registering Microsoft Authenticator again.

**Result:** Microsoft Authenticator was successfully registered during the recovery process.

![MFA Recovery](screenshots/06-mfa-recovery.png)

I reviewed the sign-in logs and confirmed a successful sign-in with an MFA requirement after recovery.

![MFA Recovery Verification](screenshots/07-mfa-recovery-verification.png)

**Business Value:** Helps IT teams restore employee access securely and reduce downtime.

## 6. Authentication Troubleshooting

I investigated a failed user sign-in using Microsoft Entra ID sign-in logs.

| Investigation | Finding |
|---|---|
| Issue | User unable to sign in |
| Error Code | 50057 |
| Root Cause | User account was disabled |
| Solution | Re-enabled the user account |
| Validation | Root cause confirmed; successful application access not independently verified |

![Sign-In Troubleshooting](screenshots/08-sign-in-troubleshooting.png)

**Business Value:** Helps IT teams identify authentication problems and restore employee access.

## Project Outcomes

- Successfully tested Self-Service Password Reset.
- Configured four Conditional Access policies.
- Verified MFA policy application through sign-in logs.
- Configured and evaluated emergency access exclusions.
- Practiced administrative password resets and session revocation.
- Completed MFA recovery and re-registration.
- Investigated a failed sign-in and identified its root cause.
- Gained hands-on experience with authentication security and account recovery.

## Security and Privacy

Sensitive account information and internal identifiers have been removed from the published screenshots.

This project was completed in a personal lab using simulated employee accounts. It demonstrates hands-on technical skills and does not represent professional enterprise employment.

---

[Return to IAM Portfolio](../README.md)
