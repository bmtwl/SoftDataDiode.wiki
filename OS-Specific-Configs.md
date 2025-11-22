# Operating System Specific Configuration

This section contains operating system specific configuration and integration guides for the Soft Data Diode Tools. For basic installation, see the [Install Guide](https://github.com/bmtwl/SoftDataDiode/wiki/Install-Guide).

## Linux Distributions

- [Debian/Ubuntu Service Configuration](Linux-Debian-Service-Configuration) - systemd service setup for Debian-based systems
- [Red Hat/CentOS/Fedora Service Configuration](Linux-RedHat-Service-Configuration) (TODO)
- [Arch Linux Service Configuration](Linux-Arch-Service-Configuration) (TODO)
- [openSUSE Service Configuration](Linux-openSUSE-Service-Configuration) (TODO)

## Other Operating Systems

- [Windows Service Configuration](Windows-Service-Configuration) (TODO)
- [macOS LaunchDaemon Configuration](macOS-LaunchDaemon-Configuration) (TODO)

## General Service Principles

Regardless of operating system, follow these principles when running Soft Data Diode Tools as a service:

- Create dedicated service accounts without interactive login rights
- Restrict network and filesystem privileges to the minimum necessary
- Implement appropriate sandboxing/isolation mechanisms
- Set resource limits appropriate to your workload
- Ensure proper log management and rotation
- Implement monitoring and alerting for service health

- Return to the [main README](https://github.com/bmtwl/SoftDataDiode/blob/main/README.md) for basic usage