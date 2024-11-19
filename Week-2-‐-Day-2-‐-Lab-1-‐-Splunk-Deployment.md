# Task 1

From the Splunk machine, open a terminal and utilize sudo and dpkg to install Splunk Installer.deb from the Desktop.

![Task 1](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Splunk%20Deployment/Task%201.png)

# Task 2

Run the splunk binary using the following command: sudo /opt/splunk/bin/splunk start. Scroll down the general terms using the space key, and type y to accept the license. Set admin as the administrator username and Aa123456 as the password.

![Task 2](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Splunk%20Deployment/Task%202.png)

# Task 3

Open Firefox and navigate to localhost:8000. Use the username and password previously set.

![Task 3](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Splunk%20Deployment/Task%203.png)

# Task 4

Click Got it! and Don't show me this again buttons to access Splunk's main interface and select Add Data. Skip the tour suggestion, click Monitor and select Files & Directories from the left pane menu, and click Browse. Find the var directory, expand it, and select log. Click Select to set /var/log as the log directory. Finally, click Next followed by Review and Submit to apply the new configuration.

![Task 4](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Splunk%20Deployment/Task%204.png)

# Task 5

Open a new terminal window, and use the command sudo adduser testlog. Set its password to password1. Use hostname -I and take note of the Splunk machine's IP address.

![Task 5](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Splunk%20Deployment/Task%205.png)

# Task 6

Access Splunk's web interface and click Start Searching. Skip the tour suggestion and append *testlog* to the query to search for all logs containing testlog.

![Task 6](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Splunk%20Deployment/Task%206.png)

# Task 7

Switch to the Windows Client machine and double click Splunk Forwarder.msi from the Desktop. Accept the license and click Customize Options. Click Next and use the default settings. For Windows Event Logs, tick Security Log and click Next.

![Task 7](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Splunk%20Deployment/Task%207.png)

# Task 8

Use the username splunk and the password splunk123 for the creation of the administrator user and click Next. Enter the previously fetched IP address of the Splunk machine as the IP, and set the port to 8089, and click Next. In the following screen, enter the same IP address and port, click Next again. Finally, click Install, and Finish.

![Task 8](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Splunk%20Deployment/Task%208.png)

# Task 9

Switch back to the Splunk machine, and access its web interface. Click Settings from the top menu and choose Forwarding and Receiving. For Configure Receiving, click Add New. Set the port to 9997, and click Save.

![Task 9](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Splunk%20Deployment/Task%209.png)

# Task 10

Click the Settings dropdown from the top menu again and click Add Data. Scroll down and click Forward. Click the computer name under the available hosts to add it to the selected hosts pane. Name the new server class PC1 and click Next.

# Task 11

From the left menu, click Local Event Logs and add all to select and add all available items. Click Next, followed by Review and Submit.

# Task 12

Click Start Searching, type in the following query in the search bar and click the search icon: sourcetype="wineventlog:security" authentication.

![Task 12](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Splunk%20Deployment/Task%2012.png)