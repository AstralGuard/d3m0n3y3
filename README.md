markdown# 🔒 D3M0N3Y3 - Advanced Keystroke Analysis Tool

<div align="center">

![Version](https://img.shields.io/badge/version-2.0-red.svg)
![Python](https://img.shields.io/badge/python-3.8+-blue.svg)
![License](https://img.shields.io/badge/license-Educational-yellow.svg)
![Platform](https://img.shields.io/badge/platform-Linux%20%7C%20macOS-lightgrey.svg)

**🎓 AstralGuard Cyber Academy - Security Research & Education**

*Professional keystroke monitoring tool for authorized security testing and awareness training*

[Features](#-features) • [Installation](#-installation) • [Configuration](#-configuration) • [Usage](#-usage) • [Documentation](#-documentation)

</div>

---

## ⚠️ CRITICAL LEGAL DISCLAIMER
```
╔═══════════════════════════════════════════════════════════════════════╗
║                                                                       ║
║  ⚠️  WARNING: AUTHORIZED USE ONLY                                     ║
║                                                                       ║
║  This tool is designed EXCLUSIVELY for:                              ║
║  • Educational purposes in controlled environments                   ║
║  • Authorized security testing with explicit written consent         ║
║  • Security awareness training programs                              ║
║                                                                       ║
║  UNAUTHORIZED USE IS ILLEGAL AND UNETHICAL                           ║
║                                                                       ║
║  By using this software, you agree to:                               ║
║  ✓ Obtain explicit written permission before deployment              ║
║  ✓ Comply with all applicable laws and regulations                   ║
║  ✓ Use only in environments you own or have authorization to test    ║
║                                                                       ║
║  Violations may result in:                                           ║
║  • Criminal prosecution under computer fraud laws                    ║
║  • Civil liability                                                   ║
║  • Academic/professional consequences                                ║
║                                                                       ║
╚═══════════════════════════════════════════════════════════════════════╝
```
<img width="1451" height="591" alt="d3m0n3y3" src="https://github.com/user-attachments/assets/c703ff84-b01e-4b54-b09e-d24440ae67eb" />

---

## 🎯 Features

<table>
<tr>
<td width="50%">

### 🔑 Core Capabilities
- ⌨️ **Real-time Keystroke Monitoring**
- 📊 **Comprehensive System Profiling**
- 📧 **Automated Email Reporting**
- 🎨 **Professional HTML Reports**
- 🔒 **Password-Protected Termination**

</td>
<td width="50%">

### 🛡️ Security Features
- 🤫 **Stealth Operation Mode**
- 🧵 **Multi-threaded Architecture**
- 💾 **In-Memory Data Storage**
- 🔐 **Encrypted Communication**
- ⏱️ **Configurable Flush Intervals**

</td>
</tr>
</table>

### 📋 System Information Collection

D3M0N3Y3 collects comprehensive device intelligence including:

| Category | Data Points |
|----------|-------------|
| 💻 **System** | Hostname, OS, Version, Architecture, Uptime |
| ⚙️ **Hardware** | CPU Model, RAM Capacity, Disk Space, Screen Resolution |
| 🌐 **Network** | Local IP, External IP, MAC Address, Hostname |
| 👤 **User** | Logged-in User, Python Version, Collection Timestamp |

---

## 📦 Installation

### Prerequisites
```bash
# System Requirements
- Python 3.8 or higher
- Linux or macOS operating system
- Active internet connection
- SMTP email account (Gmail recommended)
```

### Step 1️⃣ - Clone Repository
```bash
git clone https://github.com/yourusername/d3m0n3y3.git
cd d3m0n3y3
```

### Step 2️⃣ - Install Dependencies

#### Using pip (Recommended)
```bash
pip install -r requirements.txt
```

#### Manual Installation
```bash
pip install pynput python-dotenv
```

### Step 3️⃣ - Verify Installation
```bash
python3 --version  # Should be 3.8+
python3 -c "import pynput; print('✓ Dependencies OK')"
```

---

## ⚙️ Configuration

### 🔐 Email Setup

D3M0N3Y3 requires SMTP credentials for report delivery. We recommend using **Gmail** with an **App Password**.

#### 📧 Gmail Configuration (Recommended)

1. **Enable 2-Factor Authentication**
   - Go to: https://myaccount.google.com/security
   - Enable 2-Step Verification

2. **Generate App Password**
   - Visit: https://myaccount.google.com/apppasswords
   - Select "Mail" and "Other (Custom name)"
   - Name it "D3M0N3Y3"
   - Copy the 16-character password

3. **Create Environment File**

Create a `.env` file in the project root:
```bash
touch .env
nano .env
```

4. **Add Configuration**
```env
# Email Configuration
EMAIL_SENDER=your.email@gmail.com
EMAIL_RECEIVER=target.email@gmail.com
EMAIL_PASSWORD=your_16_char_app_password
EMAIL_SMTP_SERVER=smtp.gmail.com
EMAIL_SMTP_PORT=587

# Security Configuration
TERMINATION_PASSWORD=YourSecurePassword123!

# Performance Configuration
FLUSH_INTERVAL=60
```

### 🔧 Configuration Parameters

| Parameter | Description | Default | Required |
|-----------|-------------|---------|----------|
| `EMAIL_SENDER` | Sender email address | - | ✅ Yes |
| `EMAIL_RECEIVER` | Recipient email address | - | ✅ Yes |
| `EMAIL_PASSWORD` | SMTP authentication password | - | ✅ Yes |
| `EMAIL_SMTP_SERVER` | SMTP server address | `smtp.gmail.com` | ❌ No |
| `EMAIL_SMTP_PORT` | SMTP server port | `587` | ❌ No |
| `TERMINATION_PASSWORD` | Password to stop the tool | `StopKey123!` | ❌ No |
| `FLUSH_INTERVAL` | Report interval (seconds) | `60` | ❌ No |

### 🔒 Security Best Practices
```bash
# Set proper file permissions
chmod 600 .env

# Verify permissions
ls -la .env
# Should show: -rw------- (only owner can read/write)
```

---

## 🚀 Usage

### Basic Execution

#### Standard Mode (with banner)
```bash
python3 d3m0n3y3.py
```

**Output:**
```
╔═══════════════════════════════════════════════════════════════════════╗
║                    D3M0N3Y3 Security Tool v2.0                       ║
╚═══════════════════════════════════════════════════════════════════════╝

[+] Initializing D3M0N3Y3...
[+] Loading configuration...
[+] Collecting device information...
[*] D3M0N3Y3 is now running in stealth mode...
[*] Press Ctrl+C and enter password to stop
```

#### Silent Mode (no banner)
```bash
python3 d3m0n3y3.py --no-banner
```

### Advanced Usage

#### Background Execution
```bash
# Run in background (Linux/macOS)
nohup python3 d3m0n3y3.py --no-banner > /dev/null 2>&1 &

# Get process ID
echo $!
```

#### With Custom Configuration
```bash
# Specify custom .env file
python3 d3m0n3y3.py --env-file /path/to/custom.env
```

#### Auto-start on Boot (Systemd)

Create service file:
```bash
sudo nano /etc/systemd/system/d3m0n3y3.service
```

Add configuration:
```ini
[Unit]
Description=D3M0N3Y3 Security Testing Tool
After=network.target

[Service]
Type=simple
User=yourusername
WorkingDirectory=/path/to/d3m0n3y3
Environment="PYTHONUNBUFFERED=1"
ExecStart=/usr/bin/python3 /path/to/d3m0n3y3/d3m0n3y3.py --no-banner
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
```

Enable and start:
```bash
sudo systemctl daemon-reload
sudo systemctl enable d3m0n3y3.service
sudo systemctl start d3m0n3y3.service
```

### 🛑 Stopping D3M0N3Y3

#### Method 1: Password-Protected Shutdown
```bash
# Press Ctrl+C
# Enter termination password when prompted
```

#### Method 2: Force Kill (Emergency)
```bash
# Find process ID
ps aux | grep d3m0n3y3

# Kill process
kill -9 
```

#### Method 3: Stop Service
```bash
sudo systemctl stop d3m0n3y3.service
```

---

## 📊 Report Structure

### Email Report Format

D3M0N3Y3 generates professional HTML reports with the following sections:
```
📧 Email Subject: 🔒 D3M0N3Y3 Security Audit: [HOSTNAME] | [TIMESTAMP]

📄 Report Contents:
├── 📊 Session Statistics
│   ├── Report Generated Time
│   ├── Total Keystrokes Captured
│   └── Session Duration
│
├── 💻 Target System Information
│   ├── Hostname
│   ├── Logged In User
│   ├── Operating System
│   ├── OS Version
│   ├── Architecture
│   └── System Uptime
│
├── ⚙️ Hardware Specifications
│   ├── CPU Model
│   ├── Memory (RAM)
│   ├── Disk Space
│   └── Screen Resolution
│
├── 🌐 Network Information
│   ├── Local IP Address
│   ├── External IP Address
│   ├── MAC Address
│   └── Python Version
│
└── ⌨️ Captured Keystrokes
    └── [Full keystroke log with timestamps]
```

### Sample Report Preview

<div align="center">
<img src="https://academy.astralguard.online/images/demoneye_report.png" alt="Report Preview" width="800">
</div>

---

## 🔧 Troubleshooting

### Common Issues & Solutions

<details>
<summary><b>❌ Email not sending</b></summary>

**Problem:** Reports not being received

**Solutions:**
```bash
# 1. Verify SMTP credentials
python3 -c "import smtplib; print('SMTP module OK')"

# 2. Check Gmail settings
# - Enable 2FA
# - Generate App Password
# - Allow less secure apps (if needed)

# 3. Test email connectivity
telnet smtp.gmail.com 587

# 4. Check firewall
sudo ufw status
```
</details>

<details>
<summary><b>❌ Permission denied errors</b></summary>

**Problem:** Cannot access keyboard events

**Solutions:**
```bash
# Linux: Add user to input group
sudo usermod -a -G input $USER

# macOS: Grant accessibility permissions
# System Preferences → Security & Privacy → Privacy → Accessibility
# Add Terminal/Python

# Run with sudo (not recommended for production)
sudo python3 d3m0n3y3.py
```
</details>

<details>
<summary><b>❌ Module import errors</b></summary>

**Problem:** `ModuleNotFoundError: No module named 'pynput'`

**Solutions:**
```bash
# Reinstall dependencies
pip3 install --upgrade pip
pip3 install -r requirements.txt --force-reinstall

# Use virtual environment
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```
</details>

<details>
<summary><b>❌ .env file not found</b></summary>

**Problem:** Configuration not loading

**Solutions:**
```bash
# Verify .env location
ls -la .env

# Check file contents
cat .env

# Ensure no extra spaces
sed -i 's/ *= */=/g' .env
```
</details>

---

## 📚 Documentation

### Command Reference
```bash
# Display help
python3 d3m0n3y3.py --help

# Show version
python3 d3m0n3y3.py --version

# Run with banner
python3 d3m0n3y3.py --banner

# Run without banner
python3 d3m0n3y3.py --no-banner

# Validate configuration
python3 d3m0n3y3.py --check-config

# Test email delivery
python3 d3m0n3y3.py --test-email

# USER NOTICE
Some commands shown here will not work but we will add them in the next version
```

### Architecture Overview
```
┌─────────────────────────────────────────────────────────────┐
│                      D3M0N3Y3 Core                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────────┐      ┌──────────────┐                   │
│  │   Keyboard   │──────▶│   Sanitizer  │                   │
│  │   Listener   │      │   Module     │                   │
│  └──────────────┘      └──────────────┘                   │
│         │                      │                            │
│         ▼                      ▼                            │
│  ┌──────────────────────────────────┐                     │
│  │     In-Memory Buffer (50k)       │                     │
│  │    Thread-Safe Deque Storage     │                     │
│  └──────────────────────────────────┘                     │
│         │                      │                            │
│         ▼                      ▼                            │
│  ┌──────────────┐      ┌──────────────┐                   │
│  │   Periodic   │      │    System    │                   │
│  │   Flush      │      │   Profiler   │                   │
│  │   Timer      │      │              │                   │
│  └──────────────┘      └──────────────┘                   │
│         │                      │                            │
│         └──────────┬───────────┘                            │
│                    ▼                                        │
│         ┌──────────────────┐                               │
│         │  HTML Generator  │                               │
│         └──────────────────┘                               │
│                    │                                        │
│                    ▼                                        │
│         ┌──────────────────┐                               │
│         │  SMTP Exfil      │                               │
│         │  (Email Sender)  │                               │
│         └──────────────────┘                               │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### File Structure
```
d3m0n3y3/
├── 📄 d3m0n3y3.py           # Main application
├── 📄 .env                   # Configuration file (create this)
├── 📄 .env.example           # Example configuration
├── 📄 requirements.txt       # Python dependencies
├── 📄 README.md              # This file
├── 📄 LICENSE                # License information
├── 📁 docs/                  # Additional documentation
│   ├── 📄 INSTALLATION.md
│   ├── 📄 CONFIGURATION.md
│   └── 📄 API.md
└── 📁 examples/              # Usage examples
    ├── 📄 basic_usage.md
    └── 📄 advanced_usage.md
```

---

## 🔐 Security Considerations

### ⚠️ Important Security Notes

1. **Credential Protection**
```bash
   # Never commit .env to version control
   echo ".env" >> .gitignore
   
   # Use restrictive permissions
   chmod 600 .env
```

2. **Data Privacy**
   - All captured data is highly sensitive
   - Ensure compliance with privacy laws (GDPR, CCPA, etc.)
   - Obtain explicit consent before deployment
   - Implement secure data retention policies

3. **Network Security**
   - Use TLS/SSL for email transmission
   - Consider VPN for additional privacy
   - Monitor for unusual network activity

4. **Legal Compliance**
   - Obtain written authorization
   - Document all testing activities
   - Follow responsible disclosure practices
   - Comply with local computer fraud laws

---

## 📝 License
```
MIT License - Educational Use Only

Copyright (c) 2025 AstralGuard Cyber Academy

This software is provided for EDUCATIONAL PURPOSES ONLY.
Unauthorized use is strictly prohibited.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND.
```

---

## 🤝 Contributing

We welcome contributions from the security research community!

### How to Contribute

1. **Fork the Repository**
```bash
   git clone https://github.com/AstralGuard/d3m0n3y3.git
   cd d3m0n3y3
   git checkout -b feature/your-feature-name
```

2. **Make Changes**
   - Follow PEP 8 style guide
   - Add comprehensive comments
   - Update documentation

3. **Test Thoroughly**
```bash
   python3 -m pytest tests/
```

4. **Submit Pull Request**
   - Clear description of changes
   - Reference any related issues
   - Include test results

---

## 📧 Contact & Support

<div align="center">

### 🛡️ AstralGuard Cyber Academy

**Email:** support@academy.astralguard.online 
**Website:** https://academy.astralguard.online  
**GitHub:** [@AstralGuard](https://github.com/AstralGuard)

---

### 🐛 Report Issues

Found a bug? [Open an issue](https://github.com/yourusername/d3m0n3y3/issues)

---

### ⭐ Show Your Support

If this tool helped your security research, please ⭐ star this repository!

---

**Made with ❤️ for the security research community**

</div>

---

## 🎓 Educational Resources

- [OWASP Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [AstralGuard CTF Arena](https://ctf.astralguard.online)
- [Ethical Hacking Courses](https://academy.astralguard.online/course-details)
- [Computer Fraud & Abuse Act](https://www.justice.gov/criminal-ccips/computer-fraud-and-abuse-act)

---

<div align="center">

**⚠️ REMEMBER: With great power comes great responsibility ⚠️**

*Always obtain explicit permission before testing. Respect privacy. Follow the law.*

---

![Made with Python](https://img.shields.io/badge/Made%20with-Python-blue.svg)
![Security](https://img.shields.io/badge/Security-Research-red.svg)
![Education](https://img.shields.io/badge/Purpose-Educational-yellow.svg)

**D3M0N3Y3 v2.0** | © 2025 AstralGuard Cyber Academy

</div>
