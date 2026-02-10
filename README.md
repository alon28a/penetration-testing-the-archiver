# Linux Privilege Escalation – SUID Misconfiguration

## 📌 Overview
Academic penetration testing project conducted in a controlled lab environment.
The goal was to identify and exploit local privilege escalation vulnerabilities
on a Linux system.

## 🎯 Scope
- Target: Linux system (lab environment)
- Access level: Standard user (ralph)
- Testing type: Black-box / Local enumeration

## 🛠 Tools Used
- Linux enumeration techniques
- Manual privilege escalation
- File permission analysis

## 🔍 Key Findings
- Critical: Misconfigured SUID binary
- High: Privilege escalation to admin user

## 🧠 Methodology
### 1. Reconnaissance
- Enumeration of user permissions and executable files
- Identification of binaries with elevated privileges
- Review of file permissions and SUID bits

### 2. Vulnerability Identification
- Detection of a misconfigured SUID binary (`archive`)
- Identification of improper access control and unsafe file path handling

### 3. Exploitation
- Execution of the SUID binary with user-level access
- Manipulation of file paths to access restricted directories
- Extraction of sensitive files from the admin account, including bash history

### 4. Impact Analysis
- Full privilege escalation to administrative-level access
- Exposure of sensitive system and user data
- Potential for complete system compromise

### 5. Reporting
- Documentation of vulnerabilities, exploitation steps, and evidence
- Risk assessment and remediation recommendations

  ## 🔗 OWASP Top 10 Mapping
  - **A01: Broken Access Control**
  - Improper enforcement of permissions via SUID binary
  - Unauthorized access to admin-level resources

- **A03: Injection**
  - Potential for command injection through unsafe input handling

- **A05: Security Misconfiguration**
  - Misuse of SUID bit on non-essential executable
  - Lack of least-privilege enforcement

  ## 📚 Lessons Learned
- SUID misconfigurations remain a critical and often overlooked attack vector
- Even a single improperly configured binary can lead to full system compromise
- Proper input validation and least-privilege principles are essential in system security
- Enumeration is a key phase in penetration testing and often leads to high-impact findings
- Secure configuration is just as important as secure coding

  
## 📄 Full Report
The complete penetration testing report is available in the `report/` directory.

## ⚠️ Disclaimer
This project was performed in a legal and controlled environment for educational purposes only.
