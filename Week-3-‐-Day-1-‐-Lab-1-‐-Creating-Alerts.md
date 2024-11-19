# Task 1

Open the Terminal shortcut on the taskbar and run the Splunk service using the following command: sudo /opt/splunk/bin/splunk start.

![Task 1](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Creating%20Alerts/Task%201.png)

# Task 2

Use sudo and the apt package manager to update and install Apache2. Then start the Apache service and verify the installation using the sudo service apache2 start command. Once the installation is complete, launch firefox and navigate to localhost. Next, navigate to  localhost/random, which should return a 404 error.

![Task 2](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Creating%20Alerts/Task%202.png)

# Task 3

Open a new tab and navigate to Splunk's web applications at localhost:8000. Log in using the following credentials:
* Username: admin
* Password: Aa123456

![Task 3](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Creating%20Alerts/Task%203.png)

# Task 4

From the left pane menu, select Search & Reporting. Enter source="/var/log/apache2/access.log" in the search bar, and click the search icon.

![Task 4](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Creating%20Alerts/Task%204.png)

# Task 5

Use the following query to search for all 404 status codes in Apache's access.log file: source="/var/log/apache2/access.log" AND status_code=404. Click the search icon to view the results, click the Save As button and select Alert.

![Task 5](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Creating%20Alerts/Task%205.png)

# Task 6

Configure the alert to monitor for 404 errors with the following settings:
* Title: Dir.Enum
* Alert type: Real-time
* Trigger alert when: Number of Results, is greater that: 4
* Trigger: For each result
* Trigger Actions: Add to Triggered Alerts

Tick the Throttle checkbox and set the field value to ip_addr_count. Finally, click Save and Continue Editing.

![Task 6](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Creating%20Alerts/Task%206.png)

# Task 7

Open a new Firefox tab and navigate to localhost/random. Refresh the page 5 times to trigger the newly created alert.

![Task 7](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Creating%20Alerts/Task%207.png)

# Task 8

Return to the Splunk web application tab and click Activity > Triggered Alerts from the top right menu. Review the triggered alerts to ensure your alert is working as expected.

![Task 8](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Creating%20Alerts/Task%208.png)