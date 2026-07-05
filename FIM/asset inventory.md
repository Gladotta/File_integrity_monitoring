# ASSET INVENTORY
## PURPOSE

This document lists the directories monitored by the FIM project and explains why they are monitored. The selected directories represent system and user locations where unauthorized changes could affect system integrity or data security. For this project I have chosen folders based on linux OS. 

**Note:** This project uses Linux directory paths. If you are running the FIM on another operating system, update the monitored paths to match your environment.

## Monitored assets

| Folder Path | Description | Reason for Monitoring |
|-------------|-------------|-----------------------|
| `/etc` | System-wide configuration files for the operating system and installed services. | Configuration changes may indicate unauthorized system modifications. |
| `/usr/bin` | Executable programs and command-line utilities available to users. | Unexpected changes to executables may lead to unauthorized code execution. |
| `/var` | Variable data such as logs, caches, mail, databases, and application runtime files. | Logs and application data may reveal or be affected by malicious activity. |
| `/sbin` | Essential system administration executables used for system management and maintenance. | Unauthorized changes to system administration executables may indicate privilege escalation or system compromise. |
| `/tmp` | Temporary files created by the operating system and applications during execution. | Attackers commonly use this writable directory to stage or execute malicious files before removing them. |