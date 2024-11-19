# Task 1

From the Windows Server machine, access the Active Directory  Users and Computers and create a new OU named wsus-ou under the cyber.local domain. Locate the WINDOWS_CLIENT computer, and move it to the new OU.

![Task 1](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/WSUS%20Patch%20Approval%20and%20Deployment/Task%201.png)

# Task 2

Access Group Policy Management, and create a new GPO named wsus-gpo under the cyber.local domain. Link the new GPO to the previously created OU, and double click its name. Access the Delegation tab, add the Computers object type and add WINDOWS_CLIENT to the list. Lastly, click Advanced and grant both Authenticated Users and WINDOWS_CLIENT full control over the GPO.

![Task 2](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/WSUS%20Patch%20Approval%20and%20Deployment/Task%202.png)

# Task 3

Right click the newly created GPO and select Edit. Navigate to Computer Configuration > Policies > Administrative Templates > Windows Components > Windows Update and configure the following values:
1. Locate and edit the Specify Intranet Microsoft update service location and select the Enabled option.
2. Set intranet update service, intranet statistics server and alternate download server to http://WINDOWS_SERVER.cyber.local:8530.
3. Locate and edit the Configure Automatic Updates, select Enabled and click OK.
4. Locate and edit the Automatic Updates detection frequency, select Enabled and click OK.

![Task 3](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/WSUS%20Patch%20Approval%20and%20Deployment/Task%203.png)

# Task 4

Switch to the Windows Client machine and forcefully update the GPO settings. Execute: reg query HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\ and validate the configured WSUS server. Open the Windows Update window and initiate a scan for new updates.

![Task 4](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/WSUS%20Patch%20Approval%20and%20Deployment/Task%204.png)

# Task 5

Switch to the Windows Server machine and open Windows Server Update Services. Navigate to Computers > All Computers and select Any in the Status dropdown. Click Refresh and verify the successful registration of windows_client.cyber.local.

![Task 5](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/WSUS%20Patch%20Approval%20and%20Deployment/Task%205.png)

# Task 6

Switch back to the Windows Client machine, and wait 8-10 minutes for the WSUS service to properly deploy and update the windows client machine.

![Task 6](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/WSUS%20Patch%20Approval%20and%20Deployment/Task%206.png)