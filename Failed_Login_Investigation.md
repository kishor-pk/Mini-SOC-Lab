# Failed Login Investigation

## Incident Summary

Multiple failed authentication attempts were detected on a Windows endpoint.

## Objective

Identify suspicious authentication activity and determine potential security risks.

## Investigation Steps

1. Generated multiple failed login attempts on the Windows system.
2. Collected Windows Security Logs using Splunk Universal Forwarder.
3. Investigated authentication-related events in Splunk.
4. Correlated failed and successful login events.

## Findings

* Multiple authentication failures were observed.
* Event ID 4625 indicated failed login attempts.
* Successful login events were also identified through Event ID 4624.
* Repeated authentication failures occurred within a short time period.

## Security Impact

Repeated failed logins may indicate:

* Password guessing
* Brute-force attacks
* Unauthorized access attempts

## Recommendations

* Implement account lockout policies.
* Enforce strong password requirements.
* Monitor repeated failed authentication events.
* Configure alerts for abnormal login activity.

## Outcome

Authentication-related events were successfully detected and investigated using Splunk.
