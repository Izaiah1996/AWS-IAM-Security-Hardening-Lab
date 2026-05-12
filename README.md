# AWS-IAM-Security-Hardening-Lab
This project focused on implementing and testing identity and Access Management (IAM) security controls inside AWS. The goal was to simulate how organizations manage users, groups, permissions, password policies, and least-privilege access in a cloud environment.

The lab demonstrated core cloud security concepts including:

Role-Based Access Control (RBAC)
Principle of Least Privilege
IAM Policy Management
Explicit Deny Policies
Access Validation using the IAM Policy Simulator
Password Policy Hardening
Objectives
Create IAM users and groups
Assign permissions using AWS managed policies
Create custom IAM policies
Apply least-privilege access controls
Test and validate permissions using the IAM Policy Simulator
Configure account password security settings
Understand how AWS IAM handles allow vs explicit deny logic
Technologies Used
Amazon Web Services (AWS)
AWS IAM
IAM Policy Simulator
AWS Managed Policies
Custom IAM Policies
Skills Demonstrated
Cloud Identity & Access Management
User and Group Administration
IAM Policy Configuration
AWS Security Hardening
Access Control Validation
Security Documentation
Principle of Least Privilege
Policy Troubleshooting
Environment Setup
AWS Free Tier Account
AWS IAM Console
Browser-based AWS Management Console
Lab Walkthrough


Step 1 — Accessed AWS IAM Dashboard

Logged into the AWS Console and opened the IAM service dashboard.

Actions Performed
Navigated to IAM
Reviewed security recommendations
Reviewed root account security warnings
Explored IAM resources section

<img width="989" height="565" alt="Screenshot 2026-05-12 152637" src="https://github.com/user-attachments/assets/a38bdc07-cc3b-47e7-b8cd-27386741b377" />



Step 2 — Created IAM User Groups

Created multiple IAM groups to simulate different organizational roles.

Groups Created
Admins
Developers
ReadOnly
Purpose

This simulated Role-Based Access Control (RBAC) by separating permissions based on job function.

<img width="1365" height="582" alt="Screenshot 2026-05-12 144629" src="https://github.com/user-attachments/assets/98ab341c-619e-4844-88d5-d91131974c69" />



Step 3 — Created IAM Users

Created multiple IAM users and assigned them to appropriate groups.

Users Created
admin-user
dev-user
analyst-user
Group Assignments
User	Group
admin-user	Admins
dev-user	Developers
analyst-user	ReadOnly
Skills Learned
IAM user lifecycle management
Group-based permission assignment
Organizational access separation

<img width="1363" height="584" alt="Screenshot 2026-05-12 145117" src="https://github.com/user-attachments/assets/fed8bccd-ac56-4d33-a0f9-d9e094dc2d9e" />

Step 4 — Attached Managed Policies

Attached AWS managed policies to groups.

Policies Used
Group	Policy
Admins	AdministratorAccess
Developers	PowerUserAccess
ReadOnly	ReadOnlyAccess
Concepts Learned
Managed vs custom policies
Permission inheritance through groups
Access segmentation

<img width="1363" height="583" alt="Screenshot 2026-05-12 145545" src="https://github.com/user-attachments/assets/5e535daa-e88b-4bc2-9f04-9629e53c90fd" />

Step 5 — Configured Password Security Policy

Configured account-level IAM password security settings.

Security Controls Enabled
Minimum password length: 12 characters
Uppercase requirement
Lowercase requirement
Number requirement
Special character requirement
Password reuse prevention
Allow users to change their own passwords
Security Impact

These controls improved overall account security posture and reduced weak credential risk.

<img width="1040" height="504" alt="Screenshot 2026-05-12 150042" src="https://github.com/user-attachments/assets/b0035aca-2bf8-49ad-adae-b5b50c0129d2" />

Step 6 — Tested Permissions with IAM Policy Simulator

Used the AWS IAM Policy Simulator to validate permissions assigned to users and groups.

Initial Testing

While testing permissions, some actions were unintentionally still allowed due to inherited permissions from AWS managed policies.

This required:

reviewing effective permissions
identifying inherited access from PowerUserAccess
refining custom policy logic
retesting permissions until the intended deny behavior worked correctly

<img width="1364" height="634" alt="Screenshot 2026-05-12 151337" src="https://github.com/user-attachments/assets/c3c29e65-67e3-422d-a089-e602606f5534" />

Step 7 — Created Custom IAM Policies

Created custom IAM policies to better enforce least-privilege access controls.

Custom Policies Created
CustomS3ReadOnly
DenyS3BucketDeletion
Purpose

The custom policies restricted dangerous S3 actions while still allowing approved access.

Skills Learned
Writing custom IAM policies
Understanding policy precedence
Restricting high-risk actions
Refining access controls through testing

<img width="1365" height="550" alt="Screenshot 2026-05-12 151708" src="https://github.com/user-attachments/assets/58144383-1ed7-4387-ad57-94f5fdf3cd12" />

Step 8 — Validated Explicit Deny Behavior

Retested permissions after applying refined custom policies.

Final Results
S3 bucket listing = Allowed
S3 bucket deletion = Denied
Security Principle Demonstrated

AWS explicit deny policies override allow permissions, even when broader permissions already exist through managed policies.

This was validated using the IAM Policy Simulator.

<img width="1365" height="638" alt="Screenshot 2026-05-12 151831" src="https://github.com/user-attachments/assets/520f9416-b5c8-4c25-8c8f-1bf5b58f7158" />

Key Security Concepts Learned:

Principle of Least Privilege

Users should only receive the minimum permissions necessary to perform their job functions.

Role-Based Access Control (RBAC)

Permissions were assigned to groups instead of individual users for scalable access management.

Explicit Deny Precedence

AWS always prioritizes explicit deny statements over allow permissions.

Permission Troubleshooting

Inherited permissions from managed policies can create unexpected access behavior that must be identified and corrected.

IAM Validation & Testing

The IAM Policy Simulator is critical for validating real-world permission behavior before deploying changes into production environments.

Challenges Encountered:

Understanding AWS policy inheritance
Learning managed vs custom policy behavior
Navigating IAM Policy Simulator logic
Troubleshooting unexpected allowed permissions
Refining deny policies until intended behavior was achieved
Outcomes

By completing this lab, I gained hands-on experience with:

AWS IAM administration
Cloud security hardening
Access management
Permission troubleshooting
IAM policy validation
Security policy refinement
Future Improvements

Potential future expansions for this lab:

Enable MFA for IAM users
Configure IAM roles
Integrate CloudTrail logging
Add S3 bucket policies
Explore AWS Organizations
Build cross-account access scenarios
