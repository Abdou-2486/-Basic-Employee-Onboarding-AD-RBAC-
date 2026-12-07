# Basic Employee Onboarding (AD)(RBAC)

## Problem Statement
NorthStar medical group is a mid-size healthcare organization with over 200 employees that has relied on a MSP to manage its Identity and access management for more than a decade. Over time, Inadequate Identity management, a lack of standardized procedures, inconsistence security policies and manual users account provisioning have created significant operational inefficiencies security vulnerabilities putting the company at HIPPA risk.
As a newly hire, I have been tasked to solve this problem. 

## Solution Overview
I designed and Implemented a Basic centralized Active Directory infrastructure using the NMG.com domain to modernize Northstar's identity and access management. The solution includes four Organizational Units (OUs) aligned with the company's departments, four security groups implementing Role-Based Access Control (RBAC), and 15 users accounts provisioned using standardized naming conventions and account attributes.
This Basic architecture strengthens security, simplifies administration, establishes a foundation for automated employee onboarding and offboarding, and supports HIPAA compliance requirements.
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
