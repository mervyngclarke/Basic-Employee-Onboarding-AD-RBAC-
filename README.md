# Basic Employee Onboarding (AD)(RBAC)

## Problem Statement

* Northstar Medical Group is a fictional company that delegated identity management to a third-party MSP. As the company grew, inconsistent account organization and manual provisioning led to incorrect departmental placement and group memberships. These gaps made access difficult to manage and created potential HIPAA risks involving sensitive information.
## Solution Overview

* I built the NMG.com Active Directory domain and organized accounts into Finance, HR, IT, and Operations OUs. I created departmental Global Security groups and assigned 15 users directly to their corresponding groups, establishing a flat RBAC structure. Consistent usernames, UPNs, job titles, and department attributes made provisioning easier to verify. I also resolved a simulated support ticket by correcting Jane Cooper’s OU placement and group membership, then documented the changes with screenshots and a resolution report.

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
* Created four departmental OUs, four security groups, and 15 user accounts.
* Resolved ticket NMG-0047 and documented Jane Cooper’s corrected OU and group membership.

