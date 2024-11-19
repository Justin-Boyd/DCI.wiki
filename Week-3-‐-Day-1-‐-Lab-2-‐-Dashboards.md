# Task 1

From the Splunk machine, open a terminal and use sudo /opt/splunk/bin/splunk start to start the Splunk service.

![Task 1](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Dashboards/Task%201.png)

# Task 2

Open Firefox, navigate to localhost:8000 and log into the Splunk web interface using the following credentials:
* Username: admin
* Password: Aa123456

![Task 2](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Dashboards/Task%202.png)

# Task 3

Open a new tab and navigate to localhost/random and refresh the page 5 times to generate network traffic of the 404 status code.

![Task 3](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Dashboards/Task%203.png)

# Task 4

In the Splunk web interface, select Search & Reporting, then Dashboards, and click on Skip to skip the tutorial.

![Task 4](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Dashboards/Task%204.png)

# Task 5

In the Dashboards tab, choose Create New Dashboard and set the following settings to create a new dashboard:
* Title: Apache Access Dashboards
* Description: 404 Error
* Choose Classic Dashboard

Finally, click Create.

![Task 5](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Dashboards/Task%205.png)

# Task 6

In the Edit Dashboard screen, click on Source, the overwrite the existing XML code with the content of the Dashboard.xml file located on the Desktop. Click UI to navigate to the visual representation. Finally, save the dashboard.

![Task 6](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Dashboards/Task%206.png)

# Task 7

Edit the newly created dashboard, click on Source, and copy the contents from <panel> to </panel>. Paste it after the line with </panel>. Perform the following changes to the copied text:
* In line 5, change the text between <title></title> to 404 Status Code by Minutes
* In line 8, change the timechart span to 1minute
* In line 9, change the text between <earliest></earliest> to 1h@h

When done, click Save in the top right corner and observe the dashboard with the newly created panel.

![Task 7](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Dashboards/Task%207.png)