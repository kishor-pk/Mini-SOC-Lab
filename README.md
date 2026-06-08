# Mini SOC Lab

## Overview

This project demonstrates the creation of a Mini Security Operations Center (SOC) Lab using Kali Linux, Windows, Splunk Enterprise, and Splunk Universal Forwarder.

The objective of this lab is to simulate security events, collect logs, monitor activities through a SIEM platform, and perform basic incident investigations.

## Lab Architecture

Kali Linux (Attacker)

⬇️

Windows Client (Target)

⬇️

Splunk Universal Forwarder

⬇️

Splunk Enterprise

## Technologies Used

* Kali Linux
* Windows
* Splunk Enterprise
* Splunk Universal Forwarder
* Nmap

## Security Scenarios

### Authentication Monitoring

* Generated failed login attempts on Windows.
* Collected Windows Security Events in Splunk.
* Investigated authentication failures and successful logins.

### Reconnaissance Detection

* Performed Nmap scanning from Kali Linux.
* Investigated reconnaissance activity.
* Documented findings and recommendations.

## Screenshots

### Failed Login Investigation

<img width="1914" height="990" alt="failed_login_events" src="https://github.com/user-attachments/assets/f4d2731f-74fe-42d8-bdae-455e928c43b2" />


### Successful Login Investigation

<img width="1908" height="989" alt="successful_login_events" src="https://github.com/user-attachments/assets/b22f7239-0d50-42ca-bd29-37d6151c7beb" />


### Nmap Reconnaissance Activity

<img width="1458" height="579" alt="nmap_scan_kali" src="https://github.com/user-attachments/assets/f0a749c4-8472-4894-a33c-2c273adc4541" />


### Splunk Dashboard

<img width="1910" height="985" alt="splunk_dashboard_overview" src="https://github.com/user-attachments/assets/23be0190-f1b0-495b-8614-175df9f644f2" />


## Skills Demonstrated

* SIEM Monitoring
* Log Analysis
* Security Event Investigation
* Threat Detection
* Incident Analysis
* Vulnerability Assessment
* Network Reconnaissance Detection

## Conclusion

This project demonstrates practical experience in monitoring, investigating, and documenting security events using a centralized logging platform.
