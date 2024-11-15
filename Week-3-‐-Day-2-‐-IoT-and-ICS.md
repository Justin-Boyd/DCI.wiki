# Introduction to IoT

The Internet of Things (IoT) is a network of interconnected devices (things), ranging from simple household items to advanced industrial machinery, all with embedded sensors, software, and technology to communicate and exchange data over the internet. This system enhances efficiency and safety across various sectors, including consumer applications, agriculture, and industrial operations. With over 14 billion devices currently connected and numbers expected to grow exponentially, IoT represents a significant integration of technology into daily life and industry.

## IoT Usage

IoT encompasses the integration of interconnected devices in various fields, enhancing efficiency and automation. Some examples include:
* Smart home devices for improved comfort and security.
* Industrial IoT sensors for monitoring and optimizing manufacturing.
* Agricultural IoT for crop management and monitoring.
* Healthcare wearables for tracking patient health metrics.

## IoT Five-Layer Architecture

The five-layer architecture allows devices to share data, initiate actions, and communicate with one another over the internet. A good IoT architecture allows networks to operate securely and efficiently. The layers are:
1. Perception: Gathering data from IoT devices through sensors and other sources.
2. Transmission: Sending data securely and efficiently between IoT devices and systems.
3. Middleware: Facilitating communication and data processing within IoT architectures.
4. Application: Implementing IoT solutions and leveraging data for specific purposes.
5. Business: Aligning IoT strategies with business goals and objectives.

## IIoT

Industrial Internet of Things (IIoT) refers to the industrial application of the IoT. A complete IIoT system includes the following: 
* Sensors and devices
* Connectivity
* Data analysis and processing
* User interface

## IIoT System Components

* Edge Components: Manage all activities directly associated with the data source.
* Smart Gateway: Connects edge components to the cloud or data center.
* Connectors: The means by which collected data is sent to the gateway or cloud for processing.
* Data Processing: Analyzing collected data and producing useful information based on the data.
* User Interface: An interface through which users can manage sensors and make use of the data.

## IIoT Devices

IIoT devices enable automation through the use of sensors and controllers, encompassing applications such as:
* Traffic lights
* Surveillance cameras
* Engine and machine sensors
* Centrifuges

## Shodan

Shodan is a specialized search engine that conducts online scans of IoT devices utilizing randomized IPv4 addresses and port numbers. It features advanced filtering capabilities, while paid versions offer in-depth insights for enhanced threat intelligence.

