# Security Measures

Before diving into Security Information and Event Management (SIEM), it's crucial to understand foundational security for several reasons:
* Holistic Understanding: SIEM processes alerts from various infrastructures; without understanding the basics, their significance might be lost.
* Contextual Analysis: Recognizing and understanding the context of alerts is crucial for effective threat assessment.
* Efficient Response: Foundational knowledge aids quicker threat mitigation and containment.
* Optimizing Configuration: Proper SIEM setup requires knowledge of underlying security measures.
* Knowledge Integration: Cybersecurity aspects are interconnected; understanding basics ensures a cohesive approach.
* Avoiding Misinterpretations: Without foundational knowledge, there's a risk of misreading SIEM data, leading to overlooked threats or false alarm.

## Cybersecurity Threats Terminology

* Threat: A potential danger that can exploit vulnerabilities and cause harm to assets.
* Vulnerability: Weaknesses or gaps in security defenses that can be exploited by threats.
* Risk: The likelihood and impact of a threat exploiting vulnerabilities, resulting in harm to assets.
* Asset: Valuable resources or components within an organization's infrastructure, including data, systems, and intellectual property.

## Asset-Centric Security Considerations

Continuous monitoring involves a vigilant and ongoing process of observing and assessing assets to proactively identify and address potential vulnerabilities and threats:
* Hardware: Physical components such as servers, routers, and workstations that may be exploited by attackers.
* Software: Applications and operating systems with potential vulnerabilities that could be exploited.
* Data: Sensitive information that needs safeguarding against unauthorized access or data breaches.
* Communications: Networks and channels through which data flows, requiring protection from interception or tampering.

## Security Components and Tools

Because cyber threats are becoming more sophisticated, organizations must deploy a multifaceted security strategy to safeguard their assets and maintain stakeholder trust. Given the diverse array of threats targeting valuable assets, it's essential to have a suite of security components in place to ensure robust protection. Among these components:
* Network Access Control: Manages and regulates device access to the network to ensure security.
* Network Behavior Analysis: Monitors network traffic for abnormal patterns and potential threats.
* Firewall: Implements a protective barrier between a network and external threats.
* Identity Management: Controls and authenticates user access to resources and data.
* Web Application Firewall (WAF): Protects web applications from various online threats and attacks.
* Virtual Private Network (VPN): Provides secure and encrypted connections for remote access.
* Intrusion Detection and Prevention (IDS/IPS): Identifies and mitigates unauthorized intrusion attempts.
* Endpoint Detection and Response (EDR): Monitors and responds to security incidents on individual devices.
* Mail Relay: Safeguards email communication by filtering and routing messages.
* Endpoint Protection Security: Ensures the security of individual computing devices within a network.

## The Specialists: SOC and NOC

Organizations do not only rely on security tools; they also rely on specialized teams to protect their assets. The Security Operations Center (SOC) and Network Operations Center (NOC) play pivotal roles in ensuring cybersecurity and network reliability work in tandem. Let's explore the nature and functions of these teams.

## Security Operations Center (SOC)

Security Operations Centers (SOCs) are dedicated to managing security incidents and maintaining the organization's cybersecurity posture. Main Functions:
* Monitor logs from different systems to detect anomalies and potential threats.
* Rapidly respond to security incidents, minimizing the impact of breaches.
* Skilled personnel are responsible for data analysis and the utilization of advanced cybersecurity technologies.
* Utilize SIEM (Security Information and Event Management) and efficient ticket management systems for incident handling.

## Network Operations Center (NOC)

Network Operations Centers (NQ,Cs) are centralized hubs for network operations management, ensuring network reliability and efficiency. Main Functions:
* Centralized control and mornitoring of network components, including routers, switches, and servers.
* Expert personnel handle network management, configuration, and IT support, ensuring seamless network functionality.
* Employ control systems, quality management practices, and tracking tools to optimize network performance and minimize downtime.

## Consider the Real World Scenario

