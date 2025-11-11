<div align="center">

<img src="https://github.com/Habibzz01/XbibzAssets-/releases/download/Nexo444/mylogobulat.png" alt="Xbibz Logo" width="150" height="150">

# 🚀 NGL Spammer Ultra

<p align="center">
  <img src="https://img.shields.io/badge/version-1.0.0-blue.svg?style=for-the-badge&logo=python" alt="Version">
  <img src="https://img.shields.io/badge/python-3.7+-green.svg?style=for-the-badge&logo=python" alt="Python">
  <img src="https://img.shields.io/badge/license-MIT-purple.svg?style=for-the-badge" alt="License">
  <img src="https://img.shields.io/badge/status-active-success.svg?style=for-the-badge" alt="Status">
</p>

<p align="center">
  <b>⚡ Advanced Multi-Threaded NGL Message Automation Tool ⚡</b>
</p>

```
                    ####                      
            ####################              
        ##########################            
      ################################        
    ####################################      
    ####################################      
      ##############                          
####    ######                                
######  ####      ########    ##############  
######    ##    ############    ############  
########      ################  ############  
##########    ################  ############  
############  ################  ############  
############    ############    ############  
##############    ########    ##############  
################              ############    
  ######################    ##############    
    ####################    ############      
    ##################    ############        
      ################  ############          
          ##########    ##########            
            ########  ########                
```

<p align="center">
  <a href="#features">Features</a> •
  <a href="#installation">Installation</a> •
  <a href="#usage">Usage</a> •
  <a href="#documentation">Documentation</a> •
  <a href="#disclaimer">Disclaimer</a>
</p>

---

