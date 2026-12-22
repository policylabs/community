# Security Policy

This is the security policy of The Policy Labs Project. It applies to every
repository of the [policylabs](https://github.com/policylabs) organization.

## Reporting a Vulnerability

The project takes security seriously. If you discover a vulnerability, please
report it privately.

Use GitHub's **Private Vulnerability Reporting** in the repository the
vulnerability is in: open its **Security** tab and choose **Report a
vulnerability**. The maintainers are notified privately and can coordinate a
fix before public disclosure.

If that repository does not offer private reporting, or you are not sure which
repository is affected, report it in the community repository:

https://github.com/policylabs/community/security/advisories/new

## What to Include in a Report

To help us respond quickly, please include:

- A description of the vulnerability
- Steps to reproduce it (a proof of concept if possible)
- An assessment of the impact: what an attacker could do
- The affected repositories, versions or configurations
- A suggested mitigation or fix, if you have one

## Response Expectations

- We aim to acknowledge reports within **1 business day**
- We will work with you to validate and remediate the issue
- Once it is resolved, we will coordinate disclosure and credit (if desired)

## Scope

This policy applies to the code in the project's repositories, among them:

- The AMPEL policy engine, its CLI and APIs
- The policy framework and the policy sets the project publishes
- The attestation, collector and signer libraries and their plugins
- The project's GitHub Actions

### Out of Scope

The following are generally out of scope unless they lead to a broader impact:

- Issues in third-party dependencies (please report them upstream)
- Misconfigurations in user environments
- Hypothetical vulnerabilities without a demonstrable impact

## Do Not Disclose Publicly

Please **do not** open public issues or pull requests for security
vulnerabilities. Use the private channels above to avoid putting users at
risk.

## Coordinated Disclosure

We follow a coordinated disclosure process:

1. The report is received and acknowledged
2. Maintainers validate it and assess its impact
3. A fix is developed and tested
4. An advisory is published (GitHub Security Advisory)
5. Credit is given to the reporter (optional)

## License

By submitting a vulnerability report, you agree that the information may be
used to improve the project's security and published as part of a security
advisory.

Thank you for helping keep the project and the open source ecosystem secure.