* How can the challenges faced by the cybersecurity analysts at Smith & Associates, such as fraudulent transactions and unauthorized access attempts, be addressed effectively through an asset-centric security strategy?
* In what ways do threats, vulnerabilities, risks, and assets play a crucial role in understanding and mitigating the cybersecurity challenges faced by Smith & Associates?
* Why are SOCs and NOCs important in enhancing an organization's overall cybersecurity strength and resilience when it comes to security threats?

## Knowledge Check

Which of the following is NOT mentioned as a key security component?

A. Network Behavior Analysis

B. Identity Management

C. Cloud Security Protocols

D. Endpoint Detection and Response (EDR)

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

What is the definition of a cybersecurity vulnerability?

A. A potential danger that can exploit weaknesses and cause harm to assets.

B. Weaknesses or gaps in security defenses that can be exploited by threats.

C. The likelihood and impact of a threat exploiting weaknesses.

D. Valuable resources or components within an organization's infrastructure.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

Network Operations Centers (NOCs) are responsible for managing security incidents.

<details><summary>Answer</summary>
  <pre>
  False - NOCs monitor and maintain network infrastructure for availability and performance. They may detect unusual network activity, but they prioritize network operations over security. SOCs or cybersecurity teams handle security incident response.
  </pre>
</details>

## Summary

* Key cybersecurity threat terminology includes threats, vulnerabilities, risks, and assets.
* Asset-centric security considerations involve continuous monitoring, focusing on hardware, software, data, and communications.
* Security components and tools encompass network access control, network behavior analysis, firewall, identity management, web application firewall, VPN, intrusion detection and prevention, endpoint detection and response, mail relay, and endpoint protection security.
* Security Operations Centers (SOCs) manage security incidents, utilize SIEM systems, and respond to security breaches.
* Network Operations Centers (NOCs) focus on managing network operations, including network components, configurations, and performance optimization.

# Introduction to SIEM

## SIEM for Security

Security information and event management (SIEM) is vital in cybersecurity for collecting logs, creating alerts, and analyzing data. It helps organizations respond quickly to potential threats and can be used as a third-party service for effective infrastructure monitoring.

## SIM vs SEM vs SIEM

This comparison highlights the key features and differences among SIM, SEM, and SIEM, helping organizations choose the right solution for their cybersecurity needs.

| Feature | Security Information Management (SIM) | Security Event Management (SEM) | Security Information and Event Management |
| :---         | :---         | :---         | :---         |
| Automatic Log Collection | Yes | No | Yes |
| Simplification and Correlation | Yes | No | Yes |
| Strong Log Management | Yes | No | Yes |
| Based on Enterprise SQL Databases | No | Yes | No |
| Ideal for Security Operations | No | Yes | Yes |
| Near-Real-Time Data Collection | No | Yes | Yes |
| Real-Time Security Alerts Analysis | No | No | Yes |
| Software Appliances or Managed Services | No | No | Yes |
| Data Aggregation From Multiple Sources | No | No | Yes |

## SIEM Components & Features

* Database: Stores and manages security event data for analysis and reporting.
* Correlation Engine: Identifies patterns and correlations within security data to detect threats.
* Collectors: Gather and normalize logs from various sources, making them suitable for analysis.
* Management Center and Dashboards: Centralized control and user interfaces for SIEM configuration and monitoring.
* Application Programming Interface (API): Enables integration with other security tools and external systems.

## SIEM Workflow

1. Collection - Gather logs and data-related events from various sources.
2. Parsing - Inspect the collected data, extracting relevant information and sorting it into key and value pairs.
3. Evaluation - Match the parsed data against sets of predefined rules and criteria to identify potential security threats.
4. Correlation - Determine if the observed behavior, though harmless, could be part of a more sophisticated attack scenario.
5. Inspection - The SOC investigates and manages suspicious events, often resulting in incident response actions.

## Popular SIEMs

* QRadar - IBM QRadar is a robust SIEM solution known for its advanced threat detection and response capabilities.
* ArcSight - ArcSight, by Micro Focus, is a SIEM platform specializing in security information and event management, particularly well-suited for compliance reporting.
* Alien Vault - AlienVault, now part of AT&T Cybersecurity, offers a unified security management platform that includes SIEM, intrusion detection, and threat intelligence.
* Splunk - Splunk, a versatile data analytics platform, can be adapted for SIEM purposes when used in conjunction with its Splunk Enterprise Security app.

