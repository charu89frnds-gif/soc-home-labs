# Lab 1: Failed Login Investigation

## Objective
Simulate failed logins and investigate them in Windows Security logs.

## Tools Used
Windows, Command Prompt, auditpol, runas, Event Viewer

## Steps
1. Enabled logon auditing with auditpol.
2. Made failed login attempts for "fakeuser" with runas.
3. Filtered the Security log for event ID 4625.
4. Checked event ID 4624 for successful logins.

## Findings
- Number of failed attempts: 3
- Time: 16 December 2026, about 2:04 PM
- Account: fakeuser
- Logon Type: 2
- Status: 0xC000006D
- Sub Status: 0xC0000064 (user name does not exist)
- Logon Process: seclogo
- Successful logins for this account: none found

## Analysis
This lab was done on my own computer. Three failed attempts are a small simulation, not a real brute-force attack.

## Recommended Action
No containment needed. In a real case, check the source and other targeted accounts, and escalate if attempts continue.

## What I Learned
- How to enable logon auditing with auditpol.
- That Event ID 4625 is a failed login and 4624 is a successful one.
- That Logon Type shows how the login was attempted.
- That Sub Status 0xC0000064 means the user name does not exist.
- That I should check for a successful login before reaching a conclusion.
- That a space in the wrong place can make a command fail.

## Screenshots


