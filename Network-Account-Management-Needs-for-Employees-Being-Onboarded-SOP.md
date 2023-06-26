# Network Account Management Needs for Employees Being Onboarded SOP

## Purpose:
The purpose of this SOP is to establish a set of guidelines for employees being onboarded in terms of network account management. This applies to both new employees and already existing employees who will either be transferred to a different department or employees who have advanced or are relegated to a new position. For already existing employees this would be to prevent privilege creep. 

## Scope:
This SOP applies to network configurations. 

## Responsibilities 
The IT and cybersecurity department is primarily responsible for implementing, following, reviewing, and updating this policy.

## Prerequisites:
HR Department processes new employees into the company and notifies the IT Department of a new employee or existing employee's information: name, position, department, and start date. 

## Procedure:
**1. New User Creation in ADAC**
- Add a new employee to Active Directory Administrative Center (ADAC). 
- Launch the Active Directory Administrative Center (ADAC) by searching for "Active Directory Administrative Center" in the Start menu or using the "dsa.msc" command in the Run dialog box.
- Once ADAC is open, navigate to the desired Organizational Unit (OU) where you want to create the new user. You can browse the directory structure on the left-hand side of the ADAC window.
- Right-click on the OU and select "New" -> "User" from the context menu.
- The "New Object - User" wizard will open. Provide the necessary details for the new user, including First name, Last name, User logon name, and Password. You can also configure other settings such as Group Membership, Profile, and more, as needed.
- Click "Next" and review the summary of the user account details.
- Click "Finish" to create the new user account. ADAC will create the user account in the specified OU.
- Optionally, you can further modify the user account properties by right-clicking on the user account and selecting "Properties."

**1.2 Modify Existing User in ADAC**
- Locate the user account you want to modify, and then right-click on it. A context menu will appear.
- From the context menu, select "Properties." A dialog box will open, displaying the properties of the selected user account.
- In the user account properties dialog box, you can make changes to various attributes such as General, Account, Profile, Organization, Telephones, - --- Address, and more, depending on the available attributes and your permissions.
- Navigate through the tabs and modify the desired properties according to your requirements. For example, you can change the user's name, password settings, group membership, email address, etc.
-Once you have made the necessary modifications, click the "OK" button to save the changes.

2. Apply Group Policy to New Employees
- On the domain controller or a computer with the Remote Server Administration Tools (RSAT) installed, open the Group Policy Management Console (GPMC)or you can access GPMC by clicking "Start," typing "Group Policy Management" in the search box, and selecting the appropriate result.
- Locate the Existing Group Policy. 
- Expand the forest and domain in the GPMC to find the existing Group Policy that you want to modify.
- Expand the domain, then navigate to "Group Policy Objects."
- Double-click on the desired Group Policy Object to open its properties and edit it.
- Edit the Group Policy 
- Within the Group Policy Management Editor, navigate to the policy setting that controls the membership of the group to which you want to add the user.
- The policy settings are located in either the "Computer Configuration" or "User Configuration" sections, depending on the target of the policy.
- Modify the Group Membership Policy by clicking on the policy setting.
- In the policy setting window, look for the option to specify the group membership, such as "Add users to a group" or "Restricted Groups." Then "Add" or Edit" to modify the group members. Be sure to click apply to finalize the changes. 
- The changes will be saved automatically within the GPO.
- Verify and test by logging in with the new user account and confirming that it has been added to the specified group.

Network Access and Connectivity:

Provide the new employee with a network connection, either wired or wireless, to ensure they have internet access and connectivity within the organization's network.
Configure the employee's device to connect to the organization's Wi-Fi network or assign an Ethernet port if applicable.
Ensure that the network connection is secure and compliant with the organization's network policies and protocols, such as VPN access for remote employees or guest network access for visitors.
Device Setup and Configuration:

Set up the employee's computer or device with the necessary operating system, software applications, and security tools.
Install and configure antivirus software, firewalls, and any other required security measures to protect the device and the network from potential threats.
Configure network printers or other peripheral devices the employee may require.

## References:

## Definitions:
**Privilege creep**: Refers to the gradual accumulation of excessive privileges or access rights granted to a user over time, often due to changes in job roles or responsibilities, leading to potential security risks and unauthorized access.

