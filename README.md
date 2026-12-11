# Lab 02: macOS System Audit

**I examined a Mac the way a security team would: what's inside it, how it decides who and what is allowed to do things, and which running programs could be risky if an attacker targeted them.**

In plain English, this audit answers three questions:
1. **What is this computer?** Its hardware and operating system *(System Inventory)*
2. **How does it control access?** Who decides what each user and app can touch *(Access Control Model)*
3. **What could go wrong?** Three running programs, the risk each one carries, and how to reduce it *(Process Analysis & Risk Assessment)*

| | |
|---|---|
| **Author** | Omar Swoope |
| **Date** | April 3, 2026 |
| **System audited** | MacBook running macOS Monterey 12.7.6 |
| **Tools** | About This Mac, Activity Monitor, Terminal (`ps`, `top`) |

---

## 1. System Inventory

| Component | Specification |
|---|---|
| Operating system | macOS Monterey 12.7.6 |
| Installed RAM | 4 GB |
| CPU | Intel Core i5-5250U @ 1.60 GHz |

---

## 2. Access Control Model

### What macOS uses

macOS uses **Discretionary Access Control (DAC)** as its base model, with **Mandatory Access Control (MAC)** layers enforced on top.

| Layer | Model | How it works |
|---|---|---|
| Unix file permissions and ACLs | **DAC** | The owner of a file decides who can read, write or execute it (`chmod`, `chown`). |
| App Sandbox, System Integrity Protection (SIP) | **MAC** | System-wide rules the user can't override. For example, even an admin can't modify protected system files while SIP is on. |
| Privacy controls (TCC) | **MAC-style** | Apps must be granted permission before accessing the camera, microphone, contacts or files. |

### How this relates to user permissions

With DAC alone, any program you run inherits all of *your* permissions. The MAC layers add a second check: even if **you** are allowed to do something, the system also checks whether **that specific app** is allowed to. That limits how much damage a compromised app can do.

### Principle of Least Privilege in macOS

macOS gives apps no more access than they need to function:

- **Entitlements:** developers must declare which capabilities an app needs (for example, camera access). Anything not declared is denied.
- **User consent:** even with the entitlement, the app must ask the user before first accessing the camera, microphone or protected folders.

**Example:** a text editor that never declares camera access can't turn on the camera, even if it's compromised.

---

## 3. Process Analysis & Risk Assessment

| # | Process | PID | Resource use | Risk |
|---|---|---|---|---|
| 1 | `com.apple.Mobile…` (mobile asset / update service) | 18743 | CPU 0.0% | Privilege escalation |
| 2 | Google Chrome Helper | 18898 | RAM 19 MB | Data leakage |
| 3 | `zsh` (command-line shell) | 18719 | RAM 1.1 MB | Unauthorized access / DoS |

### Process 1: `com.apple.Mobile…` (system update and asset service)

**Risk: privilege escalation.** This service downloads and stages system updates with elevated privileges. If an attacker could bypass signature verification during an update, they could replace a legitimate Apple file with a malicious one while it's staged for installation and gain system-level access.

**Mitigation:** keep macOS updated, and leave SIP and code-signing checks enabled.

### Process 2: Google Chrome Helper (browser worker process)

**Risk: data leakage.** Helper processes render web pages and handle site data. A malicious site or extension that exploits a browser vulnerability could steal passwords, cookies and personal information from the sites you're logged into.

**Mitigation:** keep Chrome updated, limit extensions, and rely on Chrome's built-in process sandboxing.

### Process 3: `zsh` (command-line shell)

**Risk: unauthorized access and denial of service.** A shell runs with the full permissions of the logged-in user. An attacker who gets shell access could read, modify or delete any file the user can. They could also cause a **denial of service**, for example by launching a fork bomb or filling the disk to exhaust system resources.

**Mitigation:** use a standard (non-admin) account day to day, lock the screen when away, and never run untrusted scripts.

---

## Key Takeaways

- macOS combines **DAC** (owner-controlled file permissions) with **MAC** enforcement (sandbox, SIP, TCC), so compromising one app doesn't automatically give an attacker everything the user can access.
- **Least privilege** is built in through entitlements and user consent prompts.
- Even ordinary processes (a system updater, a browser helper, a shell) each carry a different kind of risk, and each has a practical mitigation.

## Skills demonstrated

System inventory · access control models (DAC vs. MAC) · least privilege · process analysis (`ps`, Activity Monitor) · risk assessment · security documentation


