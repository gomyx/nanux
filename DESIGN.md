# nanux design notes

These design notes explain why nanux keeps its ocsp stats report sorted, small and free of runtime dependencies.

Covers ocsp stats for TLS certificates. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Clock skew on a client makes a fresh certificate look not-yet-valid, so this case is handled explicitly.
