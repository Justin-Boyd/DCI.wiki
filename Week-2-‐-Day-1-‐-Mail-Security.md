# DNS Introduction

The Domain Name System (DNS) is a hierarchical and decentralized naming system used to translate user-friendly domain names (like www.example.com) into IP addresses (like 192.0.2.1). It is a foundational piece of the internet's infrastructure, designed to make the access process of websites more user-friendly.

## Why is DNS Important in Mail Security?

* Email Routing - DNS is used to lookup the mail servers for email domains, ensuring correct email delivery.
* Authentication - DNS extensions verify email origins, ensuring authenticity and preventing spoofing.
* Phishing Prevention - DNS awareness helps spot deceptive domain names, reducing phishing attack risks.

## What Are DNS Records?

DNS records are a part of the Domain Name System that automatically links website names to their IP addresses. Before DNS records, people had to perform this link manually. Now, thanks to DNS records, users can easily access websites by typing in simple domain names.

## Where is DNS Information Stored?

Domain Name Registrars 
* DNS information is stored by domain name registrars, which are service providers where domain names are registered or renewed.
* They manage domain names and IP assignments for owners.
* Examples of domain name registrars include GoDaddy, HostGator, and Bluehost.

Domain Name Registries 
* These are databases for specific top-level domains (TLD): e.g., .com, .org.
* They ensure that each domain is unique within its category.
* Domains must be periodically renewed, otherwise they become available for registration again.

## DNS Query

A DNS query is a request made to the Domain Name System (DNS) to translate a domain name into its corresponding IP address, allowing devices to locate and connect to websites using human-readable names rather than numerical addresses.

## Common Types of DNS Records

* Address (A) Records: Map domain names to their corresponding IPv4 addresses. They are fundamental for translating human-readable domain names (like www.example.com) into numerical IP addresses (like 192.0.2.1) primarily used by computers to locate web servers on the internet.
* Canonical Name (CNAME) Records: Create aliases or canonical names for domain names. They allow multiple domain names to resolve to the same IP address, simplifying DNS management and enabling domain name redirection.
* Mail Exchanger (MX) Records: Specify the mail servers responsible for receiving email messages on behalf of a domain. They play a crucial role in email delivery by directing incoming emails to the appropriate mail server.
* Text (TXT) Records: Store textual information in DNS. They are versatile and serve various purposes, such as domain verification for email authentication (Sender Policy Framework (SPF) and DomainKeys Identified Mail (DKIM)), providing additional information about a domain or serving as a key-value pair for various DNS-related functions.
* Name Server (NS) Records: Indicate which name servers are authoritative for a specific domain. These records are essential for delegating DNS management to different DNS hosting providers or specifying authoritative name servers for a domain.

## Consider the Real World Scenario

* How do DNS records contribute to enhancing mail security considering Smith & Associates challenges with phishing attacks?
* What critical role does DNS play in ensuring the efficient and secure delivery of emails and why is it essential for managing mail servers and mail exchangers (MX records)?

## Knowledge Check

Which DNS record directs incoming email messages to the appropriate mail server?

A. A Record

B. CNAME Record

C. MX Record

D. NS Record

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

What is the primary function of a DNS query?

A. To translate an IP address into a domain name.

B. To translate a domain name into an IP address.

C. To secure network connections for websites.

D. To monitor website traffic.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

Domains are owned outright by individuals or organizations and cannot become available for others to register after a registration period expires.

<details><summary>Answer</summary>
  <pre>
  False - Domains are registered for a specific period, often annually. Without a renewal, the domain becomes available for registration. Domains are essentially leased and must be renewed to maintain ownership.
  </pre>
</details>

## Summary

* DNS is crucial for mail security as it routes emails accurately, authenticates sources, and prevents phishing attacks through domain awareness.
* DNS information is stored by domain registrars and domain registries.
* Domains are reserved for a limited time.
* DNS queries involve clients requesting information from DNS servers to resolve domain names or retrieve associated DNS records.
* Key DNS records include mail exchanger (MX), name server (NS), address (A), canonical name (CNAME), and text (TXT), each serving specific purposes.

# Mail Protocols

