![Windows Logo](https://upload.wikimedia.org/wikipedia/commons/thumb/c/c7/Windows_logo_-_2012.svg/1024px-Windows_logo_-_2012.svg.png)

# Active Directory - Azure-active-directory-Installation

## Objectives
This project demonstrates the setup and configuration of an on-premises Active Directory environment within Azure virtual machines. It covers creating a virtual network, setting up domain controllers.

## Skills
- Azure Administration
- Active Directory Deployment
- Virtual Machine Configuration

## Environments and Technologies Used
- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop Connection
- Active Directory Domain Services
- Powershell

## Operating Systems Used
- Windows 10 Pro (21H2)
- Windows Server 2022

## Actions and Steps

### Step 1: Set Domain Controller VM's IP Address to Static
- Set the domain controller VM's IP address to static to ensure proper communication between VMs on the same virtual network.

- Navigate to the Azure portal and open the **Networking** tab on the domain controller VM.

- Select the **Network Interface** and go to the **IP Configurations** tab.

- Toggle the **IP Assignment** to **Static** and save changes.

- The static IP ensures the client VM can join the domain created later and serves as a reference for configurations.

### Step 2: Check Client VM Connectivity to Domain Controller
- Log in to the client VM and check connectivity to the domain controller using `ping -t` (domain controller private IP).

- Observe the connection.

- From Client-1, open PowerShell and run `ipconfig /all`

- Observe DNS output settings showing DC-1 private IP address

### Step 3: Install Active Directory Domain Services
- Open Server Manager on the domain controller VM.

- Click **Add Roles and Features** and proceed through the wizard:
  - Confirm the domain controller's private IP address.
  - Select **Active Directory Domain Services** in the Server Roles tab.
  - Click **Add Features**, then **Next**, and click **Install**.

- Promote the server to a domain controller:
  - In Server Manager, click the warning flag in the top-right corner.
  - Select **Promote this server to a domain controller**.
  - Choose **Add a new forest** and enter a domain name (e.g., tawannatest.com).
  - Set a domain password, click **Next** through the screens, and click **Install**.

### Important Note
- Log back into the domain controller VM using Remote Desktop Connection.
- Enter login credentials in the format: `domain.com\username` (e.g., `tawannatest.com\labuser`).
- Active Directory is now installed and ready for future configurations.
- The client VM can now join the newly created domain.