## Network Configured 

 1. To start configuring the network open windows search and search for "Control Panel."

 2. Click on "Network and Internet" | "Network and Sharing Center" | "Change Adapter Settings."

 4. Then select the active ethernet port and right click the active ethernet port.

 5. Select "Properties" and double click "Internet Protocol Version 4 (TCP/IPv4)"

 6. Click "Use the following IP Address" and enter the information based off the configuration sheet and select "OK." 

## Windows Updates 

 1. Click the windows button in the bottom left of the taskbar and select the gear icon to open settings for the computer.

 2. Then select the "Update and Security" icon to display the Windows Updates.

 3. Click "Install Now" to start the download and installation of the updates.

 4. Once they are done the computer may need to be restarted before the update is applied.

## VMware Workstation 

 1. To install the VMware Workstation, first the installer needs to be downloaded from the internet.

 2. Once the installation is complete, run the application.

 3. Follow the on-screen directions to finish installing the VMware Workstation Player.
 

## VMware Connected 

 1. To add a virtual machine to the VMware workstation player, select "Create a new Virtual Machine."

 2. Use an installer disk to install the desired type of windows OS.

 3. Use an activation key that was provided on the USB with the Windows OS. 

 4. The creation wizard will ask for a name of the virtual machine and will ask the amount of disk size for the virtual machine. 

 5. Select "Split Virtual disk into multiple files" when creating the disk size of the VM.

 6. Select "Finish" to finish creating the configured Virtual Machine.

## Users Added 

 1. To add users into the active directory of the server machines, open up "active directory users and computers."

 2. Create a folder that will house the new user and their department.

 3. Name the folder the desired department and add a user to the folder.

## Password Policy 

 1. To set up a password policy, select "Group Policy Management"

 2. Navigate to the domain name and right click and select "Create a GPO in this domain."

 3. Name the new GPO "Password Policy".

 4. Right click the new GPO and select "edit".

 5. Navigate to `Computer Configuration\Polices\Windows Settings\Security Settings\Account Policies\Password Policy`.

 6. Edit the password properties to the desired settings.

 7. The settings should automatically update and be applied to the domain. 

## Printing 

 1. To start the process of allowing printing on the domain computers, select printer management from the windows start menu.

 2. Right click the printer’s folder under the computer’s name folder and select "add by IP Address".

 3. Enter the IP address of the desired printer that is connected to the network.

 4. Once the printer is connected a test print can be printed to test and make sure that the printer is connected properly.

## File Sharing Set 

 1. Something here 

## Basic Group Policy (Regedit Restricted to Admins) 

[ROUGH] 

 1. Using Group Policy Management, create a new GPO. 

 2. To apply the policy to everyone except administrators, a new delegation must be set for "Administrators" to Deny the GPO. This is considered part of the permissions of the delegation. 

 3. Edit the GPO and set "[PATH TO GPO]" to "Deny" 

 4. To immediately see the results on a client machine, run "gpupdate" and attempt to open "regedit" as a normal user. 

## Advanced Group Policy (TDB) 

 1. Something here 

## Roaming Profiles 

![1 roaming-show-computers](https://user-images.githubusercontent.com/57282127/221594172-bd809fa9-162b-4e1f-9933-bd2694214d08.png)

 1. To get started, create a user group for each main group of users in the "Active Directory users and computers." 

 2. To configure roaming profiles on the domain, create a new share and select the "quick profile." 

 3. Select the server that the share can be created on. 

 4. Give the share a name that represents roaming profiles. 

 5. Make sure to enable Access based enumeration when creating the share. 

 6. In the permissions section add the group for the department that houses the users. 

 7. Confirm the settings on the share and finish following the wizard’s instructions. 

 8. Open active directory users and computers and go to each user. 

 9. Double click on the user that is getting roaming profile added to it. 

 10. Select the profile tab and enter the directory for the share in the profile path section. 

 11. When logging into the computer as the user that was configured, go to advanced system settings to check, and see if roaming profiles was enabled for that user. 

 12. Repeat steps 8-11 for any desired user to enable roaming profiles. 

## Additional Disks 

[ROUGH] 

 1. Using Storage Spaces, create a primordial pool with the unused disks. 

 2. Create a virtual disk from the newly created pool. 

 3. Finally add a filesystem to the virtual disk by formatting it as NTFS. 

     * ReFS, Microsoft’s newest file system technology, has a few key limitations that prevent it being used instead. Namely when it comes to Quotas 

 4. The disk then can be mounted at a drive letter or at an existing location as a folder. 

## Folder Redirection 

 1. [INSTRUCTIONS ON SHARE PERMISSIONS?] 

 2. Using Group Policy Management, create a new GPO. 

 3. Under "[PATH TO GPO]" assign each entry to a configured file share on a server. 

 4. Some entries like "Pictures" can instead be homed under "Documents" instead. 

 5. On a client machine, run "gpupdate /logoff" to update the group policy and logoff as folder redirection is applied at login. 

 6. On the next login on the client machine, existing files will be moved to the share under a new folder of the user’s username with their folders. 

## Disk Quotas 

 1. To enable disk quotas for the different folders that the users use, select the "File Server Resource Manager" from the "Tools" menu in server manager. 

 2. Select "Quota Management" then select "Quotas" to open the quota menu. 

 3. Right click and select "Create Quota". 

 4. Select the desired folder that needs to be limited to a certain amount of space and select "Create". 