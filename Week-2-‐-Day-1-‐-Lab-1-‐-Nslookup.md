# Task 1

Use the nslookup to connect to the default DNS server.

![Task 1](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Nslookup/Task%201.png)

# Task 2

From the dnslookup shell, retrieve the IP address of google.com.

![Task 2](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Nslookup/Task%202.png)

# Task 3

From the dnslookup shell, set the queried DNS server tro 1.1.1.1 and retrieve the IP of google.com.

![Task 3](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Nslookup/Task%203.png)

# Task 4

From the dnslookup shell, set the query to MX and query google.com for their mail exchange records.

![Task 4](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Nslookup/Task%204.png)

# Task 5

Exit the nslookup shell and use nslookup to retrieve Name Server (NS) records from google.com.

![Task 5](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Nslookup/Task%205.png)

# Task 6

Create a new bash file using nano and type in the following code:
```
#!/bin/bash
echo "Enter domain to perform reconnaissance:"
read domain
types=("txt" "ns" "mx")
output="result.txt"
for type in "${types[@]}"; do
  nslookup -type="$type" "$domain" >> "$output"
done
echo "Reconnaissance complete. Results:"
cat "$output"
```
Save the file, give it execution permissions and initiate the scan on example.com.

![Task 6](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Nslookup/Task%206.png)

# Task 7

Enter the nslookup shell again and run a query for NS records against zonetransfer.me.

![Task 7](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Nslookup/Task%207.png)

# Task 8

From the dnslookup shell, set the server to one of the name server addresses in the output of the previous query, set the query type to AXFR, and type zonetransfer.me to perform a DNS Zone transfer request. Inspect the results and review the dump of zonetransfer.me's DNS records.

![Task 8](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Nslookup/Task%208.png)