## Consider the Real World Scenario

* How can a SIEM system assist Smith & Associates in addressing the challenges related to fraudulent transactions and unauthorized access attempts?
* What are the fundamental components of a SIEM system and how do they collectively enhance Smith & Associates' cybersecurity posture?

## Knowledge Check

Which of the following is a core functionality of a SIEM system?

A. Log Management and Analysis.

B. Database management.

C. Compliance reporting.

D. Vulnerability scanning.

<details><summary>Answer</summary>
  <pre>
  A
  </pre>
</details>

Which of the following is NOT part of the SIEM workflow?

A. Evaluation

B. Correlation

C. Parsing

D. Deployment

<details><summary>Answer</summary>
  <pre>
  D
  </pre>
</details>

SIEM systems are primarily used for storing and managing security event data.

<details><summary>Answer</summary>
  <pre>
  False - The main role of SIEM systems is to analyze and generate real-time security incident alerts. They collect and correlate data to swiftly detect potential threats and vulnerabilities. While they include data storage and reporting features, monitoring and alerting are their core functions.
  </pre>
</details>

## Summary

* SIEM systems play a vital role in cybersecurity by facilitating log collection, real-time analysis, and incident response.
* Differentiating between SIM, SEM, and SIEM helps organizations choose the right security solution based on their needs.
* SIEM components include databases, correlation engines, collectors, management centers, and more, offering a comprehensive security solution.
* SIEM workflows involve data collection, parsing, evaluation, correlation, and inspection to effectively respond to security threats.
* Popular SIEM solutions like QRadar, ArcSight, AlienVault, and Splunk offer unique features for enhanced cybersecurity.

# Splunk Installation

Splunk is a powerful software platform primarily used for searching, monitoring, and analyzing large volumes of machine-generated data. It captures, indexes, and correlates real-time data in a searchable repository, enabling businesses to generate graphs, reports, alerts, dashboards, and visualizations. Often employed in IT operations, security monitoring, and business analytics, Splunk provides insights into patterns and potential issues within data, making it a cornerstone tool in the realm of big data analytics and operational intelligence.

## Splunk Components

* Search Head: Splunk's user interface for data search, access, and visualization.
* Indexers: Core components that ingest, parse, and index collected data for search and retrieval.
* Forwarders: Collect and send data to indexers, facilitating data ingestion.

