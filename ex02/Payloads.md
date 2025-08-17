# Server-Side Request Forgery (SSRF) + Local File Inclusion (LFI) Payloads Documentation

## Vulnerability Analysis

- **Target Application**: Flask URL Fetching Application
- **Vulnerability Type**: Server-Side Request Forgery (SSRF) + Local File Inclusion (LFI)
- **Attack Vector**: Unvalidated URL parameter allowing arbitrary protocol access

## Successful Payloads

### 1. System Password File Access
```
file:///etc/passwd
```
**Impact**: Reads system user accounts and configuration

### 2. System Shadow File Access
```
file:///etc/shadow
```
**Impact**: Exposes hashed user passwords

## Root Cause Analysis

### Unsafe URL Processing
```python
response = requests.get(url, allow_redirects=False)
if url.startswith('file:///'):
    file_path = url[7:]
    file_content = open(file_path, 'r').read()
```

- No Protocol Validation
- No IP Address Filtering  
- Direct File System Access
- No Access Control Implementation

## Attack Scenarios

### Scenario 1: Data Exfiltration
- Read sensitive system files (`/etc/passwd`, `/etc/shadow`)
- Access application configuration files
- Extract database credentials and API keys
- Retrieve SSH private keys

### Scenario 2: Internal Network Compromise
- Scan internal network services
- Access cloud metadata services
- Bypass network security controls
- Identify vulnerable internal systems

### Scenario 3: Privilege Escalation
- Read administrator SSH keys
- Access system configuration files
- Retrieve application source code
- Discover internal service credentials

### Scenario 4: Cloud Environment Exploitation
- Access AWS/GCP/Azure metadata services
- Retrieve IAM credentials
- Enumerate cloud resources
- Lateral movement within cloud infrastructure
