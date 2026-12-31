# Staged roadmap

Stages are ordered by dependency. All entries are planned; this roadmap does not
indicate that implementation or validation has begun.

1. **Project foundation:** establish vision, target architecture, security/privacy
   requirements, threat assumptions, and staged roadmap.
2. **Bootable image prototype:** produce a minimal Fedora bootc-derived image with a
   reproducible build, documented update model, and VM-based smoke tests.
3. **Secure installation and boot:** design and test mandatory full-disk encryption
   with no plaintext fallback; define recovery-key handling, Secure Boot, and
   integrity-verification support before making compatibility claims.
4. **Data modes and shutdown behavior:** implement and test ephemeral/live operation,
   opt-in encrypted persistence, secret/evidence storage, swap policy, and
   best-effort orderly-shutdown cleanup. Document crash, power-loss, suspend, and
   hibernation limitations.
5. **Isolation and run policy:** establish workload boundaries, VM isolation strategy,
   predeclared profiles, external enforcement, target/tool/network limits, and
   resource quotas. Verify that agents cannot alter or bypass the policy.
6. **Agent and tool runtime:** add constrained orchestration and curated tool sets
   only after isolation and policy boundaries exist; maintain local-first defaults
   and no telemetry/external model traffic unless configured.
7. **Assurance and release:** test image provenance and updates, storage and key
   handling, supported hardware, isolation escapes, network behavior, and shutdown
   cleanup. Publish measured limitations; do not claim anonymity or perfect security.

## Exit criteria for security claims

Each release claim must identify its test method, supported hardware/configuration,
known limitations, and evidence. Cryptographic choices require a reviewed ADR.
Encryption, secure boot, RAM clearing, and agent isolation must not be advertised as
available until implemented and independently testable.
