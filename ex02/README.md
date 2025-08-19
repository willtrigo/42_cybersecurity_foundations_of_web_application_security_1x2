# Server-Side Request Forgery (SSRF) + Local File Inclusion (LFI) Vulnerability Analysis - Cybersecurity 1x2

## Overview

This comprehensive analysis demonstrates Server-Side Request Forgery (SSRF) and Local File Inclusion (LFI) vulnerabilities in a Flask web application. The assessment provides professional exploitation methodologies and comprehensive reporting capabilities for educational cybersecurity purposes.

## Features

- **Dual Vulnerability Assessment**: Professional payload collection covering SSRF and LFI exploitation methods
- **Systematic Vulnerability Testing**: Manual testing approaches for thorough assessment
- **Comprehensive Documentation**: Step-by-step exploitation methodology
- **Professional Analysis**: Complete vulnerability assessment and risk evaluation
- **Multiple Attack Vectors**: File system access, internal network reconnaissance, service discovery

## Prerequisites

### System Requirements

- Python 3.8 or higher
- Flask application running
- Web browser (Chrome, Firefox, Safari, or Edge)
- Terminal/Command line access

### Application Dependencies

```bash
# Verify Python installation
python3 --version

# Install required packages
pip install flask requests
```

## Usage

### 1. Environment Setup

```bash
# Start the vulnerable application
(cd ex02/cyber1x2.1.00/; ./start.sh) 

# Expected output verification
curl http://localhost:5000/
```

### 2. Testing the Payloads

#### Method 1: Local File Inclusion (LFI) Exploitation

1. Navigate to application URL (http://localhost:5000/)

2. Enter the following LFI payload in the URL input field:

```
file:///etc/passwd
```

3. Click "Fetch URL"

4. **Expected result**: Contents of `/etc/passwd` displayed in the response

#### Method 2: Advanced File System Access

1. Enter advanced LFI payload:

```
file:///proc/version
```

2. **Expected result**: System kernel version information

### 3. Stopping the Application

```bash
# If using Docker
docker kill cyber1x2100-ssrf-lfi-app-1
```

## Troubleshooting

- **Port 5000 already in use**: Stop other services using port 5000 or change application port
- **Permission denied**: Ensure proper file permissions for application files
- **Connection refused**: Verify target services are running and accessible
- **File not found**: Check file paths and permissions on target system

## Vulnerability Classification

### OWASP Classification

- **OWASP Top 10**: A10:2021 - Server-Side Request Forgery (SSRF) / A03:2021 - Injection (LFI)
- **CWE Classification**: CWE-918 - Server-Side Request Forgery (SSRF) / CWE-22 - Path Traversal (LFI)
- **Vulnerability Types**: Server-Side Request Forgery (SSRF) + Local File Inclusion (LFI)
- **Severity**: High (CVSS 3.1 Base Score: 8.6)

## Technical Description

### What is Server-Side Request Forgery (SSRF) + Local File Inclusion (LFI)?

SSRF occurs when an application can be induced to make requests to unintended locations, while LFI allows attackers to include local files on the target server. In this application, this combination allows:

- Arbitrary file read operations via file:// protocol
- Internal network reconnaissance via HTTP requests
- Access to internal services and cloud metadata
- Sensitive configuration file disclosure
- Port scanning of internal infrastructure

### Application Specifics

These vulnerabilities exist because:

- The application accepts arbitrary URLs without validation
- File protocol access is enabled (`file:///`)
- No whitelist of allowed destinations exists
- Direct file system access is permitted without access controls

## Impact Assessment

### Immediate Technical Risks

- Sensitive file disclosure (/etc/passwd, /etc/shadow, configuration files)
- Internal network service discovery and enumeration
- Access to cloud metadata services (AWS, GCP, Azure)
- System information enumeration and application source code exposure

### Enterprise Business Impact

- Data breaches of sensitive system and application data
- Complete mapping of internal infrastructure
- Regulatory compliance violations (GDPR, PCI-DSS, HIPAA)
- Reputation damage and loss of customer trust

## Conclusion

This professional SSRF and LFI vulnerability analysis demonstrates critical security flaws when applications accept user-controlled URLs without proper validation. The assessment highlights the importance of implementing proper input validation, network controls, and secure coding practices.

## References

- [OWASP SSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)
- [OWASP Path Traversal](https://owasp.org/www-community/attacks/Path_Traversal)
- [CWE-918: Server-Side Request Forgery (SSRF)](https://cwe.mitre.org/data/definitions/918.html)
- [CWE-22: Improper Limitation of a Pathname to a Restricted Directory](https://cwe.mitre.org/data/definitions/22.html)
