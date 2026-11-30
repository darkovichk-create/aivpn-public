# Contributing to AIVPN

Thank you for your interest in contributing.

AIVPN is an experimental engineering project. Contributions should be reproducible, narrowly scoped, and clear about their limitations. A successful build or a protocol-shaped packet capture does not, by itself, prove real-world performance, privacy, anonymity, or resistance to traffic classification.

## Project and upstream

- Original upstream project: [infosave2007/aivpn](https://github.com/infosave2007/aivpn).
- This repository is a community contribution fork maintained by [darkovichk-create](https://github.com/darkovichk-create).
- Changes intended for the original project should be submitted as pull requests from a topic branch in this fork to the upstream repository. Do not assume that a change in this fork has been accepted or endorsed by upstream.

Keep upstream copyright notices and existing license notices intact. Preserve original commit authorship when moving existing commits. Clearly identify your own changes in commit messages and pull-request descriptions.

## Before opening a pull request

1. Check the current upstream branch and release notes; avoid preparing work against an outdated base.
2. Keep each pull request focused on one concern. Separate client, server, platform, performance, and documentation changes when they can be reviewed independently.
3. Explain the problem, the proposed change, compatibility impact, and any alternatives considered.
4. Add or update tests for changed behavior. Include regression coverage for protocol, cryptographic, queueing, reconnect, and platform-specific behavior where relevant.
5. Run the checks applicable to the changed components. Report the exact commands and results; distinguish passed checks from checks not run or blocked by the environment.
6. For performance claims, provide a reproducible baseline and comparison under equivalent conditions. Include hardware, OS, toolchain, configuration, workload, duration, and raw measurements where practical.
7. Document known limitations and remaining risks. Do not present synthetic tests as proof of production behavior.

## Security and privacy

- Never commit passwords, access tokens, private keys, PSKs, certificates with private material, production client profiles, or personal data.
- Do not include private infrastructure addresses, hostnames, logs, database contents, or operational configuration unless they are demonstrably public and explicitly intended for publication.
- Use sanitized, minimal test fixtures. Review the complete diff and generated artifacts before pushing.
- Do not weaken encryption, authentication, replay protection, traffic-mimicry safeguards, or other security controls to improve a benchmark result.
- Report suspected vulnerabilities privately to the repository maintainers rather than publishing an exploitable proof of concept in an issue.

## Commit and review expectations

Prefer descriptive commits such as `fix(client): preserve queued payloads under backpressure` or `docs: clarify Linux test procedure`.

A pull request should include:

- Summary and motivation.
- Affected components and supported platforms.
- Tests run, with exact outcomes.
- Compatibility or migration notes.
- Performance methodology and results, if performance is claimed.
- Known limitations and follow-up work.

Review is required before merge. CI success is necessary where configured, but does not replace code review or runtime validation.

## Attribution and licensing

AIVPN's upstream repository identifies the project as MIT-licensed. Retain the upstream license and copyright notices in accordance with the repository's actual license file. Add clear attribution for substantial contributions without implying that upstream maintainers have reviewed, accepted, or endorsed them.

Contributors are responsible for ensuring they have the right to submit the code and documentation they contribute. Third-party code must retain its applicable notices and license terms.

## Documentation languages

The main documentation is available in English and Russian:

- [English README](README.md)
- [Русский README](README_RU.md)
- [Русское руководство по участию](CONTRIBUTIONS_RU.md)

