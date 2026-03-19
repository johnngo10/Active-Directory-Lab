# Active Directory User Management Lab (Windows Server + VirtualBox)

## 📌 Overview
Built and configured a virtualized Active Directory environment to simulate real-world IT support tasks. Practiced user account creation, password management, and group-based access control.

---

## 🛠️ Technologies Used
- Windows Server
- Active Directory Domain Services (AD DS)
- VirtualBox

---

## 👤 User Account Creation & Management

### 📸 Creating a New User Account
![Creating User](images/ad-user-creation.png)

**Description:**
Created a new user account in Active Directory using standard naming conventions. Configured user logon name to align with organizational practices.

---

### 🔐 Configuring User Password Settings
![Password Settings](images/password-settings.png)

**Description:**
Set initial password and enforced security settings, including requiring the user to change their password at first login.

---

### ✅ User Account Successfully Added
![User Created](images/user-created.png)

**Description:**
Verified that the new user account was successfully created and visible within the Active Directory Users and Computers console.

---

### 👥 Assigning User to Security Groups
![Group Membership](images/group-membership.png)

**Description:**
Added the user to appropriate security groups to manage access permissions and simulate role-based access control.

---

### 🖥️ Joining Client Machines to the Domain
![Client Domain Join](images/client-domain-join.png)

**Description:**
Configured client machines to join the Active Directory domain, enabling centralized authentication and management. Verified that users could log in with their domain credentials and access resources based on group membership.

**What I Learned:**
- How to connect Windows clients to a domain  
- How domain authentication works for users  
- How centralized management of users and permissions functions in a networked environment

---

## 🎯 Real-World Scenario: New Employee Onboarding
Simulated onboarding a new employee by:
- Creating a user account
- Assigning a temporary password
- Adding the user to relevant security groups

---

## 📚 What I Learned
- How to create and manage user accounts in Active Directory
- How to apply password policies and enforce security practices
- How group membership controls access to resources
- How to simulate real-world help desk tasks such as onboarding users

---

## 🚀 Next Steps
- Implement Group Policy Objects (GPOs)
- Simulate password resets and account lockouts
- Join client machines to the domain
