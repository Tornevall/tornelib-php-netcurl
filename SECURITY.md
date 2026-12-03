# Security policy

## Supported versions

NetCurl 6.1 is the current legacy maintenance line. Security fixes are intended
for the latest release in that line; users of older patch releases should
upgrade before reporting a reproducible issue where possible.

| Version | Security maintenance |
| --- | --- |
| Latest 6.1.x release | Supported |
| Older 6.1.x releases | Upgrade to the latest 6.1.x |
| Versions before 6.1 | Not supported |
| 6.2 and 7.x | Planned; no released version covered by this policy |

See the [releases page](https://github.com/Tornevall/tornelib-php-netcurl/releases)
for the current release. This policy does not imply that end-of-life PHP
runtimes receive security updates from their own maintainers.

## Reporting a vulnerability

Please report suspected vulnerabilities privately. Do not open a public
issue, pull request or discussion containing undisclosed vulnerability details.

Use [GitHub private vulnerability reporting](https://github.com/Tornevall/tornelib-php-netcurl/security/advisories/new)
if it is available. If it is unavailable, contact the maintainer at
[thorne@tornevall.net](mailto:thorne@tornevall.net), the address listed in the
package's Composer metadata.

Include, where applicable:

- The affected NetCurl version, PHP version, transport and relevant dependencies.
- A minimal reproducible example using synthetic data or a local test fixture.
- The observed security impact and any known prerequisites or workaround.
- Whether the issue has already been disclosed elsewhere.

Do not include real credentials, session tokens, personal data or production
traffic. Only test systems you own or have explicit permission to test.

## Coordinated disclosure

Please allow the maintainer an opportunity to investigate and prepare a fix
before public disclosure. Reports will be assessed on their technical merits.
No specific response or remediation deadline is guaranteed.

Confirmed vulnerabilities may be documented through a GitHub security advisory
and release notes when a fix or mitigation is available. Ordinary defects
without a security impact may be reported through the public issue tracker.
