# Security policy

## Reporting a vulnerability

Please **do not open a public issue** for security problems.

- Use GitHub's private vulnerability reporting ("Report a vulnerability" under the repository's Security tab), or
- email security@dpdpfoundation.org (address planned; until it is active, use private vulnerability reporting).

Include the repository, version or commit, a description, steps to reproduce and the impact you expect. Do not include
real personal data.

We aim to acknowledge reports within 3 working days and to agree a disclosure timeline with you. We credit reporters
who want to be credited.

## Scope

- Signing, canonical JSON and verification code in the SDKs, receiver and conformance suite.
- The reference receiver (it is a reference implementation, not a hardened production service; reports are still
  welcome).
- Weaknesses in the protocol design itself (open a private report; we will move it to a public discussion once
  agreed).

## Keys in this organisation

No real keys are committed. The only private key you will find is the published RFC 8037 Appendix A Ed25519 test key
(`kid: rfc8037-test-key`), used in test vectors and examples only. If you find anything else that looks like a real
secret or real personal data, report it privately.

## Supported versions

Only the latest release of each repository receives fixes during the v0.x draft period.
