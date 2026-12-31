# Architecture

This is a target architecture, not an implementation description.

## Foundation

Use Fedora bootc as the image-based operating-system foundation. bootc builds and
updates the OS as container images, providing an image-centric path for constructing
and deploying the system ([Fedora bootc documentation](https://docs.fedoraproject.org/en-US/bootc/getting-started/)).
The choice does not itself provide encrypted installation, secure boot, privacy, or
agent isolation; those require separate design and validation.

Kali's [metapackage model](https://www.kali.org/docs/general-use/metapackages/) is a
reference for organizing optional security-tool collections. The project remains
Fedora bootc-based; it does not imply importing Kali wholesale or selecting any
specific pentesting tools in this milestone.

## Logical layers

1. **Base OS and updates:** Fedora bootc image, reproducible build inputs, signed
   releases, and verified update/deployment process.
2. **Install and storage:** installer that requires full-disk encryption; encrypted
   local secrets, agent state, and evidence; optional encrypted persistence and
   ephemeral/live sessions.
3. **Isolation boundary:** separate host control plane from agent and tool workloads.
   Prefer VM-backed boundaries for untrusted workloads where feasible; containers
   may package workloads but do not, by themselves, equal VM isolation.
4. **Run policy:** immutable-to-agents profiles define target scope, permitted tools,
   network egress, resource budgets, and data retention before launch. An enforcement
   component outside the model/agent process applies those limits without interactive
   prompts.
5. **Agent orchestration:** future supervisor/subagent runtime with scoped tool
   access, auditable run records, and constrained inter-agent communication.

Qubes OS documents compartmentalization by isolating applications and system
components in separate VMs ([architecture](https://doc.qubes-os.org/en/latest/developer/system/architecture.html)).
This is a design reference, not a claim that SendaOS uses Qubes or has equivalent
isolation.

## Data and network flows

The default design keeps models, agent state, secrets, and evidence local. Telemetry
and external model calls are off unless explicitly configured. Any future external
provider, update service, or tool endpoint must be visible in configuration and
documented; local-first does not mean every network connection is prohibited.

## Open architecture decisions

- Select and validate cryptographic algorithms, parameters, key derivation, and key
  lifecycle in an ADR; do not use “military-grade” as a specification.
- Decide supported boot chain, Secure Boot/integrity verification, recovery-key
  workflow, and hardware requirements.
- Define VM technology, threat boundaries, inter-VM data exchange, and fallback
  behavior on unsupported hardware.
- Specify how shutdown cleanup handles swap, hibernation, crash paths, and temporary
  evidence. Suspend retains live memory and is not a shutdown wipe.