![Shodan](https://github.com/Justin-Boyd/DCI/blob/main/Images/Weeks/Week%203/Shodan.png)

## Consider the Real World Scenario

* Considering Smith & Associates' scenario, how might the integration of IoT pose unique data security and privacy challenges?
* Considering Smith & Associates' commitment to IoT security, what particular vulnerabilities could arise within the company's operations regarding IIoT devices and what strategies could be employed to address those vulnerabilities?
* Given the importance of safeguarding client confidentiality for Smith & Associates, how can tools like Shodan proactively identify and mitigate potential threats in their IoT infrastructure?

## Knowledge Check

What is the primary objective of the Internet of Things (IoT)?

A. Enhancing security

B. Providing entertainment

C. Automating processes

D. Predicting the weather

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

Which of the following is NOT an IoT layer?

A. Transmission

B. Business

C. Encryption

D. Middleware

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

The number of IoT devices in use globally is expected to decrease in the coming years.

<details><summary>Answer</summary>
  <pre>
  False - According to current trends and forecasts, the number of IoT devices in use globally is expected to significantly increase in the coming years.
  </pre>
</details>

## Summary

* IoT is used in smart homes, industrial sensors, agricultural management, and healthcare wearables, enhancing efficiency and safety.
* The five layers of IoT are perception, transmission, middleware, application, and business, each serving a unique purpose in the IoT ecosystem.
* IIoT integrates sensors and devices with data analysis and user interfaces for industrial applications.
* IIoT system components include edge components, smart gateways, connectors, data processing, and user interfaces.
* IIoT devices are used for automation in various applications, such as traffic control, surveillance, and machine monitoring.
* Shodan is a search engine for IoT devices that scans and filters IoT devices for enhanced threat intelligence and security analysis.

# IoT Security

IoT security is the practice of safeguarding connected devices and networks in the Internet of Things from cyberthreats. Key aspects include:
* Device Vulnerability Management: Protecting devices with limited processing capabilities from attacks.
* Data Privacy: Ensuring the confidentiality and integrity of collected and transmitted data.
* Network Security: Securing the network against threats from compromised IoT devices.
* Device Authentication: Implementing robust methods for identifying and authenticating devices.
* Compliance and Updates: Adhering to regulations and maintaining regular software updates.

## Insufficient Security

Inadequate security stems from a lack of developer awareness and narrow perspective, supply chain vulnerabilities, and the utilization of insecure frameworks and third-party libraries, sometimes driven by a vendor's prioritization of efficiency over security.

## OWASP IoT Top 10 Vulnerabilities

The OWASP, or Open Web Application Security Project, is a non-profit organization dedicated to web application security, widely recognized for producing articles on web application vulnerabilities, including their influential list of the top 10 vulnerabilities in the IoT domain:
* Weak, guessable, or hard-coded passwords.
* Insecure network services.
* Insecure ecosystem interfaces.
* Lack of secure update mechanism.
* Use of insecure or outdated components.
* Insufficient privacy protection.
* Insecure data transfer and storage.
* Lack of device management.
* Insecure default settings.
* Lack of physical hardening.

## IoT Attacks

An IoT attack refers to a malicious attempt to exploit vulnerabilities in internet-connected devices. Attackers may seize control of the device, steal sensitive data, or use it as part of a botnet for other harmful purposes.

IoT Attack Vectors:
* Device hardware.
* Web attacks on the user interface (UI).
* Missing or weak encryption.
* Firmware updates.

Common IoT Attacks:
* Man-in-the-middle (MiTM) on unencrypted communication components.
* Denial-of-service/distributed denial-of-service (DoS/DDoS) on IoT devices and using them as botnets.
* Replay attacks on authentication messages.

## IoT Attacks Mitigation

* Implement Strong Encryption: Use strong encryption for all data in transit to prevent interception during MiTM attacks.
* Employ Robust Authentication Protocols: Utilize advanced authentication methods to secure communication and prevent replay attacks on authentication messages.
* Network Segmentation: Isolate IoT devices on different subnets to reduce the risk and impact of DoS/DDoS attacks.
* Regular Firmware and Software Updates: Keep all IoT devices updated to protect against known vulnerabilities and reduce the risk of being used in botnets.
* Use Timestamps or Nonces in Authentication: Incorporate unique timestamps or nonce values (random values generated anew for each use) in authentication messages to prevent replay attack.

## IoT Attacks vs Traditional IT Attacks

IoT attacks differ from traditional IT attacks in several ways:
* Limited Security Features: IoT devices often have less processing power and fewer security features, rendering them more vulnerable.
* Device Diversity: The wide variety of IoT devices, with different operating systems and connectivity options, complicates standardized security.
* Physical Consequences: Attacks on IoT devices, especially those in critical infrastructure, can have serious physical impacts, unlike most IT attacks which target data or service disruption.
* Legacy Device Vulnerability: Many IoT devices have longer lifespans and may not receive regular updates, increasing their susceptibility to attacks.

## IoT Security Best Practices

To prevent IoT attacks, it is important to follow IoT security best practices:
* Prioritize research, investment, and a comprehensive security plan.
* Separate IoT devices from the corporate network using VLANs and ACLs to contain potential threats.
* Only allow internet access for IoT devices when it is necessary for their operation.
* Ensure proper management of IoT devices, restrict vendor access, and apply standard security measures, such as IPSs, firewalls, vulnerability scanners, and network access control (NAC).
* Regularly remove end-of-life (EOL) and deprecated devices, applications, and operating systems to maintain network integrity and security.

## Consider the Real World Scenario

* How does the diversity of IoT devices impact the development and implementation of security measures in a law firm like Smith & Associates?
* In what ways can IoT devices in critical infrastructure pose unique security challenges and how should these be addressed to protect client data?

## Knowledge Check

Which of the following is part of the OWASP IoT Top 10 Vulnerabilities?

A. Lack of physical hardening.

B. Insecure default settings.

C. Lack of device management.

D. All of the above.

<details><summary>Answer</summary>
  <pre>
  D
  </pre>
</details>

Which of the following is a common IoT attack vector?

A. Middleware

B. Phishing emails

C. Unencrypted communication

D. Password theft

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

IoT devices often have longer lifespans and may not receive regular updates, making them more vulnerable to attacks.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* IoT security involves protecting connected devices and networks in the Internet of Things from cyberthreats.
* Inadequate security in IoT results from a lack of developer awareness, narrow perspectives, supply chain vulnerabilities, and the use of insecure frameworks and third-party libraries.
* The OWASP IoT Top 10 Vulnerabilities list includes weaknesses like weak passwords, insecure network services, lack of secure update mechanisms, and more.
* An IoT attack is a malicious attempt to exploit vulnerabilities in internet-connected devices.
* Vulnerabilities in IoT include device hardware, web attacks, unencrypted communication, and firmware issues. Common IoT attacks include MiTM, DoS/DDoS, and replay.
* The nature of IoT devices makes IoT attacks particularly challenging compared to traditional IT attacks.
* Best practices in IoT security encompass research, investment, planning for secure IoT, network segregation, proper management, and the application of security measures.

# Industrial Control Systems (ICS)

Industrial control systems (ICS) oversee and regulate industrial machinery, seamlessly combining hardware, software, and network components while enabling remote support and management of vital infrastructure.

## ICS Components

* Programmable Logic Controllers (PLCs): Versatile ICS devices that control and monitor various industrial processes and machinery, from manufacturing lines to HVAC systems.
* Supervisory Control and Data Acquisition (SCADA) Systems: Provide real-time monitoring and control of critical infrastructure, such as power plants, water treatment facilities, and oil refineries.
* Distributed Control Systems (DCS): Prevalent in process industries like chemical manufacturing and power generation where it manages complex processes across multiple locations.
* Human Machine Interfaces (HMIs): Offer a user-friendly interface to interact with industrial machines and systems, allowing operators to efficiently monitor and control processes.
* Industrial Communication Networks: Facilitate data exchange and communication among various industrial devices and systems, ensuring seamless coordination in manufacturing and production environments.

## Industrial Applications of IoT

IoT technology helps optimize operations and increase efficiency in both IIoT and ICS environments. This includes employing remote asset monitoring in challenging conditions and implementing predictive maintenance strategies. These measures enhance safety and lead to significant cost savings, creating a seamless integration between IoT and ICS for streamlined operational processes.

## ICS Security in IoT-Integrated Environments

Security emerges as a critical aspect in the integration of ICS and IoT technology. When ICS components are linked to IoT, they improve operational efficiency but also open up new avenues for cyberthreats. As systems become more interconnected with the internet and larger networks, the risks of unauthorized access and data breaches increase. This shift requires a more robust security posture to protect these critical systems from cyber sabotage.

## The Role of ICS Protocols

ICS protocols are essential for reliable communication in industrial environments. They standardize data transmission and control actions, ensuring operational efficiency, safety, and risk minimization in processes like manufacturing and power generation. These protocols are key to the smooth functioning of modern industrial operations.

## ICS Protocols

* Modbus: A widely used serial communication protocol that facilitates data exchange between devices in industrial automation systems.
* Distributed Network Protocol 3 (DNP3): Primarily used in the utility and energy sectors, DNP3 enables efficient communication between remote devices and control centers.
* Profibus: Commonly applied in manufacturing and process industries, Profibus is a versatile protocol for high-speed data exchange among industrial devices.
* CAN bus: Often used in automotive and manufacturing environments, CAN provides a robust communication protocol for real-time control and monitoring.
* EtherNet/lP: A protocol that combines standard ethernet and industrial automation capabilities, making it suitable for various industrial applications.

## The Role of ICS Protocols in Cybersecurity

ICS protocols are pivotal in securing industrial control systems, especially in IoT-integrated environments. They go beyond facilitating communication, playing a key role in ensuring system security and resilience:
* Data Integrity and System Functionality: These protocols include features to protect data integrity and maintain system control.
* Robust Security Measures: Implementation of strong encryption and secure authentication methods is crucial.
* Continuous Monitoring: Ongoing system monitoring is vital to defend against both physical and cyberthreats in IoT and ICS ecosystems.

## Consider the Real World Scenario

* Which ICS components and protocols in a company's network might be vulnerable and what measures could mitigate these risks?
* What best practices should be adopted to secure a company's IIoT and ICS against cyberthreats?

## Knowledge Check

What is the primary role of Human Machine Interfaces in ICS?

A. Real-time monitoring and control.

B. Hardware management.

C. Internet connectivity.

D. Predictive maintenance.

<details><summary>Answer</summary>
  <pre>
  A
  </pre>
</details>

Which of the following ICS protocols is specifically designed for systems lacking internet connectivity?

A. Ethernet/IP

B. DNP3

C. Profibus

D. Modbus

<details><summary>Answer</summary>
  <pre>
  D
  </pre>
</details>

Distributed Control Systems (DCS) are commonly found in industries like chemical manufacturing and power generation.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* Industrial control systems (ICS) manage industrial machinery, combining hardware, software, and networking for remote support and management of critical 
* infrastructure.
* ICS components include PLCs, SCADA systems, DCS, HMIs, and industrial communication networks, which play crucial roles in overseeing and controlling industrial processes.
* IoT can streamline operations, enhance efficiency, and enable remote asset monitoring and predictive maintenance.
* Examples of ICS protocols include Modbus, DNP3, Profibus, CAN, and Ethernet/IP, with some designed for systems lacking internet connectivity.

# Firmware

Firmware is a semi-permanent software residing on dedicated board flash memory that instructs devices on how to interact with other hardware and software, typically requiring less frequent updates than software updates. Firmware ensures stable and reliable interactions between software and hardware components in ICS. Firmware governs device operations within ICS, requiring fewer updates than regular software, which is vital for maintaining consistent industrial process control.

## Where Does Firmware Reside?

* Routers: Firmware is integral to routers, governing their network functions.
* Computers: Firmware exists in computers, managing essential hardware interactions.
* Washing Machines: Even washing machines utilize firmware to control various operations.
* Televisions: Televisions rely on firmware for features and performance enhancements.
* Most Electronic Devices: Firmware is ubiquitous in electronic devices, serving as their essential software component.

## Obtaining Firmware

Firmware can be obtained through various means:
* Download from Vendors: Manufacturers often provide firmware updates and downloads on their official websites.
* Dump from Device: Firmware can be extracted from the device's internal memory or storage.
* Sniff over the Air (OTA): Some firmware updates are transmitted wirelessly and can be captured during over-the-air updates.
* Reverse Engineering: In certain situations, firmware may be reverse engineered to understand its inner workings or modify it for custom use.
* OpenWrt: OpenWrt is a website known for offering alternative firmware options for home routers, allowing users to enhance their router's capabilities.

## Firmware Information Gathering

Effective firmware analysis requires comprehensive information gathering. Detailed firmware data is essential for understanding its structure, functionality, and potential vulnerabilities. Entropy is an analysis tool that detects compressed or encrypted firmware data by measuring its randomness. Understanding compression and encryption is crucial as firmware can be encrypted for security purposes. Common encryption methods in firmware include XOR and AES. We can better assess the firmware's integrity and security by analyzing these aspects.

![Firmware Information Gathering](https://github.com/Justin-Boyd/DCI/blob/main/Images/Weeks/Week%203/Firmware%20Information%20Gathering.png)

## Embedded File Systems

Embedded systems are specialized computing units that perform dedicated functions within larger systems. Embedded file systems are often used in conjunction with firmware to enable storage and retrieval of data on embedded devices. The following are commonly used embedded file systems:
* SquashFS: A compressed, read-only file system used in embedded systems and Linux distributions.
* Cramfs: A simple, read-only file system designed for simplicity and space efficiency.
* Journalling Flash File System 2 (JFFS2): A file system optimized for NANO flash memory, often used in embedded Linux systems.
* Yet Another Flash File System 2 (YAFFS2): A NANO flash-specific file system designed for reliability and performance.
* ext2: A second extended file system used in Linux for storing files and directories.

## Hard-Coded Secrets

Embedding sensitive information, such as passwords, encryption, or API keys, directly in an application's source code is called hard-coded secrets. This practice can lead to long-term vulnerabilities due to the semi-permanent nature of firmware and the challenges in regularly updating it. Secure coding practices are crucial in firmware development to prevent unauthorized access or control over the hardware.

Examples:
* Sensitive URLs
* Encryption algorithms
* Authentication and authorization mechanisms
* Access tokens
* Credentials
* Local pathnames
* Environment details
* API and encryption keys

## Firmware Attacks

Why? - Firmware breaches provide high-level privileges, stronger persistence, and better chances of bypassing security controls.
How? - Attackers must create a path to the firmware. There are a few ways to do this:
* Software-down, such as exploiting a lack of updates and patches.
* Hardware-up, such as injecting malicious firmware via a USB device.

Firmware can be breached to allow attackers to access systems, often without the owner knowing about it.

## Firmware Examination Common Tools

Tools that can be used to examine firmware include the following:
* dd: The dd command is a versatile tool for copying and converting data.
* Hexdump: Hexdump is used to display and analyze the hexadecimal content of files.
* strings: The strings command extracts human-readable strings from binary files.
* Binwalk: Binwalk is a tool for analyzing and extracting data from binary firmware images.
* QEMU: QEMU is an open-source emulator that allows users to run virtual machines and test software on different architectures.

## Consider the Real World Scenario

* In what ways can hard-coded secrets in Smith & Associates' software pose security risks?
* Why might attackers target the firmware in a company's IoT and ICS devices?

## Knowledge Check

What is the primary purpose of firmware in electronic devices?

A. To provide regular software updates.

B. To manage hardware interactions.

C. To ensure internet connectivity.

D. To store user data.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

Which tool is commonly used to analyze and extract data from binary firmware images?

A. Hexdump

B. QEMU

C. dd

D. strings

<details><summary>Answer</summary>
  <pre>
  D
  </pre>
</details>

Hard-coded secrets in software code can include access tokens and API keys.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* Firmware serves as semi-permanent software in electronic devices, residing on dedicated flash memory and providing essential instructions.
* Obtaining firmware can be achieved through various methods, including downloading from vendors, dumping from devices, capturing during OTA updates, or reverse engineering.
* Different embedded file systems like SquashFS, Cramfs, JFFS2, YAFFS2, and ext2 are used for managing firmware data.
* Firmware can be attacked to gain high-level privileges and attackers may exploit vulnerabilities in firmware through software or hardware means.
* Hard-coded secrets in software code, such as sensitive URLs and access tokens, can pose significant security risks.
* Information gathering about firmware is crucial for in-depth analysis, including measuring entropy and handling encryption.
* Common tools like dd, Hexdump, Strings, Binwalk, and QEMU are used in firmware analysis and manipulation.