</div>

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
- [How It Works](#how-it-works)
- [Configuration](#configuration)
- [Documentation](#documentation)
- [Examples](#examples)
- [Troubleshooting](#troubleshooting)
- [Disclaimer](#disclaimer)
- [Author](#author)

---

## 🎯 Overview

<div align="center">

```mermaid
graph LR
    A[🎯 User Input] --> B[🔧 Session Manager]
    B --> C[📝 Message Generator]
    C --> D[🚀 Multi-Threading]
    D --> E[📡 API Requests]
    E --> F[📊 Statistics]
```

</div>

**NGL Spammer Ultra** adalah tool automation canggih yang dirancang untuk mengirim multiple messages ke akun NGL.link secara efisien menggunakan teknologi multi-threading. Tool ini dilengkapi dengan:

- 🔄 **Session Rotation** - Multiple user agent profiles
- ⚡ **Multi-Threading** - Optimized parallel processing
- 📊 **Real-time Statistics** - Live monitoring
- 🎲 **Message Variations** - Auto-generate unique messages
- 💾 **Attack Logging** - JSON-based log system

---

## ✨ Features

<table>
<tr>
<td width="50%">

### 🚀 Performance
- ⚡ Multi-threaded execution (up to 5 threads)
- 🔄 Automatic session rotation
- ⏱️ Smart rate limiting
- 📈 Dynamic thread allocation

</td>
<td width="50%">

### 🛡️ Reliability
- 🔁 Automatic retry mechanism
- 🌐 Multiple user agents
- 📡 Connection error handling
- ⏰ Timeout management

</td>
</tr>
<tr>
<td width="50%">

### 📊 Analytics
- ✅ Success rate tracking
- ❌ Failed request monitoring
- 🚫 Rate limit detection
- 💾 JSON log export

</td>
<td width="50%">

### 🎨 User Experience
- 🎨 Colored console output
- 📋 Progress indicators
- 🎯 Interactive configuration
- 📝 Detailed reports

</td>
</tr>
</table>

---

## 📦 Installation

### Prerequisites

<div align="center">

| Requirement | Version | Description |
|------------|---------|-------------|
| ![Python](https://img.shields.io/badge/Python-3.7+-3776AB?logo=python&logoColor=white) | 3.7+ | Core runtime |
| ![Requests](https://img.shields.io/badge/Requests-Latest-009688?logo=python&logoColor=white) | Latest | HTTP library |
| ![Git](https://img.shields.io/badge/Git-Latest-F05032?logo=git&logoColor=white) | Latest | Version control |

</div>

### Step 1: Clone Repository

```bash
# Clone the repository
git clone https://github.com/XbibzOfficial777/ngl.git

# Navigate to directory
cd ngl
```

### Step 2: Install Dependencies

```bash
# Install required packages
pip install -r requirements.txt
```

<details>
<summary>📄 <b>requirements.txt</b></summary>

```
requests>=2.31.0
```

</details>

### Step 3: Verify Installation

```bash
# Run the tool
python ngl.py
```

---

## 🎮 Usage

### Basic Usage

```bash
python ngl.py
```

### Interactive Setup

<div align="center">

```
┌─────────────────────────────────────────┐
│    🎯 CONFIGURATION SETUP               │
├─────────────────────────────────────────┤
│ Target username: victim_username        │
│ Base message: Hello from bot!           │
│ Total messages: 50                      │
└─────────────────────────────────────────┘
```

</div>

### Quick Start Guide

1. **Launch the tool:**
   ```bash
   python ngl.py
   ```

2. **Enter target information:**
   - Target NGL username
   - Your base message
   - Number of messages (default: 50)

3. **Confirm attack:**
   - Review the configuration
   - Type `y` to launch

4. **Monitor progress:**
   - Watch real-time statistics
   - Check success/failure rates
   - View log file after completion

---

## 🔧 How It Works

### Architecture Diagram

<div align="center">

```mermaid
sequenceDiagram
    participant User
    participant Tool
    participant SessionMgr
    participant ThreadPool
    participant NGL_API
    
    User->>Tool: Input Configuration
    Tool->>SessionMgr: Generate Sessions
    SessionMgr-->>Tool: 10 Session Profiles
    Tool->>ThreadPool: Split Messages
    
    loop For Each Thread
        ThreadPool->>NGL_API: POST Request
        NGL_API-->>ThreadPool: Response
        ThreadPool->>Tool: Update Stats
    end
    
    Tool-->>User: Final Report
```

</div>

### Core Components

#### 1️⃣ **SessionManager**

Manages multiple session profiles with unique characteristics:

```python
Session Profile:
├── User-Agent: Random browser identity
├── Device ID: Unique 16-char identifier
├── Headers: Complete HTTP headers
└── Timestamp: Last usage tracking
```

- Generates 10 distinct session profiles
- Rotates sessions to avoid detection
- Includes mobile, desktop, and tablet agents

#### 2️⃣ **NGLRekuesSampah (Request Engine)**

Handles message sending and variations:

```python
Message Variation:
├── Prefix: Random prefix text
├── Base Message: Your input
├── Suffix: Random suffix text
├── Number: Random 1-999
└── Emoji: Random emoji (optional)
```

**Features:**
- Automatic message variation generation
- Random delays between requests (0.1-0.5s)
- Retry mechanism with exponential backoff
- Rate limit detection and handling

#### 3️⃣ **nglAttck (Attack Coordinator)**

Orchestrates the entire operation:

```python
Thread Allocation:
├── ≤10 messages  → 1 thread
├── 11-30 messages → 2 threads
├── 31-50 messages → 3 threads
└── >50 messages   → 5 threads (max)
```

**Responsibilities:**
- Dynamic thread calculation
- Message batch distribution
- Statistics aggregation
- Log file generation

---

## ⚙️ Configuration

### Global Settings

```python
class Config:
    MAX_THREADS = 5          # Maximum concurrent threads
    REQUEST_TIMEOUT = 10     # Request timeout in seconds
    RETRY_ATTEMPTS = 3       # Number of retry attempts
```

### Customization Options

<table>
<tr>
<th>Parameter</th>
<th>Default</th>
<th>Description</th>
</tr>
<tr>
<td><code>MAX_THREADS</code></td>
<td>5</td>
<td>Maximum number of parallel threads</td>
</tr>
<tr>
<td><code>REQUEST_TIMEOUT</code></td>
<td>10s</td>
<td>HTTP request timeout duration</td>
</tr>
<tr>
<td><code>RETRY_ATTEMPTS</code></td>
<td>3</td>
<td>Number of retry attempts per request</td>
</tr>
</table>

### Delay Settings

| Action | Delay Range | Purpose |
|--------|-------------|---------|
| Between requests | 0.1 - 0.5s | Avoid instant blocking |
| After success | 0.5 - 2.0s | Natural pacing |
| After failure | 2.0 - 5.0s | Recovery time |
| Rate limit hit | 5.0 - 10.0s | Cooldown period |

---

## 📚 Documentation

### Request Flow

```
1. User Input → Configuration Setup
2. Session Generation → 10 Unique Profiles
3. Message Variation → Generate Unique Messages
4. Thread Allocation → Calculate Optimal Threads
5. Batch Distribution → Split Messages
6. Parallel Execution → Send Requests
7. Statistics Collection → Track Results
8. Log Generation → Save Report
```

### API Endpoint

```
POST https://ngl.link/api/submit
Content-Type: application/x-www-form-urlencoded

Parameters:
├── username: Target username
├── question: Message content
├── deviceId: Unique device identifier
├── gameSlug: (empty)
└── referrer: (empty)
```

### Response Codes

| Code | Meaning | Action |
|------|---------|--------|
| 200 | Success | Message sent ✅ |
| 429 | Rate Limited | Wait 5-10s ⏰ |
| 4xx | Client Error | Log and skip ❌ |
| 5xx | Server Error | Retry 🔄 |

### Statistics Output

```json
{
  "attack_info": {
    "username": "target",
    "base_message": "Hello!",
    "total_messages": 50,
    "timestamp": "2025-11-11T10:30:00"
  },
  "statistics": {
    "total_sent": 50,
    "successful": 48,
    "failed": 2,
    "rate_limited": 0
  },
  "performance": {
    "success_rate": 96.00,
    "total_duration": 45.23
  }
}
```

---

## 💡 Examples

### Example 1: Basic Attack

```bash
$ python ngl.py

[?] Target username: johndoe
[?] Base message: Hey there!
[?] Total messages: 20

LAUNCH ATTACK? (y/N): y

[✓] Generated 10 session profiles
[~] Creating 2 threads for optimal performance
[✓] #1 SUCCESS → ID: abc123 | Msg: Hey there! 42...
[✓] #2 SUCCESS → ID: def456 | Msg: Hey there! 157...
...
```

### Example 2: Large Scale Attack

```bash
$ python ngl.py

[?] Target username: target_user
[?] Base message: Automated message
[?] Total messages: 100

[~] Creating 5 threads for optimal performance
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Successful: 98
Failed: 2
Success Rate: 98.00%
Total Time: 125.43 seconds
Speed: 0.80 msg/sec
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### Example 3: Error Handling

```bash
[×] #15 RATE LIMITED → Waiting...
[!] #16 TIMEOUT → Request timed out
[✓] #17 SUCCESS → ID: xyz789 | Msg: Test 234...
```

---

## 🔍 Troubleshooting

<details>
<summary><b>❌ ImportError: No module named 'requests'</b></summary>

**Solution:**
```bash
pip install requests
```
</details>

<details>
<summary><b>⚠️ Rate Limiting Issues</b></summary>

**Solutions:**
- Reduce total message count
- Increase delay between requests
- Use fewer threads
- Wait 10-15 minutes before retrying
</details>

<details>
<summary><b>🔴 Connection Errors</b></summary>

**Possible Causes:**
- Poor internet connection
- NGL.link server issues
- Firewall blocking requests

**Solutions:**
- Check your internet connection
- Try using a VPN
- Verify NGL.link is accessible
</details>

<details>
<summary><b>💾 Log File Not Created</b></summary>

**Solution:**
Ensure you have write permissions in the directory:
```bash
chmod +w .
```
</details>

---

## ⚠️ Disclaimer

<div align="center">

### 🚨 IMPORTANT NOTICE 🚨

</div>

> **This tool is created for EDUCATIONAL PURPOSES ONLY.**

```
⚖️ Legal Notice:
├── Educational use only
├── Author not responsible for misuse
├── Violates NGL.link Terms of Service
├── May be considered harassment
└── Use at your own risk
```

**By using this tool, you agree that:**

- ✅ You understand the risks involved
- ✅ You will not use it for harassment
- ✅ You accept full responsibility for your actions
- ✅ You understand it may violate terms of service
- ✅ You will use it ethically and responsibly

**Potential Consequences:**

| Risk | Severity | Description |
|------|----------|-------------|
| Account Ban | 🔴 High | Target may block/report you |
| IP Block | 🟠 Medium | NGL may block your IP |
| Legal Action | 🔴 High | Harassment is illegal |
| Terms Violation | 🟠 Medium | Breaks NGL ToS |

<div align="center">

**⚠️ USE RESPONSIBLY - RESPECT OTHERS - FOLLOW THE LAW ⚠️**

</div>

---

## 👨‍💻 Author

<div align="center">

<img src="https://github.com/Habibzz01/XbibzAssets-/releases/download/Nexo444/mylogobulat.png" alt="Author" width="100" height="100">

### Xbibz Official

<p>
  <a href="https://github.com/XbibzOfficial777">
    <img src="https://img.shields.io/badge/GitHub-XbibzOfficial777-181717?style=for-the-badge&logo=github" alt="GitHub">
  </a>
</p>

**Created with ❤️ by Xbibz**

<sub>Do not recode without permission</sub>

---

### 📞 Contact & Support

<p>
  <img src="https://img.shields.io/badge/Version-1.0.0-blue?style=for-the-badge" alt="Version">
  <img src="https://img.shields.io/badge/Status-Active-success?style=for-the-badge" alt="Status">
  <img src="https://img.shields.io/badge/Maintained-Yes-green?style=for-the-badge" alt="Maintained">
</p>

</div>

---

## 📜 License

```
MIT License

Copyright (c) 2025 Xbibz Official

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND.
```

---

<div align="center">

### ⭐ Star this repository if you find it useful!

```
  ╔═══════════════════════════════════════╗
  ║   Thank you for using NGL Spammer!   ║
  ║      Made with 💜 by Xbibz           ║
  ╚═══════════════════════════════════════╝
```

**[⬆ Back to Top](#-ngl-spammer-ultra)**

---

<sub>© 2025 Xbibz Official. All rights reserved.</sub>

</div>