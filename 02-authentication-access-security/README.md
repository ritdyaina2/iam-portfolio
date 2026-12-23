# Lab 02 — Authentication and Access Security

**Platform:** Microsoft Entra ID P2  
**Environment:** Personal IAM Lab  
**Project Type:** Simulated Enterprise IAM Implementation  
**Status:** Completed

## Project Overview

This project demonstrates the implementation, validation, and troubleshooting of authentication and access security controls in Microsoft Entra ID.

The objective was to strengthen identity security, reduce unauthorized access, support secure account recovery, and minimize the risk of administrative lockout.

## Technical Skills Demonstrated

- Multifactor Authentication (MFA)
- Microsoft Authenticator registration
- Self-Service Password Reset (SSPR)
- Group-based access management
- Conditional Access policy administration
- What If and report-only policy evaluation
- Emergency access account configuration
- Administrative password reset
- Temporary Access Pass (TAP)
- MFA re-registration and recovery
- Session revocation
- Sign-in and audit log analysis
- Authentication troubleshooting

## 1. Self-Service Password Reset

Configured and tested self-service password reset to allow users to recover their accounts without relying entirely on IT support.

**Verified Result:** Audit logs confirmed a successful self-service password reset.

![SSPR Verification](screenshots/01-sspr-verification.png)

**Business Value:** Reduces password-related help desk requests and supports employee productivity.

## 2. Emergency Access Management

Created two emergency administrator accounts and a dedicated security group to reduce the risk of administrative lockout.

Configured Conditional Access exclusions and evaluated policy applicability using the What If tool.

![Emergency Access Exclusions](screenshots/02-emergency-access-exclusions.png)

**Security Consideration:** Permanent active Global Administrator assignments require additional verification. Eligible role assignments alone do not establish emergency access readiness.

## 3. Conditional Access Implementation

Implemented a staged Conditional Access deployment using pilot groups, report-only evaluation, and policy enforcement.

| Policy | Purpose | Validation |
|---|---|---|
| CA-001-Require-MFA-Pilot | Require MFA for pilot users | Verified |
| CA-002-Require-MFA-All-Users | Require MFA across the targeted user population | Verified |
| CA-003-Block-Legacy-Authentication | Block legacy authentication | Enabled; enforcement not tested |
| CA-004-Block-Device-Code-Flow | Block device code authentication flow | Enabled; enforcement not tested |

![Conditional Access Policies](screenshots/03-conditional-access-policies.png)

## 4. Policy Enforcement and Validation

Reviewed sign-in logs to verify the application of Conditional Access policies.

**Verified Result:** Both MFA policies were successfully applied during the recorded sign-in.

![MFA Policy Enforcement](screenshots/04-mfa-policy-enforcement.png)

Reviewed an emergency account sign-in to evaluate policy exclusions.

**Verified Result:** None of the four Conditional Access policies applied to the recorded emergency account sign-in.

![Emergency Access Validation](screenshots/05-emergency-access-validation.png)

## 5. Authentication Recovery

Performed administrative account recovery tasks, including password reset, Temporary Access Pass, MFA re-registration, and session revocation.

**Verified Result:** Microsoft Authenticator was successfully registered during the recovery exercise.

![MFA Recovery](screenshots/06-mfa-recovery.png)

Reviewed sign-in logs to validate authentication following recovery.

![MFA Recovery Verification](screenshots/07-mfa-recovery-verification.png)

**Business Value:** Supports secure restoration of employee access while reducing account recovery risks.

## 6. Authentication Troubleshooting

Investigated a failed sign-in using Microsoft Entra ID sign-in logs.

| Investigation | Finding |
|---|---|
| Issue | User unable to sign in |
| Error Code | 50057 |
| Root Cause | User account disabled |
| Remediation | Account re-enabled |
| Validation | Root cause confirmed; application access not independently verified |

![Sign-In Troubleshooting](screenshots/08-sign-in-troubleshooting.png)

## Project Outcomes

- Verified successful self-service password reset.
- Validated MFA policy application through sign-in logs.
- Evaluated emergency access policy exclusions.
- Completed MFA recovery and re-registration.
- Investigated and identified the cause of a failed sign-in.
- Practiced secure authentication administration and account recovery.

## Security and Privacy

All published screenshots have been sanitized to protect sensitive account information and internal identifiers.

This project was completed in a personal lab environment using simulated employee accounts. It does not represent production enterprise employment.

---

[Return to IAM Portfolio](../README.md)
