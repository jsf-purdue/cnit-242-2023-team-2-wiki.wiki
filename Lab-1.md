## Windows Server 2019 Installation

These steps are for installing Window Server 2019, on all applicable machines, using a pre-loaded media device. After completion, the server manager application will be accessible. 

 1. Plug the installation media into a USB port on the computer.

 2. Press F12 repeatedly after turning on the computer until the one-time boot menu appears.

 3. Select the UEFI USB device.

 4. When the menu appears select "Windows Server 2019" and make sure Language, time, and input method are set properly.

 5. Select "Next" then "Install Now."

 6. When asked to select a version select the "Windows Server 2019 Standard Evaluation (Desktop Experience)" and select "Next."

 7. Accept the License Terms and select "Next" to proceed.

 8. Select the Custom installation and select "Next" to continue.

 9. Delete all the partitions by selecting each partition and clicking the "Delete" button.

 10. Select the desired installation location and select "Next."

 11. The installation should begin, and the computer will restart when the installation finishes.

## Password

You will be required to set up an Administrator account. The National Institute of Standards and Technology (NIST) provides guidelines for length, integrity, and policy, that can be used to help you create a secure password for each account.

 1. After Windows Server 2019 finishes installing, it will go through the Out of Box Experience (OOBE) and prompt to set the Administrator password.

 2. Set a secure Administrator password.
     * Check password strength at https://www.security.org/how-secure-is-my-password/

 3. Select "Finish" to confirm administrator password and exit OOBE.

 4. After the installation is finished, use Ctrl + Alt + Delete to start the process of signing in.

 5. The screen will display the Administrator user and will require the set password to login.

## Network Configuration

A network connection must be established before the machines can reach the internet and each other. In this situation, Purdue University has established specific port and IP configurations.

 1. To start configuring the network open windows search and search for "Control Panel."

 2. Click on "Network and Internet" | "Network and Sharing Center" | "Change Adapter Settings."

 3. Then select the active Ethernet port and right click the active Ethernet port.

 4. Select "Properties" and double click "Internet Protocol Version 4 (TCP/IPv4)"

 5. Click "Use the following IP Address" and enter the information based off the configuration sheet and select "OK."

## Change Computer Name

Computer names are required to establish an identity for each machine. The steps below show how to change the default name to the required format. _This must be performed before the domain controller setup process._

 1. Right click on the windows icon on the tool bar and select "System."  

 2. The "about" section in settings opens.  

 3. Select "Rename this PC." 

 4. Enter the name based off the prompt GXXSRVYY, where XX is group number and YY is computer number.

 5. Select "Next" then "Restart Now" to apply the name.

 6. Repeat the steps for all the computers.

## Active Directory Installation

Using an active directory makes it easier for administrators and users to find information stored on the network. The following steps show how to install this system.

 1. Open Server Manager and select "Add roles and features."

 2. Select "Role-based or feature-based installation" and select "Next."

 3. Select the desired server to download Active Directory Domain Services.

 4. Check the "Active Directory Domain Services" box and continue to "Features."

 5. Check "Remote Server Administration Tools" box and the "Role Administration Tools" box.

 6. Select "Next" | "Install."

## Domain Controller Setup

At this time, the machines should be able to be connected to one another. One server must be set up as a domain controller. This server will be responsible for verifying users and authenticating requests on this network. _Ensure that the computer name is in the proper format for completing this section._

 1. Open Server Manager and click on the flag icon to pop up a menu.  

 2. Select "Promote this server to a domain controller." 

 3. In "Deployment Configuration" check "Add a new domain to an existing forest" and provide the forest domain name and the new child domain name.  

 4. Use the forest domain’s administrator account to set up the child domains. 

 5. Check the "Domain Name System (DNS) Server" and "Global Catalog (GC)" boxes.  

 6. Add a password to protect the domain controller. 

 7. Use the forest server’s Administrator credentials for DNS options.  

 8. For "Additional Options" type in the desired name for the child domain.  

 9. Select "Next" on the "Paths" and the "Review Options" tab.  

 10. In the "Prerequisites Check" select "Install"

## Windows Updates

It is good practice to keep Windows software updated. This is important for both usability and security. Depending on changes, this process can take some time to complete.

 1. Click the windows button in the bottom left of the taskbar and select the gear icon to open settings for the computer.  

 2. Then select the "Update and Security" icon to display the Windows Updates. 

 3. Click "Install Now" to start the download and installation of the updates.

 4. Once they are done the computer may need to be restarted before the update is applied.

## Remote Desktop

Remote desktop setup is required to allow administrators to access the machine from external locations

 1. To enable Remote Desktop, open "Server Manager" and select the local server icon.

 2. Select the "Disabled" next to the "Remote Desktop."

 4. Select "Allow Remote Connections to this computer" and remote access will be enabled for the server's Administrator user.

## Set NTP (Network Time Protocol)

Devices connected to the internet can use time servers and GPS to synchronize time. Setting up the NTP will allow these machines to synchronize in offline scenarios.

 1. To set the NTP to the correct settings open the windows search.  

 2. Search for "Registry Editor" and open the Registry Editor.  

 4. Navigate to: `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\W32Time\Parameters`.  

 5. Change the value for `Type` to "NTP" and edit the `NtpServer` to the desired NTP servers, each space separated.  