## Overview

To make my initial Proxmox installation more reproducible, I created a collection of Ansible playbooks that automate the configuration of my Proxmox nodes.

The goal is to make it easier to replace an existing node, introduce additional nodes, or deploy configuration changes consistently across the entire environment without manually repeating the same setup steps.

Ansible acts as my configuration management tool for the Proxmox hosts.

## Inventory

The repository includes an example inventory file defining the Proxmox nodes, their IP addresses, and the user Ansible uses to connect to them.

The example inventory uses placeholder IP addresses. My actual inventory is maintained locally and excluded from version control.

**Note:** I currently use the `root` account for SSH access and configuration. I intend to investigate using a dedicated Ansible user with appropriate privilege escalation instead.

## Playbooks

The main entry point is `playbooks/site.yml`, which imports and executes the individual configuration playbooks in sequence.

To apply the configuration to all nodes, run:

```bash
ansible-playbook playbooks/site.yml
```

### Disable Display

Creates and enables a systemd service that sets the Intel backlight brightness to `0` ten seconds after boot.

This allows the Dell Latitude 7330 displays to remain off while the laptops operate as headless Proxmox nodes.

### Laptop Power

Creates a systemd logind configuration override to ignore laptop lid-switch events.

This prevents closing the laptop lid from triggering system suspension, allowing Proxmox to continue running while the laptops are closed.

### Repository Configuration

Configures APT repositories for Proxmox installations without a subscription.

This disables the Proxmox and Ceph enterprise repositories and enables the Proxmox no-subscription repository, while retaining the standard Debian repositories.

This allows package updates to be performed without requiring a Proxmox subscription.

## Future Improvements

- Replace root SSH access with a dedicated Ansible user.
- Expand host configuration and security automation.
- Introduce automated monitoring and power consumption tracking.
- Integrate Terraform for virtual machine provisioning and Kubernetes infrastructure.
