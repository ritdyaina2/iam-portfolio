# Lab 01 — Employee Identity and Access Management

| Project Information | Details |
| --- | --- |
| Platform | Microsoft Entra ID |
| Environment | Simulated Enterprise |
| Organization | Apex Solutions (Fictional) |
| License | Microsoft Entra ID Free |
| Status | Completed |
| Focus | Identity Lifecycle Management, RBAC, Least Privilege |

## 1. Executive Summary

This project simulates how a company manages employee identities and access using Microsoft Entra ID.

The goal was to manage employee accounts from the time they join the company until they leave, assign access based on their department, give administrators only the permissions they need, and review audit logs to verify that changes were made correctly.

## 2. Business Scenario

Apex Solutions needs a central system to manage employee accounts and access across Human Resources, Finance, Information Technology, and Customer Support.

The company needs to make sure that:

- New employees receive the access they need to do their jobs.
- Employees who change departments do not keep access they no longer need.
- Employees who leave the company can no longer access company resources.
- Administrators only have the permissions needed for their responsibilities.
- Identity and access management activities are recorded to track who made changes.

## 3. Technical Skills Demonstrated

- Microsoft Entra ID administration
- User provisioning and account configuration
- Security group management
- Role-Based Access Control (RBAC)
- Principle of least privilege
- Joiner-Mover-Leaver (JML) lifecycle management
- Account disabling
- Group membership removal
- Session revocation
- Administrative audit log analysis

## 4. Identity Management Environment

I used a Microsoft Entra ID Free tenant as the centralized directory for managing employee identities, security groups, and administrative roles.

![Microsoft Entra ID tenant overview](screenshots/01-tenant-overview.png)

*Figure 1: Microsoft Entra ID directory environment before employee and group configuration.*

## 5. Employee User Provisioning

I provisioned four simulated employee accounts to represent different departments within the organization.

| Employee | Initial Department |
| --- | --- |
| Sarah Johnson | Human Resources |
| Michael Brown | Finance |
| James Wilson | Information Technology |
| Emily Davis | Customer Support |

![Employee user accounts](screenshots/02-user-provisioning.png)

*Figure 2: Provisioned employee identities within Microsoft Entra ID.*

### Employee Account Configuration

I configured employee identity attributes, including job title, department, company name, employee ID, employee type, and office location.

Maintaining accurate identity attributes supports employee administration and provides context for access management decisions.

![Employee account properties](screenshots/03-employee-properties.png)

*Figure 3: Employee account details configured for an HR Specialist.*

## 6. Departmental Security Groups

I created four departmental security groups to establish a structured approach to access management.

| Security Group | Purpose |
| --- | --- |
| SG-HR | Human Resources access assignments |
| SG-Finance | Finance access assignments |
| SG-IT | Information Technology access assignments |
| SG-CustomerSupport | Customer Support access assignments |

![Departmental security groups](screenshots/04-security-groups.png)

*Figure 4: Departmental security groups created in Microsoft Entra ID.*

### Group Membership Assignment

I assigned employees to security groups based on their departmental responsibilities.

This approach supports centralized access administration and reduces the need to manage access assignments individually.

![Employee security group membership](screenshots/05-group-membership.png)

*Figure 5: Sarah Johnson assigned to the Human Resources security group.*

The groups establish the foundation for group-based access management. Application and resource permissions were outside the scope of this lab.

## 7. Role-Based Access Control and Least Privilege

I assigned the Password Administrator role to James Wilson to simulate delegated IT support responsibilities.

Rather than granting Global Administrator privileges, I selected a more limited administrative role appropriate for password management tasks.

| Security Decision | Justification |
| --- | --- |
| Assign Password Administrator | Support authorized password reset responsibilities |
| Avoid Global Administrator | Prevent unnecessary administrative privileges |
| Use a built-in directory role | Delegate permissions through established RBAC controls |

![Password Administrator role assignment](screenshots/06-rbac-least-privilege.png)

*Figure 6: Password Administrator role assigned directly to the simulated IT employee.*

This configuration demonstrates the principle of least privilege by limiting administrative permissions to a defined operational responsibility.

## 8. Employee Identity Lifecycle Management

The employee lifecycle was managed using the Joiner-Mover-Leaver (JML) model.

### Joiner — Employee Onboarding

The onboarding process included:

1. Creating an employee identity.
2. Configuring employee account attributes.
3. Assigning departmental security group membership.
4. Assigning administrative privileges only where required.

