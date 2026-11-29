# Contributing to DPDP Foundation projects

Thank you for helping build open DPDP tooling. This guide applies to every repository in
[github.com/dpdpfoundation](https://github.com/dpdpfoundation) unless a repository says otherwise.

## Ground rules

1. **No secrets, keys or real personal data.** Use `example.com` domains, fictional names and sample values. The only
   private key allowed in any repository is the published RFC 8037 Appendix A Ed25519 test key, and only in test
   vectors and examples, labelled as such.
2. **Don't invent legal facts.** Every legal statement cites the DPDP Act section or DPDP Rules rule. If you are not
   sure, mark it **(To verify)** and add it to the spec's `TO-VERIFY.md`.
3. **Label requirements.** In the spec, each requirement is **Law** (with citation) or **Proposal**.
4. **Be kind.** Follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## How to propose a change

1. Search existing issues. Open a new one for anything beyond a typo, describing the problem before the solution.
2. Fork, branch from `main`, make a focused change.
3. Keep the spec, schemas, OpenAPI, SDKs and conformance tests consistent. A normative change to the spec usually
   needs matching changes in `opendpdp-schemas` (and `opendpdp-openapi`), and a conformance test.
4. Run the repository's checks locally (see its README) and make sure CI passes.
5. Sign off each commit to certify the [Developer Certificate of Origin](https://developercertificate.org/):
   `git commit -s`.
6. Open a pull request using the template. A maintainer will review it; normative spec changes need two approvals
   (see [GOVERNANCE.md](GOVERNANCE.md)).

## Licences

By contributing you agree that your contribution is licensed under the repository's licence: CC BY 4.0 for the
specification and clause pack, Apache-2.0 for code, schemas and the OpenAPI definition.

## Style

- Plain English. Short sentences. Indian English spelling is fine.
- Dates in examples use IST (`+05:30`) and the years 2027 onwards.
- Code: typed (TypeScript strict, Python type hints), tested, no new runtime dependencies without discussion.
