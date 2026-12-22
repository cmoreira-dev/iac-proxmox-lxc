# Product: iac-proxmox-lxc

**What:** Reusable OpenTofu/Terraform module that creates an LXC container on Proxmox from a template, with cloud-init/SSH access and an optional remote-exec provisioning script. A library module: no state and no provider block of its own (the consumer generates the Proxmox provider).

**For whom:** the platform owner, for LXC workloads on the homelab's Proxmox host; consumed by the live-infra repository.

**What good looks like:**
- a container is declared by its inputs alone and comes up reachable over SSH;
- re-applying is a no-op;
- nothing environment-specific lives in the module.

**Out of scope:** VMs (see iac-proxmox-vm) and what runs inside the container after provisioning.