The objective was to establish appropriate identity and access assignments when an employee joins the organization.

### Mover — Employee Department Transfer

Emily Davis transferred from Customer Support to Human Resources.

I removed her previous departmental group membership and assigned her to the Human Resources security group.

| Previous Assignment | New Assignment |
| --- | --- |
| SG-CustomerSupport | SG-HR |

![Updated departmental membership](screenshots/07-employee-transfer.png)

*Figure 7: Emily Davis assigned to the Human Resources security group.*

![Successful group removal audit event](screenshots/07a-previous-group-removal.png)

*Figure 8: Audit log recording successful group membership removal.*

[View group removal target evidence](screenshots/07b-group-removal-target.png)

Removing previous departmental assignments helps prevent privilege creep, where employees accumulate unnecessary access as their responsibilities change.

### Leaver — Employee Offboarding

Michael Brown was selected to simulate an employee leaving the organization.

The offboarding process included three separate security actions.

#### Action 1: Disable the Employee Account

I disabled the employee account to prevent new sign-ins.

![Disabled employee account](screenshots/08-account-disabled.png)

*Figure 9: Employee account status changed to Disabled.*

#### Action 2: Remove Departmental Group Membership

I removed Michael Brown from the Finance security group to eliminate that departmental access assignment.

![Finance group membership removal](screenshots/09-group-access-removal.png)

*Figure 10: Successful removal of the employee from SG-Finance.*

#### Action 3: Revoke Authentication Sessions

I revoked the employee's sessions to invalidate previously issued refresh tokens.

I reviewed the administrative audit logs and identified the successful Update StsRefreshTokenValidFrom Timestamp activity.

![Session revocation audit event](screenshots/09a-session-revocation.png)

*Figure 11: Successful refresh token validity timestamp update associated with session revocation.*

[View session revocation target evidence](screenshots/09b-session-revocation-target.png)

Session revocation helps prevent employees from continuing to access company resources. However, existing access tokens may still work until they expire, depending on how the application handles them.

## 9. Administrative Audit Log Review

I reviewed Microsoft Entra ID audit logs to verify administrative activities performed during the project.

The reviewed information included:

- Activity type
- Activity timestamp
- Activity category
- Operation status
- Affected identities and groups

![Administrative audit log](screenshots/10-iam-audit-logs.png)

*Figure 12: Successful security group creation recorded in Microsoft Entra ID audit logs.*

Audit logs provide visibility into administrative changes and support accountability, troubleshooting, security investigations, and compliance activities.

## 10. Security Risks Addressed

| Security Risk | Security Solution |
|---|---|
| Administrators having too many permissions | Assign only the permissions needed |
| Employees keeping unnecessary access | Remove previous department group memberships |
| Unauthorized sign-ins after an employee leaves | Disable the employee's account |
| Employees keeping access through security groups | Remove group memberships |
| Continued access through existing refresh tokens | Revoke active sessions |
| Administrative changes not being tracked | Review audit logs |

## 11. Project Outcomes

- Created four employee accounts in a simulated work environment.
- Created four security groups for different departments.
- Configured employee account details.
- Used role-based access control (RBAC) to assign password management permissions.
- Practiced employee onboarding, department transfers, and offboarding.
- Used audit logs to verify selected identity management actions.
- Documented the steps taken and explained the reasons behind security decisions.

## 12. Lessons Learned

This project helped me understand the importance of managing employee identities from the time they join a company until they leave, rather than just creating user accounts.

Key takeaways include:
- Authentication verifies who a user is, while authorization determines what they can access.
- Security groups make it easier to manage access for multiple users.
- Administrators should only have the permissions they need to perform their jobs.
- When employees change departments, their previous access should be reviewed and removed if no longer needed.
- Disabling accounts, removing group memberships, and revoking active sessions serve different security purposes.
- Audit logs help track and verify actions performed by administrators.

## 13. Future Enhancements

- Multi-factor authentication (MFA)
- Conditional Access policies
- Automated account creation and removal
- Regular reviews of employee access
- Privileged Identity Management (PIM)
- Managing user access to applications

These features will be explored in future IAM projects, depending on available licenses and lab resources.

---

## Project Disclaimer

This project was completed in a practice environment for learning purposes. All employee accounts and company scenarios are fictional. Sensitive information has been removed from screenshots to protect privacy.

This project demonstrates hands-on practice, not actual work experience in a production environment.

[Return to IAM Portfolio](../README.md)
