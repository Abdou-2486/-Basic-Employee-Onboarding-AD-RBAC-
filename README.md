# Basic Employee Onboarding (AD)(RBAC)

## Problem Statement
NorthStar medical group is a mid-size healthcare organization with over 200 employees that has relied on a MSP to manage its IT infrastructure for more than a decade. Over time, Inadequate IT management, a lack of standardized procedures, inconsistence security policies and manual users account provisioning have created significant operational inefficiencies security vulnerabilities putting the company at HIPPA risk.
As a newly hire, I have been tasked to solve this problem. 

## Solution Overview
To overcome this problem, I have built from scratch a new active directory with a Domaine NMG.com to centralized identity and access management.
Then I created 4 Organization Units (OU) to Matches all 4 NorthStar departments to logically organized Users according to their department. Then I created 4 security groups attached to each OU to standardize access management across the company. Then I have provisioned  15 users accounts using consistent naming conventions and standardized attributes including UPN and SAMAccountName respecting the RBAC principle. This system will automate future onboarding and offboarding processes of employee and therefore enabling the company to meet HIPPA security requirements.

## Video Walkthrough
[Add your video walkthrough link placeholder here. You will record this tomorrow and update this link so visitors can see a live demonstration of your lab environment.]

## Tools Used
* Windows Server
* Active Directory Domain Services
* VirtualBox
* UTM
* RBAC
* GitHub

## Project Timeline
* Day 1: Domain creation and domain controller promotion
* Day 2: Organizational unit and security group design
* Day 3: User provisioning and RBAC implementation
* Day 4: Incident response and resolution (NMG-0047)
* Day 5: Documentation and case study packaging

## Key Accomplishments
* Built NMG.com domain from scratch
* Designed department-based OU structure (Finance, HR, IT, Operations).
* Implemented RBAC with security groups mapped to each department.
* Diagnosed and resolved a multi-cause access issue (wrong OU + missing group membership).
* Documented full incident resolution with root cause analysis.
* Built consistent, automate, scalable users account provisioning processes.
* Help Northstar to meet HIPAA security requirements.
