# Nmap Reconnaissance Investigation

## Incident Summary

Reconnaissance activity was simulated using Nmap against a Windows endpoint.

## Objective

Identify indicators of network scanning and reconnaissance activity.

## Investigation Steps

1. Performed Nmap scans from Kali Linux.
2. Conducted service discovery against the target host.
3. Monitored security events through Splunk.
4. Reviewed network activity and scan results.

## Findings

* Multiple ports were probed during a short time period.
* Service discovery activity was observed.
* Reconnaissance behavior matched common attacker enumeration techniques.

## Security Impact

Reconnaissance is typically the first stage of a cyber attack and is used to identify:

* Open ports
* Running services
* Potential attack vectors

## Recommendations

* Restrict unnecessary services.
* Harden exposed systems.
* Monitor for repeated scanning behavior.
* Configure detection rules for reconnaissance activity.

## Outcome

Reconnaissance activity was successfully simulated, detected, documented, and analyzed.
