# Security policy

This policy applies to every repository in the
[zarr-developers](https://github.com/zarr-developers) organization that does
not have its own `SECURITY.md`.

## Reporting a vulnerability

Please do not report security vulnerabilities in public issues, discussions or
pull requests.

Report them privately through GitHub:

1. Go to the repository the vulnerability is in.
2. Open the **Security** tab and choose **Report a vulnerability**.
3. Describe the problem, the affected versions, and how to reproduce it.

If the repository has no **Report a vulnerability** button, open a public issue
that asks a maintainer to set up a private channel. Do not include any details
of the vulnerability in that issue.

If you are unsure whether something is a vulnerability, report it privately
anyway.

## What to expect

Zarr projects are maintained mostly by volunteers. If you do not receive a
response from the maintainer within 7 days, please escalate by emailing
zarr-security@zarr.dev.

When a fix is released we publish a GitHub security advisory and request a CVE
where one is warranted. We credit reporters in the advisory unless they ask us
not to.

Please give us a reasonable chance to release a fix before you disclose the
problem publicly.

## Supported versions

Security fixes go into the latest release of each project. Some projects also
maintain older release lines; where they do, the project's documentation says
which.

## Vulnerabilities in dependencies

If the problem is in a dependency and not in Zarr code, please report it to
that project. Tell us as well if a Zarr project needs to change, for example to
raise a minimum version.