![Splunk Components](https://github.com/Justin-Boyd/DCI/blob/main/Images/Weeks/Week%202/Splunk%20Components.png)

## Splunk Installation in Linux

Splunk is versatile, compatible with Linux, Windows, and macOS. For Debian-based Linux systems like Ubuntu, install it with the package manager for an integrated experience. After installation, start the Splunk daemon to enable its functions, vital for data handling and analysis.

![Splunk Installation in Linux](https://github.com/Justin-Boyd/DCI/blob/main/Images/Weeks/Week%202/Splunk%20Installation%20in%20Linux.png)

## Splunk Installation in Windows

Splunk installation on Windows mimics the Linux process for a consistent user experience. Admins provide system credentials for proper configuration and permissions. Splunk forwarder, crucial for data collection and forwarding, requires separate installation on all platforms, including Linux, Windows, and macOS, to ensure comprehensive functionality. The following example shows the command line installation script:

![Splunk Installation in Windows](https://github.com/Justin-Boyd/DCI/blob/main/Images/Weeks/Week%202/Splunk%20Installation%20in%20Windows.png)

## Splunk Plugins

Splunk plugins come in two main categories: Add-ons and apps.
* Add-ons are individual components that can be reused across different scenarios, enhancing specific aspects of Splunk's functionality, such as data collection and parsing.
* In contrast, apps are more comprehensive packages that often include user interfaces, offering ready-made solutions for specific use cases and providing dashboards, reports, and visualizations.

Both add-ons and apps play a crucial role in extending Splunk's capabilities and customizing it to meet diverse organizational needs, making it a versatile tool for cybersecurity, IT operations, and business intelligence.

## Consider the Real World Scenario

* How can the installation of Splunk components like the search head and indexers aid in improving cybersecurity and compliance efforts at Smith & Associates?
* What are the key steps involved in installing Splunk on a Debian Linux system? Why is starting the Splunk daemon essential after installation?
* How do Splunk plugins, specifically add-ons and apps, contribute to the flexibility and adaptability of Splunk in addressing cybersecurity and operational challenges at Smith & Associates?

## Knowledge Check

What is the primary function of Splunk indexers?

A. User interface for data visualization.

B. Data collection from various sources.

C. Ingesting, parsing, and indexing data.

D. Generating dashboards and reports.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

What is the primary purpose of Splunk forwarders in the Splunk architecture?

A. Providing a user interface for data analysis.

B. Collecting and forwarding data to indexers.

C. Storing data in a searchable format.

D. Creating reports and visualizations.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

Splunk apps are typically single components designed for specific use cases.

<details><summary>Answer</summary>
  <pre>
  False - Splunk apps are collections of various components bundled together to address specific use cases, offering comprehensive solutions.
  </pre>
</details>

## Summary

* Splunk components include the search head, indexers, and forwarders.
* Splunk is versatile and can be installed on various operating systems, with a simplified process on Debian-based Linux distributions.
* Starting the Splunk daemon is crucial for functionality.
* The Windows installation process closely resembles that of Linux, emphasizing a consistent user experience.
* Splunk forwarder is essential for data collection and must be installed separately.
* Splunk plugins come in two categories: Add-ons and apps. Each category offers specific functionalities to extend and customize Splunk for cybersecurity, IT operations, and business intelligence needs.

# Log collection and Types

## Log Data

Log data is a fundamental component of cybersecurity and network monitoring. It provides valuable insights into network activity, user actions, and system events. Example:

![Log Data](https://github.com/Justin-Boyd/DCI/blob/main/Images/Weeks/Week%202/Log%20Data.png)

## Log Structure Components

* Date/Time Timestamps: Indicate when the event occurred, enabling the creation of timelines and event sequencing during investigations.
* Destination Hostname: Specifies the target device or system that received the event, providing context about the destination of the action.
* Process ID: Uniquely identifies the application or process responsible for generating the event, aiding in tracing events back to specific processes.
* Action: Describes the specific outcome of the event, indicating whether it was accepted, denied, blocked, or had other results.
* Login User: Identifies the user or entity responsible for initiating the event, crucial for tracking user activity and security monitoring.
* Source IP: Identifies where the event originated, helping pinpoint the origin of network traffic or actions.
* Source Port: Indicates the originating port, helping identify the service or application involved in the event.
* Protocol: Reveals the communication protocol used, such as SSH or HTTP, offering insights into the nature of the event.

![Log Structure Components](https://github.com/Justin-Boyd/DCI/blob/main/Images/Weeks/Week%202/Log%20Structure%20Components.png)

## Log Collectors

Log collectors are vital SIEM components in vario1Us environments, gathering real-time log data and securely transmittingi it for analysis. Specific ports are opened for secure transmission between less secure DMZ segments and more secure LAN areas. Log collectors handle log normalization, parsing, and secure storage, contributing to a comprehensive and secure log management strategy.

![Log Collectors](https://github.com/Justin-Boyd/DCI/blob/main/Images/Weeks/Week%202/Log%20Collectors.png)

## Log Types

Logs originate from diverse sources in IT environments, providing insights into system activities and security events. They include application logs, OS logs, and external logs, enhancing threat detection capabilities when integrated into centralized log management systems like SIEMs.
* Application Logs: Capture app events and user interactions.
* OS Logs: Record OS-specific activities and events.
* External Logs: Provide insights from external applications and services.

## Windows Event Logs

Windows event logs classify system events into distinct categories with assigned severity types. Events are organized based on their nature, aiding prioritization. Security events in Windows event logs offer insights into authentication, access control, and policy enforcement.
* Event Categories: Events are classified into categories like application, security, setup, system, and forwarded events.
* Categorized Information: These categories help organize and identify events.
* Severity Identification: Event types determine the event's severity.
* Security Insights: Security events provide details about authentication, access control, and policy enforcement.
* Remote Event Collection: Forwarded events enable the centralization of logs from remote computers for centralized analysis and monitoring.

![Windows Event Logs](https://github.com/Justin-Boyd/DCI/blob/main/Images/Weeks/Week%202/Windows%20Event%20Logs.png)

## Important Security Events

Windows event log IDs are unique numerical identifiers for specific security-related activities and incidents. These IDs help identify and categorize security events, facilitating detection and response. Several common security event IDs frequently appear in Windows event logs, each indicating a specific security event or incident:
* 4624 - Successful User Login: A user has successfully authenticated and gained access to the system.
* 4625 - Failed User Login Attempt: An unauthorized user has attempted to access the system but failed to provide valid credentials.
* 4672 - Special Privileges Assignment to a Newly Logged-On User: Often associated with administrative activities.
* 4700 - Scheduled Task Enablement: Could be a routine system operation or a potential security-related task.
* 1116 - Windows Defender Malware Detection Event: Detection and handling of malicious software.
* 5031 - Firewall Service Event: An application's incoming connections are blocked by the firewall, potentially preventing unauthorized access or network attacks.

## Event Logs Security Levels

* Information Logs - Record routine system events and activities, providing a detailed history of normal system operations.
* Warning Logs - Highlight events or conditions that require attention or may lead to issues if not addressed but do not necessarily indicate a system failure.
* Error Logs - Document critical issues and system errors, helping administrators identify and troubleshoot problems that affect system functionality.

## Log Gathering

Log gathering enables detailed system monitoring and threat detection. Tools like Splunk, integrated into SIEM systems, streamline this process by analyzing and correlating vast data sets. Key methods to ensure comprehensive data capture include:
* Syslog: Syslog can utilize both TCP and UDP protocols for log transmission, typically using port 514 as the default.
* Direct File Recording: Certain applications write logs directly to files, creating a record of system activities and events for later analysis.
* Database Retrievals: SIEM systems can log into databases and retrieve logs based on predefined queries, allowing for structured data retrieval and analysis from various sources.

## Consider the Real World Scenario

* Why is a structured log system key for Smith & Associates' cybersecurity monitoring and how can it be used for effective security analysis?
* What are the main roles of SIEM log collectors at Smith & Associates and why is secure log transmission important, especially between DMZ and LAN?
* Why is integrating application, OS, and external logs crucial in Smith & Associates' SIEM system for robust cybersecurity and network monitoring?

## Knowledge Check

What is the source port's role in a log structure?

A. To identify the user responsible for an event.

B. To specify the destination of network traffic.

C. To indicate the communication protocol used.

D. To identify the originating port, helping identify the service or application involved.

<details><summary>Answer</summary>
  <pre>
  D
  </pre>
</details>

What does the event ID 4625 represent in Windows event logs?

A. A successful user login.

B. A failed user login attempt.

C. The assignment of special privileges to a user.

D. Enabling of a scheduled task.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

Information logs record critical system errors that require immediate attention.

<details><summary>Answer</summary>
  <pre>
  False - Information logs capture routine system activities, not critical errors. Critical issues are typically recorded in "error" or "critical error" logs, designated for urgent system malfunctions or problems.
  </pre>
</details>

## Summary

* Log structure components include date/time, destination hostname, process ID, action, login user, source IP, source port, and protocol.
* Log collectors are vital for gathering real-time log data, ensuring secure transmission to the SIEM and handling log normalization and parsing.
* Logs from application, OS, and external sources provide valuable insights for network monitoring and security analysis, enhancing threat detection.
* Windows event logs categorize events into application, security, setup, system, and forwarded events, with event IDs signifying specific security events.
* Event log severity levels include verbose, information, warning, error, and critical error.
* Log gathering methods include syslog, file-based logs, and database retrieval, offering flexibility for log management and analysis.