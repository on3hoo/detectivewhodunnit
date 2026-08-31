# Web Enumeration Using Gobuster and ffuf

## Overview

This lab demonstrates practical **web content enumeration** against a locally hosted DVWA (Damn Vulnerable Web Application) instance using **Gobuster** and **ffuf**.

The objective was to discover hidden directories, files, endpoints, backup files, and restricted resources that may not be visible through normal website navigation.

The experiment also included:

- HTTP response-code analysis
- Manual validation of discovered resources
- Identification of false positives
- Authenticated enumeration using a valid DVWA session
- Comparison of accessible and restricted resources

---

## Lab Environment

| Component | Details |
|---|---|
| Attacker Machine | Kali Linux |
| Target | DVWA |
| Target URL | `http://127.0.0.1:4280/` |
| DVWA Deployment | Docker |
| Enumeration Tools | Gobuster, ffuf |
| Wordlists | SecLists |
| Proxy Tool | Burp Suite |
| Validation Tool | curl |

> This experiment was performed only against a locally hosted and intentionally vulnerable DVWA environment.

---

# 1. Installing the Required Tools

The required enumeration tools and wordlists were installed using:

```bash
sudo apt update
sudo apt install gobuster ffuf seclists -y
