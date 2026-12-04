# Capri 0.1 — commissioning checkpoint

Status: provisionally accepted by the human operator for retention as a restricted conversational companion. No production trust granted.

## Evidence (local operator reports)

- Upstream avatar 1.3.0, baseline 52246a3af3023473c52bd6ce869319519bee8c7e.
- Managed X11 Floating window for Line corrected keyboard input.
- Transactional closure preserves draft and sent history until acknowledged; failure retains the window.
- Offline build succeeded. Lifecycle candidate SHA256: 1a74732e746d3ca3ad03df0cc322ab36a1578d7a4b5ed1da11ce2f9af888b4c9.
- Seven human acceptance checks passed: opening, typing, Backspace/arrows, application-driven closure, draft retention on reopening, empty closure/reopening, offline refusal retaining message.
- Integrated local SynapsCLI 0.12.0 and Qwen3 8B Q4_K_M session attached; generated character-informed reply displayed. Step 10Y passed; Step 10Z provisionally accepted.
- Original source tree and prior keyboard binary reported preserved. No production Shrine changes reported.

The remote source corrections reproduce the reported tested diff; this is not a new remote build or independent rerun of the local tests.

## Limitations and next milestone

Voice absent in this deployment. Reasoning slow; cold-start is a hypothesis, not a measured cause. Native title-bar closure, comprehensive security audit, licensing review, persistent memory, and capability expansion remain outstanding. Capri 0.2 (security review and capability brokerage) is proposed, not started.

Capri resides outside Hollow Shrine and may visit and contribute through explicitly authorized interfaces. No automatic integration or inherited trust. This checkpoint contains source corrections and documentation only; local gateway, build artifacts and runtime environment are not backed up by this commit.
