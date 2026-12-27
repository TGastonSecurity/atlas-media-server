# Atlas Media Server

## Project Overview

The Atlas Media Server is a personal Linux-based file storage and backup solution built using repurposed computer hardware.

The purpose of this project was to gain hands-on experience with Linux administration, networking, storage management, access control, backup automation, troubleshooting, and disaster recovery.

This project was completed through AI-assisted, hands-on learning. I personally performed the configuration, troubleshooting, hardware maintenance, and validation procedures while developing my Linux administration skills.

## Project Status

- Operational
- Network file sharing configured
- Automated encrypted backups operational
- Backup integrity and restoration tested
- Additional security improvements planned

## Technologies Used

| Technology | Purpose |
|---|---|
| Ubuntu Server | Linux operating system |
| SSH | Remote administration |
| Samba | Authenticated network file sharing |
| UFW | Host-based firewall |
| ext4 | Linux filesystem |
| Restic | Encrypted incremental backups |
| systemd | Service management and automation |
| Windows | Network storage client |

## Project Objectives

- Repurpose existing computer hardware.
- Deploy a functional Linux server.
- Configure remote administration.
- Implement persistent storage mounting.
- Establish authenticated network file sharing.
- Apply restrictive file permissions.
- Implement host-based firewall protection.
- Automate encrypted backups.
- Validate backup integrity and recovery.
- Maintain private local network access.

## System Architecture

The server uses separate storage devices for:

- Operating system and applications
- General file storage
- Primary media storage
- Encrypted backup storage

The server operates without requiring a dedicated monitor or keyboard during normal operation.

Remote administration is performed through SSH, while authenticated Samba shares provide access to stored files.

The backup repository is not exposed through Samba.

## Implementation

### Phase 1: Linux Server Deployment

- Installed Ubuntu Server on repurposed hardware.
- Established SSH connectivity.
- Verified remote administration.
- Validated successful system startup and reboot.
- Established headless operation.

### Phase 2: Storage Management

- Identified connected storage devices and partitions.
- Inspected existing filesystems.
- Configured dedicated storage partitions.
- Formatted designated partitions using ext4.
- Configured persistent storage mounts using filesystem UUIDs.
- Verified storage availability and mount locations.

UUID-based mounting was selected because Linux device names can change following a reboot or hardware reconnection.

### Phase 3: Network File Sharing

- Installed and configured Samba.
- Created separate general storage and media shares.
- Configured user authentication.
- Disabled guest access on the general storage share.
- Applied restrictive file and directory permissions.
- Mapped network drives on a Windows workstation.
- Tested file creation, deletion, transfer, and media playback.

### Phase 4: Security Controls

Implemented security controls include:

- Host-based firewall protection.
- Default-deny inbound firewall policy.
- Local network restrictions for administrative and file-sharing services.
- Authenticated network file sharing.
- Restrictive filesystem permissions.
- Encrypted backups.
- Restricted backup credential storage.
- Separation of backup storage from network shares.

No public-facing media streaming service was deployed.

### Phase 5: Backup Automation

Restic was configured to provide encrypted, incremental, and versioned media backups.

A systemd service and timer were configured to automate daily backup operations.

The retention policy includes:

- 7 daily recovery points
- 4 weekly recovery points
- 6 monthly recovery points
- Automatic removal of expired snapshots

The backup service verifies that both source and destination storage devices are mounted before beginning a backup.

This safeguard reduces the risk of unintentionally writing backup data to the operating system drive when external storage is unavailable.

### Phase 6: Backup Validation and Disaster Recovery

The following procedures were successfully completed:

- Initial backup creation.
- Incremental backup creation.
- Manual backup execution.
- Scheduled backup execution.
- Backup retention testing.
- Repository integrity verification.
- Backup data readability verification.
- Restoration to a separate recovery directory.

The Restic repository integrity check completed without reported errors, and the selected backup snapshot was successfully restored.

## Troubleshooting and Lessons Learned

### Issue 1: BIOS Date and Time Warning

**Problem:** The repurposed computer displayed a BIOS date and time warning.

**Suspected root cause:** A depleted CMOS battery.

**Resolution:**

1. Safely shut down the server.
2. Replaced the CMOS battery.
3. Entered the BIOS configuration.
4. Corrected the system date and time.
5. Verified storage detection and boot priority.
6. Restarted the server.

**Validation:** Ubuntu successfully booted following the battery replacement.

**Lesson learned:** Hardware maintenance and firmware configuration are important components of reliable system administration.

Long-term BIOS setting retention remains to be verified.

### Issue 2: Loss of SSH Connectivity

**Problem:** SSH connectivity failed following a hardware maintenance shutdown.

**Root cause:** The server received a different network address through DHCP.

