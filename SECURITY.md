# Security policy

This is the default policy for every repository in the [Slatebox](https://github.com/Slatebox)
organization that does not have its own `SECURITY.md`. A repository's own policy takes precedence.

## Reporting a vulnerability

Please report security problems privately. Do not open a public issue, discussion or pull request
for them.

- **Preferred:** a private report through GitHub, on the repository the problem is in: open its
  **Security** tab and choose **Report a vulnerability**. If you are not sure which repository it
  belongs to, use
  [Slatebox/slatebox](https://github.com/Slatebox/slatebox/security/advisories/new); we will move
  it. Only the maintainers see it, and we can work on the fix with you in a private fork.
- **Or:** the contact form at https://slatebox.com/contact, starting the message with "Security".

Say what you found, how to reproduce it, and what it lets someone do.

## What happens next

- We aim to acknowledge a report within 3 business days and to tell you within 10 business days
  whether we can reproduce it and how we plan to fix it.
- We keep you posted while we fix it, and agree on a disclosure date with you. We ask for up to 90
  days before details are made public.
- Fixes ship as a new release. We publish a GitHub security advisory, request a CVE where one
  applies, and credit you unless you would rather we didn't.

## Supported versions

Security fixes go into `main` and the newest release of the affected project. Older releases are
not supported unless the repository's own policy says otherwise.

## Testing rules

Only test against your own Slatebox account and slates, or a Slatebox you run yourself. Do not
read or change other people's data, and do not degrade the service for others (no
denial-of-service tests, no spam, no social engineering of staff or users). Research done in good
faith within these rules is welcome, and we will not pursue it.
