# Product vision

SendaOS (working name) is a Fedora bootc-based operating system for configuring and
running autonomous teams of pentesting agents and subagents. Its defining constraint
is privacy-first operation: keep data and computation local by default, make network
and model-provider use explicit, and leave the operator in control of the run's
predeclared scope.

## Operating model

Before a run, the operator chooses a profile that declares authorized targets,
available tools, network egress, resource limits, and evidence handling. Once
launched, the run is noninteractive: enforcement happens automatically against that
profile rather than through repeated authorization prompts. Agents must not be able
to expand their own scope or rewrite the enforcement policy.

Noninteractive operation is not unrestricted operation. A profile is a boundary, not
proof that a target is authorized. Operators remain responsible for obtaining and
documenting authorization and for complying with applicable law and engagement rules.

## Intended properties

- Local-first operation, with telemetry disabled and no external model calls by default.
- Mandatory full-disk encryption for installed systems, without a plaintext fallback.
- Encrypted user-selected persistence alongside an ephemeral/live operating mode.
- Isolated tool execution, auditable system updates, and privacy-conscious evidence
  handling.
- Best-effort clearing of sensitive RAM and temporary state during orderly shutdown
  or reboot, without claiming a wipe after a crash or abrupt power loss.

These properties are design goals. None is represented as implemented in the current
repository.

## Non-goals and limits

SendaOS is not a guarantee of anonymity, invulnerability, or legal authorization. It
cannot make compromised firmware trustworthy, prevent every hardware attack, or
guarantee data destruction after an unclean power-off. “Military-grade” is not a
cryptographic specification; algorithms, parameters, key lifecycle, and validation
requirements must be selected and recorded in a future architecture decision record.

## Design references

- [Fedora bootc documentation](https://docs.fedoraproject.org/en-US/bootc/getting-started/)
  describes image-based, transactional OS updates and image-derived deployments.
- [Kali metapackages](https://www.kali.org/docs/general-use/metapackages/) are a
  reference for curated, selectable tool sets; SendaOS is not rebasing on Kali.
- [Qubes OS architecture](https://doc.qubes-os.org/en/latest/developer/system/architecture.html)
  provides a reference for security through compartments and VM isolation.
- [Tails design](https://tails.net/contribute/design/) is a reference for ephemeral
  operation and minimizing local traces; it does not establish SendaOS behavior.
- [OWASP AI Agent Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/AI_Agent_Security_Cheat_Sheet.html)
  informs least-privilege tools, isolation, and keeping enforcement outside agent
  control.
