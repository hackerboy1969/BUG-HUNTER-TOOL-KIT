# BUG-HUNTER-TOOL-KIT
BUG HUNTER TOOL KIT is an advanced Bash-based web security reconnaissance and vulnerability assessment framework for ethical hackers, penetration testers, and bug bounty researchers. It integrates multiple security utilities for asset discovery, endpoint analysis, security testing, and reporting.

# BUG HUNTER TOOL KIT v5.1

## Overview

BUG HUNTER TOOL KIT is a Bash-based security automation framework developed for web security reconnaissance, vulnerability assessment, and authorized penetration testing.

The toolkit combines multiple security utilities into a unified command-line workflow to help security researchers perform structured assessments.

## Key Features

- Subdomain Enumeration
- URL and Endpoint Discovery
- JavaScript Analysis
- Port and Service Scanning
- Technology Fingerprinting
- WAF Detection
- XSS Detection
- SQL Injection Assessment
- SSRF and LFI Checks
- IDOR and Broken Access Control Classification
- OAuth and API Security Analysis
- Admin Panel Discovery
- HTML and Markdown Reporting

## Project Structure

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/8d4845ee-1055-4a47-9daf-9cb3f04d1f5c" />


## Requirements

- Linux operating system
- Bash 5+
- curl
- jq
- Python 3
- Go
- Git
- Nmap
- FFUF
- Nuclei
- Subfinder
- HTTPX
- DNSX
- Katana
- SQLMap

Additional utilities are installed through the setup script.

## Installation

```bash
git clone https://github.com/YOUR_USERNAME/BUG-HUNTER-TOOL-KIT.git

cd BUG-HUNTER-TOOL-KIT

chmod +x setup.sh
chmod +x "bug hunter tool kit.sh"

sudo bash setup.sh
```

## Usage

Display help:

```bash
./bug hunter tool kit.sh --help
```

Reconnaissance and detection without active fuzzing:

```bash
./bug hunter tool kit.sh-d example.com --no-exploit
```

Quick scan:

```bash
./bug hunter tool kit.sh -d example.com --quick
```

Subdomain enumeration:

```bash
./bug hunter tool kit.sh -d example.com -sub
```

URL collection:

```bash
./bug hunter tool kit.sh -d example.com -url
```

JavaScript analysis:

```bash
./bug hunter tool kit.sh -d example.com -js
```

Port scanning:

```bash
./bug hunter tool kit.sh -d example.com -ports
```

Admin panel discovery:

```bash
./bug hunter tool kit.sh-d example.com --admin
```

Report generation:

```bash
./bug hunter tool kit.sh -d example.com -report
```

## Configuration

The toolkit supports additional options:

- `--threads` : Configure thread count.
- `--rate` : Configure request rate.
- `--timeout` : Configure connection timeout.
- `--proxy` : Configure proxy routing.
- `--header` : Add custom HTTP headers.
- `--cookie` : Provide an authorized session cookie.
- `--wordlist` : Specify a custom wordlist.
- `--silent` : Display findings with reduced output.
- `--no-banner` : Disable the ASCII banner.

## Intended Audience

- Cybersecurity Students
- Ethical Hackers
- Bug Bounty Researchers
- Penetration Testers
- Web Application Security Researchers
- Security Professionals

## Responsible Use

This project is intended exclusively for authorized security testing, educational research, and defensive security assessments.

Only test systems that you own or have explicit written permission to assess.

Do not use this toolkit against unauthorized targets.

The default full-scan mode includes active testing and automatic exploitation capabilities. Understand the scope and impact of each scan mode before execution.

## Author

**Yaswanth Maruthi**

Cybersecurity Researcher | Ethical Hacking | Bug Bounty

GitHub: https://github.com/hackerboy1969

## Disclaimer

The author is not responsible for misuse, unauthorized access, or damage caused by improper use of this software.

Users are responsible for complying with applicable laws, policies, and authorization requirements.
