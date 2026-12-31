# SendaOS

> Working name. SendaOS is an early-stage project; this repository currently contains
> documentation only. No operating-system image, installer, agent runtime, pentesting
> tools, encryption workflow, or memory-clearing behavior is implemented.

SendaOS aims to be a Fedora bootc-based Linux distribution for deploying autonomous
pentesting agents and subagents, with privacy as a default and explicit operational
boundaries. It is intended for authorized testing; using the system does not establish
authorization or remove the operator's responsibility.

## Product principles

- **Noninteractive runs, configured up front.** Operators select a profile that
  declares targets, tools, network access, and resource limits before launch. The
  system enforces that policy automatically during a run; it is not an interactive
  authorization-dialog workflow.
- **Local-first privacy.** No telemetry or external model calls by default. Network
  access and remote model providers must be explicitly configured.
- **Protect data at rest.** Mandatory full-disk encryption with no plaintext
  installation fallback is a release requirement, not an implemented feature.
  Encrypted persistence and ephemeral/live operation are design goals.
- **Isolation and honest security claims.** Untrusted tools and agent work should be
  isolated from the host. Containers alone are not treated as a VM security boundary.
  SendaOS does not promise anonymity, perfect security, or protection from every
  physical or firmware attack.
- **Shutdown clearing as a goal.** Clear sensitive memory and temporary data on
  orderly shutdown/reboot where technically possible. A crash, sudden power loss,
  or forced cutoff cannot be guaranteed to wipe RAM; suspend is not shutdown.

## Documentation

- [Product vision](docs/vision.md)
- [Architecture](docs/architecture.md)
- [Security and privacy requirements](docs/security-and-privacy.md)
- [Threat assumptions](docs/threat-model.md)
- [Staged roadmap](docs/roadmap.md)

## Status

This is the foundation milestone: product direction, architecture, security/privacy
requirements, threat assumptions, and roadmap are documented. These are plans and
requirements, not claims about working software. The project has not selected or
validated cryptographic parameters, verified hardware compatibility, or demonstrated
secure boot, disk encryption, agent isolation, or RAM clearing.