The communication between a mail client and a mail server is done through different types of protocols:
* Simple Mail Transfer Protocol (SMTP) - Outgoing Mail: Responsible for outgoing mail. It works on port 25, facilitating the transfer of emails from senders to recipients' servers, ensuring reliable email delivery.
* Post Office Protocol version 3 (POP3) - Push Mail: Retrieves emails from a server to a local device using a "download and delete" approach. It works on port 110 (or securely on port 995), and is compatible with local storage but not with multi-device access.
* Internet Message Access Protocol (IMAP4) - Keep Mail on Server: Operating on port 143 (or securely on port 993), IMAP4 is another email retrieval protocol. IMAP4 facilitates seamless email synchronization across devices, providing convenient access for viewing, organizing, and managing emails on the server. Changes on one device sync with all others. Ideal for users who need email access everywhere.

## How to Connect via CLI

Use the telnet or nc commands to connect to a mail server via CLI. You will need the server name or IP address and port "25" for SMTP. Interact with the server for testing, sending emails, or checking responses.
* telnet is a tool used to connect to network services using an IP or hostname and port. It sends data as plaintext.

![How to Connect via CLI](https://github.com/Justin-Boyd/DCI/blob/main/Images/Weeks/Week%202/How%20to%20Connect%20via%20CLI.png)

* nc (netcat) is a versatile networking tool that can read and write data across network connections. It also sends data as plaintext.

![How to Connect via CLI](https://github.com/Justin-Boyd/DCI/blob/main/Images/Weeks/Week%202/How%20to%20Connect%20via%20CLI%202.png)

## Useful Commands for POP3

* USER: Sends the username or account name to the POP3 server as part of the authentication process, identifying the user's mailbox.
* PASS (Password): After specifying the username, the corresponding password is sent to the POP3 server to complete the authentication process, thereby granting access to the user's mailbox.
* LIST: Followed by an optional message number (#), it allows users to retrieve a list of email messages available in their mailbox along with their respective sizes, helping users decide which messages to download.
* RETR (Retrieve): Retrieves a specific email message from the mailbox. By specifying the message number, users can download and view the content of individual email messages.
* TOP (Top of Message): Only retrieves the header and a specified number of lines from the body of an email message. It is useful for quickly checking the content of an email without downloading the entire message.

## Useful Commands for SMTP

* HELO (Hello): Used at the beginning of an SMITP conversation to initiate the session and identify the sender's domain to the SMTP server, establishing greeting and protocol readiness.
* AUTH (Authentication): Authenticates the sender to the SMTP server, providing necessary credentials such as a username and password, ensuring secure and authorized access.
* MAIL FROM: The sender specifies the source email address and initiates the email transfer process, signaling to the server from which the email originates.
* DATA: Marks the transition from the email header to the email content transfer phase, allowing the sender to input the body of the email, including the message and attachments.
* RCPT TO (Recipient To): Specifies the recipient's email address during the SMTP conversation, indicating who should receive the email. Multiple RCPT TO commands can be issued to specify multiple recipients.

## Consider the Real World Scenario

* In what scenarios would it be beneficial for a user to choose POP3 over IMAP4 and vice versa, considering Smith & Associates' need for email efficiency and security?
* Why are SMTP and POP3/IMAP4 essential protocols for email communication and how do they contribute to the overall email delivery process?

## Knowledge Check

Which email retrieval protocol is known for its "download and delete" approach, making it suitable for users who want to keep a local copy of their emails?

A. SMTP

B. POP3

C. IMAP4

D. DNS

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

What is the primary purpose of the "USER" command in POP3?

A. Retrieve email messages.

B. Initiate email transfers.

C. Delete messages from the server.

D. Authenticate the user.

<details><summary>Answer</summary>
  <pre>
  D
  </pre>
</details>

The HELO command is used to authenticate the sender's identity to the SMTP server.

<details><summary>Answer</summary>
  <pre>
  False - HELO is used at the beginning of an SMTP conversation to initiate the session and identify the sender's domain to the SMTP server, establishing greeting and protocol readiness.
  </pre>
</details>

## Summary

* SMTP, operating on port 25, is essential for sending outgoing email messages and is known for its reliability in ensuring message delivery.
* POP3 (port 110) is an email retrieval protocol that allows users to download and delete messages from a remote server, while IMAP4 (port 143) keeps emails on the server and synchronizes them across multiple devices.
* Connecting to a mail server via command-line interface (CLI) can be achieved using the "telnet" or "nc" command on port 25.
* Useful POP3 commands include "USER", "PASS", "LIST", "RETR", and "TOP", each serving distinct functions in email retrieval and management.
* SMTP commands, such as "HELO", "AUTH", "MAIL FROM", and "DATA", play key roles in initiating, authenticating, and completing the email transfer process.

# DNS Mail Protection

## What is Spoofing?

Spoofing involves creating fake emails, SMS, phone calls, websites, and even network components, such as IP addresses and ARP requests, to launch an attack. Spoofing is the creation of fake communications that appear legitimate and trustworthy, when in reality they are not.

## Email Spoofing

Email spoofing is a deceptive practice whereby malicious actors manipulate email headers to appear legitimate, tricking recipients into taking harmful actions like clicking on links. It's often used in phishing attacks.

## DNS Spoofing

DNS spoofing redirects network traffic to malicious destinations by altering DNS records. It's used to distribute malware or intercept data and security measures like DNS Security Extensions (DNSSEC) help mitigate the risk.

## How to Prevent Spoofing

In cybersecurity, humans are the weakest link in the chain, which is why phishing remains one of the biggest threats to organizations. Many organizations have begun to adopt partial solutions to address and mitigate this threat. Let's review some security mechanisms aimed at reducing or eliminating email spoofing.

## Sender Policy Framework (SPF)

The Sender Policy Framework (SPF) authenticates emails by confirming they originate from authorized mail servers linked to a domain. However, SPF can face challenges with email forwarding:
* Altered Sending Server: In email forwarding, the forwarding server becomes the new sender. If its IP isn't in the original domain's SPF record, the check fails.
* Lack of Visibility: SPF doesn't distinguish between spoofed emails and intentionally forwarded ones, leading to false positives.
* Header Modifications: Some forwarding mechanisms change the email header, causing SPF to view it as unauthorized, even if it's legitimate.

![Sender Policy Framework (SPF)](https://github.com/Justin-Boyd/DCI/blob/main/Images/Weeks/Week%202/Sender%20Policy%20Framework%20(SPF).png)

## DomainKeys Identified Mail (DKIM)

DomainKeys Identified Mail (DKIM) is an email authentication protocol that adds digital signatures to emails at the server level, verifying the email's integrity and origin.

![DomainKeys Identified Mail (DKIM)](https://github.com/Justin-Boyd/DCI/blob/main/Images/Weeks/Week%202/DomainKeys%20Identified%20Mail%20(DKIM).png)

## Domain-Based Message Authentication, Reporting, and Conformance (DMARC)

Domain-based Message Authentication, Reporting, and Conformance (DMARC) enhances mail security by validating the sender's domain. It allows senders to specify handling policies for emails that fail checks and includes reporting functions for monitoring mail security.

![Domain-Based Message Authentication, Reporting, and Conformance (DMARC)](https://github.com/Justin-Boyd/DCI/blob/main/Images/Weeks/Week%202/Domain-Based%20Message%20Authenticaion%2C%20Reporting%2C%20and%20Conformance%20(DMARC).png)

## Understanding DMARC, SPF, and DKIM

SPF, DKIM, and DMARC are email security protocols that combat spoofing and phishing. SPF checks the sending server's IP against the domain's records, DKIM uses cryptographic signatures to authenticate emails, and DMARC builds on both, requiring at least one to pass. Together, they bolster email authenticity and provide domain owners with control over email handling.

## Email Spoofing Discovery: Step 1

Exploring the Role of SPF in Combating Email Spam 

SPF, as mentioned, is a DNS record that helps email servers verify if incoming mail from a domain is sent from an authorized server, mitigating spam and email spoofing.
* Key Function: SPF records specify which mail servers are permitted to send email on behalf of a domain.
* Importance in Security: These records are essential in email authentication processes, helping to filter out unauthorized and potentially harmful emails.

## Email Spoofing Discovery: Step 2

Verifying SPF Records for Domain
* Tools for Checking SPF Records: Utilize the nslookup command and MxToolbox website to investigate SPF records in domain DNS.
* Procedure for Verification: Conduct DNS queries for domains like seriouseats.com and clutchburger.com to examine their SPF settings.
* Observations: Identify whether SPF records exist for these domains and note the configuration details, including the list of authorized senders.

![Email Spoofing Discovery: Step 2](https://github.com/Justin-Boyd/DCI/blob/main/Images/Weeks/Week%202/Email%20Spoofing%20Discovery%20Step%202.png)

## Email Spoofing Discovery: Step 3

Experimenting with Email Spoofing
* Sending Test Emails: Use services like anonymailer.net to send emails that appear to be from domains such as seriouseats.com and clutchburger.com.
* Crafting Spoof Emails: Create and dispatch emails with these domains as sender addresses to observe how they are handled by recipient servers.
* lnbox Analysis: Check the spam folder in Gmail after sending these emails to see how SPF-protected domains handle unauthorized senders.

![Email Spoofing Discovery: Step 3](https://github.com/Justin-Boyd/DCI/blob/main/Images/Weeks/Week%202/Email%20Spoofing%20Discovery%20Step%203.png)

## Email Spoofing Discovery: Step 4

Deep Diving into Email Header Analysis and Identifying Email Authenticity through Header Inspection
* Inspecting Email Headers: Examine the headers of received emails to detect signs of spoofing and understand email routing.
* Key Header Elements: Look for discrepancies or error messages in the header that indicate a mism1atch between the sender's domain and SPF records.
* Tracing Email Origins: Use the sender's IP address found in the email header for a reverse IP lookup on MxToolbox to uncover the true source of the email.

![Email Spoofing Discovery: Step 4](https://github.com/Justin-Boyd/DCI/blob/main/Images/Weeks/Week%202/Email%20Spoofing%20Discovery%20Step%204.png)

Error message in the header informing that the sender is not permitted for that domain.

![Email Spoofing Discovery: Step 4](https://github.com/Justin-Boyd/DCI/blob/main/Images/Weeks/Week%202/Email%20Spoofing%20Discovery%20Step%204%202.png)

Identify the sender's IP address from the header content and copy it.

## Consider the Real World Scenario

* How can email spoofing impact Smith & Associates' mail security and what measures can be taken to detect and prevent it?
* What are the potential risks associated with DNS spoofing and how can Smith & Associates protect themselves against this type of cyberattack?
* How do email authentication protocols like SPF, DKIM, and DMARC contribute to mail security and how can they help Smith & Associates combat email-based threats like phishing?

## Knowledge Check

What is the primary goal of email spoofing?

A. To enhance mail security.

B. To create a realistic-looking but malicious email.

C. To improve email delivery.

D. To increase email authenticity.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

What is the purpose of SPF?

A. To add digital signatures to email messages.

B. To generate reports about outgoing emails.

C. To prevent email forwarding.

D. To validate the authenticity of email messages.

<details><summary>Answer</summary>
  <pre>
  D
  </pre>
</details>

DNS spoofing involves manipulating the Domain Name System to redirect legitimate network traffic.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* Email spoofing involves forging email headers to deceive recipients.
* DNS spoofing redirects traffic to malicious websites by creating fake DNS records.
* SPF authenticates email messages by specifying authorized IP addresses.
* DKIM adds digital signatures to validate email origin and integrity.
* DMARC enhances mail security with policies and reporting.

# Mail Headers

The email header is one of the main components of an email, along with the envelope and the body. The header provides essential metadata, such as the sender, recipient, content type, route, and authentication details. Email headers are essential for system communication, organization, and troubleshooting.

## Email Headers in Cybersecurity

Cybersecurity professionals can use email headers to identify suspicious activity, such as emails sent from spoofed addresses or that contain malicious attachments. They can also use this information to track the path of an email and identify the source of an attack. Since email headers are always sent before the message body, cybersecurity professionals can inspect them before reading the message, avoiding phishing attacks.

## How to Find the Header - Gmail

1. Open an email message.
2. Click on the three vertical dots next to the reply button.
3. Select 'Show Original'.
4. A new tab will open with HTML code for the email, including the header.

![How to Find the Header - Gmail](https://github.com/Justin-Boyd/DCI/blob/main/Images/Weeks/Week%202/How%20to%20Find%20the%20Header%20Gmail.png)

## How to Find the Header - Outlook

1. Open an email message.
2. Click on File > Properties.
3. At the bottom of the Properties window, you will see a window called 'Internet Headers'.
4. Copy its content into a text editor.

![How to Find the Header - Outlook](https://github.com/Justin-Boyd/DCI/blob/main/Images/Weeks/Week%202/How%20to%20Find%20the%20Header%20Outlook.png)

## Important Header Fields

Temporal Information:
* Date: Indicates the date and time the email was sent.

Recipient and Sender Details:
* To: Shows the email address(es) of the intended recipient(s).
* Return-Path: Specifies the email address where undeliverable emails should be returned.
* Envelope-To: Displays the recipient's email address as it appears on the SMTP envelope.

Email Content Information:
* Subject: Contains the subject line of the email.
* Content-Type: Highlights the type of media in the email body.

Authentication and Integrity:
* DKIM-Signature: Features a digital signature that verifies the email's authenticity.
* DKIM: An email authentication protocol; it confirms that the sender is the legitimate domain name owner.

Unique Identifiers:
* Message-id: Offers a unique identifier for the email.

Email Formatting and Standards:
* MIME-Version: Denotes the version of the Multipurpose Internet Mail Extensions (MIME) standard used in the email. MIME allows the exchange of different kinds of data files via email, including audio, video, images, and application programs.

## Importance of Email Header Fields

Overall, the email header fields previously mentioned are important for cybersecurity because they can be used to identify a variety of 
email-borne threats. By understanding the information that is contained in these header fields, cybersecurity professionals can better protect themselves and their organizations from email-borne attacks.

## Consider the Real World Scenario

* How can a deep understanding of email headers help cybersecurity practitioners effectively detect and mitigate these threats?
* What mail security measures can be implemented to address the identified challenges?

## Knowledge Check

Which header field in an email contains a digital signature used to verify email authenticity?

A. DKIM Signature

B. To

C. Date

D. Subject

<details><summary>Answer</summary>
  <pre>
  A
  </pre>
</details>

What is the purpose of the Return-Path header field in an email?

A. It indicates the date and time the email was sent.

B. It identifies the intended recipient of the email.

C. It specifies the email address to which undeliverable emails should be returned.

D. It contains a digital signature for email authentication.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

The MIME-Version header field is primarily used to indicate the version of the email client that created the email.

<details><summary>Answer</summary>
  <pre>
  False - The MIME-Version header indicates the email's MIME protocol version, which defines message format and multimedia content handling. It's a technical specification, not an email client version.
  </pre>
</details>

## Summary

* Email headers contain metadata crucial for email analysis, helping cybersecurity practitioners detect threats like phishing and spam.
* Gmail and Outlook allow you to access the email headers.
* Important header fields include Date, To, Return-Path, Envelope-To, Subject, DKIM-Signature, DKIM, Message-id, MIME-Version, and Content-Type.
* Header fields are essential to the identification of email spoofing, phishing, malicious attachments, and other security issues.

# Mail Relay

Mail relay servers direct emails between clients and recipient servers, ensuring proper routing and reducing the risk of spoofed emails through SPF and DKIM. They require robust security measures due to their potential for attracting attackers.

## Mail Relay Benefits

* Protect IP Reputation: Prevent blacklisting with SPF and DKIM.
* Scan Attachments: Enhance security by scanning for malware.
* Combat Spam and Phishing: Implement filters to ward off email threats.

Effective configuration and security are vital for maximizing the protection offered by mail relay servers.

## Topology Placement

Mail relay servers can be placed in the cloud or on a local network and mail will be forwarded to them on the way to their destination. This means that organizations have a number of options when choosing where to place their mail relay servers. They can choose to place their mail relay servers in the cloud, on their own internal network, or a combination of both.

![Topology Placement](https://github.com/Justin-Boyd/DCI/blob/main/Images/Weeks/Week%202/Topology%20Placement.png)

## Cloud-Based Mail Relay

Cloud-based mail relay servers offer a number of advantages, including:
* Scalability: Cloud-based mail relay servers can be easily scaled up or down to meet the needs of the organization.
* Availability: Cloud-based mail relay servers are typically highly available and reliable.
* Security: Cloud-based mail relay servers are often more secure than on-premises mail relay servers as they are managed by security experts.

## On-Premises Mail Relay

On-premises mail relay servers also offer a number of advantages, including:
* Control: Organizations have more control over the security and configuration of on-premises mail relay servers.
* Performance: On-premises mail relay servers can sometimes offer better performance than cloud-based mail relay servers, especially for organizations with high-volume email traffic.
* Cost: On-premises mail relay servers can be more cost-effective than cloud-based mail relay servers for organizations with a large number of email users.

## Hybrid Mail Relay

Hybrid mail relay topologies offer a combination of the advantages of cloud-based and on-premises mail relay servers. For example, an organization may choose to place their primary mail relay server in the cloud, but also use a secondary mail relay server on their own internal network as a backup.

## Mail Relay Concepts

* Mail Transfer Agent (MTA): MTAs handle email sending and receiving, ensuring emails reach their destination. They enhance security and convey important message details.
* Mail Delivery Agent (MDA): MDAs sort and deliver emails. Configuring them securely is vital for protection against threats like spam and phishing.

![Mail Relay Concepts](https://github.com/Justin-Boyd/DCI/blob/main/Images/Weeks/Week%202/Mail%20Relay%20Concepts.png)

## Sandbox and File Extension Block List

A mail relay sandbox tests attachments for malware. It scans for malicious behavior and known signatures. Malicious files are blocked, but it's not foolproof; attackers can rename files or use dynamic IP addresses to bypass blocks.

## Antivirus and CDR

Antivirus software installed on mail servers can scan incoming and outgoing emails for malware and other threats. This helps to protect users from receiving and sending malicious emails. Content Disarm and Reconstruction (CDR) software sanitizes files attached to emails by removing any malicious code or content. This helps to protect users from opening malicious attachments.

## Consider the Real World Scenario

* How can implementing a mail relay system help Smith & Associates address their concerns about phishing attacks and spam overload?
* What are the advantages and disadvantages of placing mail relay servers in the cloud versus on-premises and how does a hybrid approach offer benefits?
* Why is it essential for cybersecurity professionals to understand the roles of MTAs and MDAs in email systems and how do these components contribute to mail security?

## Knowledge Check

What is the primary role of a mail relay server?

A. Sorting and delivering emails to the recipient's inbox.

B. Scanning email attachments for malware.

C. Routing emails to their correct destinations.

D. Adding tags to email headers for authentication.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

What is the purpose of Content Disarm & Reconstruction (CDR) in mail security?

A. Scanning emails for malware.

B. Sanitizing email attachments by removing malicious code.

C. Sorting and delivering emails to recipients.

D. Adding digital signatures to email headers.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

Mail relay servers placed in the cloud are generally less secure than on-premises servers.

<details><summary>Answer</summary>
  <pre>
  False - Cloud-based mail relay servers can be as secure as on-premises servers, if not more so. Cloud providers usually have strong server security and teams. The security of a mail relay server, whether cloud-based or on-premises, depends on how well it is configured and maintained by the organization.
  </pre>
</details>

## Summary

* Mail relay servers act as intermediaries between email clients and servers, a crucial component for routing emails to their correct destinations.
* Placing mail relay servers in the cloud offers scalability, availability, and security advantages, while on-premises servers provide control, performance, and cost benefits.
* MTAs handle email transportation, while MDAs sort and deliver emails to recipients' in boxes.
* A mail relay sandbox is used to test email attachments in a secure environment and it scans for suspicious behavior and known malware signatures.
* Antivirus software on mail servers scans emails for malware, while CDR sanitizes attachments to remove malicious content.