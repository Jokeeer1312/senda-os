# Threat assumptions

This is an initial threat-model sketch for design. It is not a security analysis of
an implemented system.

## Assets

- Disk-unlock and recovery keys, credentials, and model-provider tokens.
- Agent prompts, memory/state, tool outputs, and pentest evidence.
- OS image provenance, update integrity, run profiles, and target-scope policy.
- Confidentiality of local activity and integrity of host/policy enforcement.

## Adversaries and failure cases to consider

- Theft or seizure of a powered-off device, including attempts to recover local data.
- Malicious or compromised tools, dependencies, agent content, or model outputs.
- Prompt injection or hostile tool results that try to exfiltrate data, escape scope,
  or alter agent behavior.
- A compromised agent attempting to access host credentials, other workloads, or
  targets outside its preconfigured profile.
- Network observers or remote services learning information through configured
  connections.
- Supply-chain compromise or tampering with system images, updates, or tool packages.
- Operator mistakes, including a profile that names the wrong targets or grants
  excessive network/tool access.
- Crashes, forced shutdowns, sudden power loss, or suspend leaving sensitive state in
  memory.

## Assumptions and limits

The design assumes hardware and firmware are not already malicious, cryptographic
primitives and their implementation are sound, and the operator controls the device
and its recovery keys. These assumptions need validation and can fail.

Encryption at rest primarily protects data when the device is powered off and locked;
it does not protect secrets from a compromised running host or privileged malware.
VM compartments can reduce the impact of a workload compromise, but do not eliminate
hypervisor, firmware, side-channel, or misconfiguration risks. Containers alone do
not provide the intended host-isolation boundary.

An encrypted, ephemeral, local-first design does not guarantee anonymity or prevent
all metadata leakage. Clearing memory is a best-effort orderly-shutdown objective,
not a guarantee after abrupt power loss, crashes, or hardware-level recovery attacks.
Suspend is a distinct state, not a shutdown.

## Security objectives

Keep secrets and evidence confidential at rest; prevent agents and tools from
expanding preconfigured scope; contain workload compromise; make external data flows
explicit; and avoid overstating protections that have not been tested. Operator
responsibility for authorization is a separate legal/operational concern, not a
technical control.