**Resolution:**

1. Connected a monitor and keyboard for local troubleshooting.
2. Inspected the network interfaces using Linux commands.
3. Identified the current network address.
4. Reestablished SSH connectivity.
5. Verified remote administration.

**Validation:** SSH connectivity was successfully restored.

**Preventive action:** Configure a DHCP reservation to maintain consistent addressing.

**Lesson learned:** Network connectivity problems should be investigated systematically before modifying service configurations.

### Issue 3: Windows Network Drives Became Inaccessible

**Problem:** Previously mapped network drives stopped working after the server's network address changed.

**Root cause:** Windows was attempting to connect using outdated network drive mappings.

**Resolution:**

1. Verified that the Samba shares remained accessible.
2. Disconnected the outdated network drive mappings.
3. Remapped the storage and media shares.
4. Enabled reconnection at sign-in.
5. Tested file access and media playback.

**Validation:** Both network drives became accessible, and media playback was successful.

**Lesson learned:** A network addressing change can affect dependent services even when those services are functioning correctly.

### Issue 4: Potential Backup Storage Mount Failure

**Risk identified:** Automated backups could write data to the operating system drive if dedicated storage devices were not mounted.

**Preventive solution:**

- Configured systemd mount dependencies.
- Added explicit mount-point verification before backup execution.
- Configured the backup operation to stop if required storage is unavailable.

**Validation:** The backup service executed successfully with the required storage mounted.

Failure-condition testing remains a future improvement.

**Lesson learned:** Automated processes should verify their dependencies before performing operations.

## Linux Commands and Utilities Practiced

| Command | Purpose |
|---|---|
| lsblk | Inspect storage devices and partitions |
| blkid | Identify filesystem UUIDs |
| mount | Mount filesystems |
| mountpoint | Verify active mount points |
| df -h | Inspect storage utilization |
| mkdir | Create directories |
| chown | Modify file ownership |
| chmod | Modify file permissions |
| nano | Edit configuration files |
| testparm | Validate Samba configuration |
| systemctl | Manage services and timers |
| journalctl | Review system and service logs |
| ufw | Manage firewall rules |
| restic | Create and restore encrypted backups |
| ip | Inspect network configuration |
| ssh | Establish remote administrative sessions |
| shutdown | Safely shut down the system |

## Cybersecurity Concepts Demonstrated

| Concept | Practical Application |
|---|---|
| Confidentiality | Encrypted backups and authenticated access |
| Integrity | Backup repository integrity verification |
| Availability | Persistent storage and recovery procedures |
| Least privilege | Restrictive file permissions |
| Defense in depth | Firewall, authentication, permissions, and encryption |
| Access control | Authenticated network file sharing |
| Risk mitigation | Automated backups and preventive safeguards |
| Change management | Configuration backups and validation |
| Troubleshooting | Systematic identification of connectivity issues |
| Disaster recovery | Successful backup restoration |

## Project Results

- Successfully deployed a functional Linux server.
- Established remote administration through SSH.
- Implemented authenticated network file sharing.
- Configured dedicated media and backup storage.
- Implemented encrypted automated media backups.
- Verified successful scheduled backup execution.
- Completed backup integrity verification.
- Successfully restored backup data.
- Resolved network connectivity and file-sharing issues.
- Verified successful media playback.

## Current Limitations and Future Improvements

- Configure a permanent DHCP reservation.
- Implement automated drive health monitoring.
- Implement storage temperature monitoring.
- Further restrict access to authorized devices.
- Perform additional backup failure-condition testing.
- Perform periodic file-level checksum comparisons.
- Implement an independent or offline backup for critical data.
- Expand backup coverage to general file storage.
- Continue developing independent Linux administration skills.

The current backup configuration protects the media library. Primary and backup storage share infrastructure, meaning a common hardware failure could affect both.

## Personal Reflection

This project provided practical experience with Linux administration, networking, storage management, security controls, automation, and disaster recovery.

Although I used AI-assisted guidance throughout the implementation, I personally executed the configuration commands, performed hardware maintenance, investigated errors, and validated system functionality.

One of my biggest learning opportunities is developing a stronger understanding of Linux command syntax and configuration files. My next objective is to become more comfortable performing these administrative tasks independently.

This project complements my ongoing cybersecurity education and professional development toward a career in security operations.

## Security and Privacy Notice

This documentation has been intentionally sanitized for public distribution.

The following information has been excluded:

- IP addresses
- MAC addresses
- Network topology details
- Hostnames
- System usernames
- Passwords and credentials
- Hardware serial numbers
- Filesystem identifiers
- Private filenames
- Exact backup schedules
- Personal network configuration details

This repository is intended for educational and professional portfolio purposes.
