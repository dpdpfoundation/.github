# Governance (v0.1 draft)

## Mission

The DPDP Foundation stewards **OpenDPDP**, a vendor-neutral open standard and open-source tooling for India's Digital
Personal Data Protection Act, 2023 and DPDP Rules, 2025.

## Status

The Foundation is **proposed**. Until a legal entity and a founding charter exist, the projects are run by the
initiating maintainers from **TruePrivacy / NamLabs**, who authored the first draft of OpenDPDP. This document
describes the interim model and the intended path to neutral governance.

## Roles

- **Contributors:** anyone who opens an issue, comments or sends a pull request.
- **Maintainers:** review and merge changes in one or more repositories. Listed in each repository's
  `CODEOWNERS` file (to be added when maintainers are confirmed).
- **Steering group:** sets direction, approves releases of the specification, resolves disputes. Interim members:
  the initiating maintainers. Target: at least five members from at least three unrelated organisations, with no
  single organisation holding a majority.

## Decisions

1. Default is lazy consensus in the issue or pull request.
2. **Normative spec changes** (anything that changes what an implementation MUST or SHOULD do) need:
   - a written rationale and, where legal, a citation;
   - matching schema, OpenAPI and conformance-test changes where affected;
   - approval from two maintainers, from different organisations once that is possible;
   - an open comment period of at least 14 days for changes to request types, statuses or signing.
3. If consensus fails, the steering group decides by simple majority and records the reasoning in the issue.

## Releases

- The spec uses `MAJOR.MINOR` versions; each release gets a CHANGELOG entry and a signed tag.
- Code repositories use semantic versioning and state which spec version they implement.

## Neutrality

- No feature may require a particular vendor's product or service.
- Trademarks, the domain dpdpfoundation.org and the GitHub organisation are to be held by the Foundation once formed.
- Contributors disclose when a proposal mainly benefits their employer's product.

## Relationship with the law

OpenDPDP does not create legal duties and does not give legal advice. Statements about the law are labelled and
cited; unverified ones are flagged.

## Changes to this document

Changes to governance need approval of the steering group and a 14-day comment period.
