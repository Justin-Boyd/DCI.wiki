# Task 1

Open the Terminal shortcut on the taskbar and run the Splunk service using the following command: sudo /opt/splunk/bin/splunk start.

![Task 1](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Search%20Events/Task%201.png)

# Task 2

Double Click on the pfSense shortcut on the Desktop and log in to pfSense using the following credentials:
* Username: admin
* Password: pfsense

![Task 2](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Search%20Events/Task%202.png)

# Task 3

Open a new tab in Firefox and navigate to Splunk's web interface at localhost:8000
* Username: admin
* Password: Aa123456

![Task 3](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Search%20Events/Task%203.png)

# Task 4

Switch back to pfsense and navigate to Status > System Logs.

![Task 4](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Search%20Events/Task%204.png)

# Task 5

Select the Settings tab, scroll down, and check Enable Remote Logging. In the newly available fields, set one of the Remote log servers fields to contain the IP of the Splunk machine and specify port514. Under Remote Syslog Contents, check the Everything checkbox and click Save.

![Task 5](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Search%20Events/Task%205.png)

# Task 6

Access Splunk's main interface and select Add Data. Click Monitor and select TCP/UDP from the left pane menu, then click UDP. Set the Port field to 514 and click Next. In the Source Type dropdown, insert pfsense as the source type. Set the Host field to Custom and name it pfsense.home. Click Review and Submit.

![Task 6](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Search%20Events/Task%206.png)

# Task 7

Click Start Searching, skip the tour and type source="udp:514" host="pfsense.home" sourcetype="pfsense" to search for all logs related to the previously configured rule.

![Task 7](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Search%20Events/Task%207.png)

# Task 8

Return to the Terminal window and use nmap -A [pfsense-IP]. Wait for the scan to complete.

![Task 8](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Search%20Events/Task%208.png)

# Task 9

Return to Splunk's web interface, repeat the search query, and review the new logs.

![Task 9](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Search%20Events/Task%209.png)

# Task 10

Enhance your filtering within Splunk using AI. Access ChantGPT and prompt the AI with
```
How to filter a Splunk search to find the top 5 values of the "alert.category" in the results?
```
Then, use the response in the Splunk interface to list the top 5 most frequent alert.category values, along with their counts and percentages.

![Task 10](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Search%20Events/Task%2010.png)

# Task 11

Enhance your filtering within Splunk using AI further.
```
How to filter a Splunk search to group the results by http.http_method?
```
Then, use the response in the Splunk interface to group the results by each HTTP method type.

![Task 11](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Search%20Events/Task%2011.png)