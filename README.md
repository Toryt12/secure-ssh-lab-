# secure-ssh-lab-
Generating SSH key
# 🔐 Secure SSH Key Management Lab

This lab walks through secure SSH key setup and troubleshooting in Oracle Cloud Infrastructure (OCI), with automation logic and permission fixes baked in.

## 🧰 Tools & Tech
- Oracle Cloud Infrastructure (OCI)
- Linux (Ubuntu)
- Bash scripting
- SSH key management
- SELinux & permission debugging

## 🧪 Lab Objectives
- Generate and configure SSH keys for OCI VM access
- Fix common permission errors (`chmod`, `chown`, SELinux)
- Implement fallback logic in automation scripts
- Document root causes and resolution steps

## 🐛 Common Errors & Fixes
| Error | Fix |
|------|-----|
| `Permission denied (publickey)` | `chmod 600 ~/.ssh/id_rsa` and verify `~/.ssh` folder permissions |
| `SELinux blocking access` | Use `restorecon -Rv ~/.ssh` or `setenforce 0` temporarily |
| `Broken sudo path` | Check with `which sudo`, update `$PATH` if needed |

## 📸 Screenshots


### 🐛 SSH Key Management Errors & Fixes

| 🔥 Error Message | 🛠️ Resolution Steps |
|------------------|---------------------|
| `Permission denied (publickey)` | - Ensure private key file has strict permissions: `chmod 600 ~/.ssh/id_rsa`<br>- Confirm correct public key is added to OCI instance metadata<br>- Validate that `~/.ssh` folder has `700` permissions |
| `SELinux is preventing sshd from reading the key` | - Temporarily disable with `sudo setenforce 0` (for testing)<br>- Permanently fix with: `restorecon -Rv ~/.ssh` and `chcon -t ssh_home_t ~/.ssh` |
| `sudo: command not found` | - Check `$PATH` with `echo $PATH`<br>- Locate sudo with `which sudo` or `find / -name sudo`<br>- Add to path: `export PATH=$PATH:/usr/bin` (or correct location) |
| `Bad permissions: ignore key` | - SSH ignores keys with loose permissions<br>- Fix with: `chmod 600 ~/.ssh/id_rsa` and `chmod 700 ~/.ssh`<br>- Use `ls -la ~/.ssh` to verify ownership and mode |
| `Connection timed out` | - Check OCI security list rules (port 22 open)<br>- Validate CIDR ranges and VCN setup<br>- Confirm instance is running and reachable |
| `No supported authentication methods available` | - Ensure correct key pair is selected in SSH client<br>- Validate that `~/.ssh/config` (if used) points to correct identity file<br>- Recheck instance metadata for matching public key |

---

### 🧠 Torian’s Troubleshooting Philosophy

- **Root cause first**: Always trace the error to its origin—permissions, context, or config
- **Document everything**: Every fix becomes a future lab step
- **Fallback logic matters**: Automation should never assume success—build in checks and retries

## 🧠 Lessons Learned
- Permissions are everything—especially for `.ssh` folders
- SELinux can silently block access—context matters
- Automation needs graceful fallback for edge cases

## 🚀 Next Steps
- Add validation script to check SSH setup
- Integrate with OCI deployment pipeline
- Expand to multi-user SSH key rotation logic

## 👤 Author
**Torian Thurmond**  
QA | Cloud | GenAI | Security  
Oracle AI Certified | CompTIA Security+ (in progress)  
[LinkedIn](https://www.linkedin.com/in/your-profile) 
