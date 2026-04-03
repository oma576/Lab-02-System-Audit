# Lab-02-System-Audit

**Student Name:** Omar Swoope
**Date:** 4/3/26

---

## Section 1: System Inventory

| Component | Specification |
|-----------|---------------|
| Operating System | macOS Monterey 12.7.6 |
| Total Installed RAM | 4 GB |
| CPU Model & Clock Speed | Intel(R) Core(TM) i5-5250U CPU @ 1.60Hz  |

---

## Section 2: The Access Control Model

### Model Definition
My operating system (MacOS) uses **MAC** (Mandatory Access Control) as its primary Access Control Model.

**Definition:** Mandatory Access Control (MAC) is a model where the centralized security policy is controlled by the system and access is based on security labels and fixed rules.

### Relationship to Permissions
In MAC the system checks if the application you are using is even allowed to perform that action, regardless of your user permissions.

### Principle of Least Privilege (PoLP) Application
In macOS, the Principle of Least Privilege (PoLP) is enforced by ensuring that no user or process has more access than is absolutely necessary to perform its function. 

**Concrete Example:**
- macOS: A user must declare entitlement which is a privilege that grants capabilities. For example If an app doesn't need the camera to function, the OS denies it that privilege by default. 

---

## Section 3: Top Process Analysis & Risk

### Process 1:  com.apple.Mobile (manages mobile assets)
- **Process Name:** com.apple.Mobile
- **Process ID (PID):** 18743
- **Resource Consumption:** CPU: 0.0% 

**Security Risk Hypothesis:**
Privilege escalation is a potential risk, an attacker could bypass verification during an update. This may allow them to replace an authorized Apple system file with a malicious one while it is being staged for installation.

### Process 2: Google Chrome Helper (worker process)
- **Process Name:** Google Chrome Helper
- **Process ID (PID):** 18898
- **Resource Consumption:** RAM: 19M

**Security Risk Hypothesis:**
Data leakage is a risk an attacker could steal personal info, passwords,and cookies from the site you're currently using.

### Process 3: zsh shell (command line interpreter)
- **Process Name:** zsh shell
- **Process ID (PID):** 18719
- **Resource Consumption:** RAM: 1112k

**Security Risk Hypothesis:**
DoS is a possible exploit, an attacker could read,and write any file the user can.

---

## Section 4: Submission Checklist

- [✅] File named correctly: System-Audit.md
- [✅] All sections completed with accurate information
- [✅] Proper Markdown formatting used
- [✅] Spell-checked and proofread
- [✅] Committed to GitHub with meaningful message (e.g., "Lab 02: Initial System Audit")
- [✅] Repository link verified
