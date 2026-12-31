# Security and privacy requirements

Every item below is a requirement or design goal unless explicitly marked otherwise.
None is implemented or validated by this documentation milestone.

## Defaults and data

- **Local-first:** do not send prompts, evidence, secrets, or agent state to an
  external model provider unless the operator configures one.
- **No telemetry by default:** do not collect or transmit usage telemetry by default.
  Document any unavoidable service connections separately.
- **Encrypt sensitive local data:** protect secrets, agent state, and evidence at rest.
  Installed systems must require full-disk encryption; installation must not offer a
  plaintext fallback.
- **Offer two data modes:** ephemeral/live operation that avoids persistent local
  traces by default, and explicitly selected encrypted persistence. Tails documents
  a live-by-default design with optional encrypted persistent storage
  ([design](https://tails.net/contribute/design/),
  [persistent storage](https://tails.net/doc/persistent_storage/));
  this is a reference, not an inherited guarantee.
- **Keep control outside agents:** the runtime/policy enforcement component, not the
  model, decides which tools, targets, and resources are available. Do not allow an
  agent to broaden its own profile.

## Noninteractive execution

Runs are configured before launch. Profiles should explicitly bind targets, tools,
network access, quotas/timeouts, persistence, and evidence retention. During a run,
enforcement is automatic and noninteractive; this is not a requirement for repeated
approval dialogs. Unknown or out-of-profile actions must be blocked by policy rather
than silently granted.

OWASP's [AI Agent Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/AI_Agent_Security_Cheat_Sheet.html)
recommends least-privilege tool access, isolated execution, and authorization
enforcement outside the agent. SendaOS should adapt such controls to its
preconfigured, noninteractive operating model; the reference does not validate an
implementation.

## Platform and shutdown

- Mandatory full-disk encryption, with user-controlled recovery-key handling, is a
  release requirement. Key custody and recovery procedures need a separately reviewed
  design.
- Secure Boot and integrity verification are goals to be scoped and validated across
  supported hardware. They are not currently present or guaranteed.
- Clear sensitive RAM and temporary data during orderly shutdown/reboot where the
  platform permits. Software cannot promise successful clearing after a crash, sudden
  power loss, or forced cutoff. Suspend is not shutdown and retains active memory;
  suspend/hibernation behavior requires an explicit design decision.
- Choose cryptographic algorithms and parameters through a reviewed ADR using current,
  auditable standards and implementation support. “Military-grade” is not a formal
  security standard.

## Isolation and assurance

Treat agent prompts, retrieved content, tool output, and third-party packages as
untrusted. Separate workload privileges and credentials; minimize host access and
network reachability; log enough locally to investigate runs without enabling
unwanted data collection. Containers are useful packaging, but are not alone an
equivalent substitute for VM isolation.

Before describing a feature as secure or supported, test the exact behavior,
document limitations, and state hardware and threat-model assumptions. There is no
promise of anonymity or perfect security.
