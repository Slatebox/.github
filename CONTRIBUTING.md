# Contributing to Slatebox

Thanks for helping. Slatebox is a free and open source team canvas for people and agents, and
every repository in the [Slatebox](https://github.com/Slatebox) organization is open to
contributions. This is the default guide for repositories that do not have their own
`CONTRIBUTING.md`; a repository's own guide takes precedence, so read it first when there is one.

## Code of Conduct

Everyone taking part is expected to follow the [Code of Conduct](CODE_OF_CONDUCT.md). Report
unacceptable behavior through https://slatebox.com/contact/?topic=conduct.

## Where things go

- **Bugs**: an issue in the repository the problem is in. Not sure where it lives? Open it in
  [Slatebox/slatebox](https://github.com/Slatebox/slatebox/issues/new/choose) and we will move it.
- **Questions and ideas**: [Slatebox support](https://support.slatebox.com), our
  [GitHub Discussions](https://github.com/Slatebox/slatebox/discussions). See [SUPPORT.md](SUPPORT.md).
- **Security problems**: never in public. Use a private report; see [SECURITY.md](SECURITY.md).
- **Code and docs**: issues labeled `good first issue` and `help wanted` are good places to start.
  For anything larger than a fix, open an issue first so we can agree on the shape before you
  spend time on it.

## Sign your commits

Every commit in a pull request carries a `Signed-off-by` line with your name and the email of the
commit's author. It says you agree to the [Developer Certificate of Origin](https://developercertificate.org)
(DCO 1.1): that you wrote the change, or otherwise have the right to submit it under the project's
license. Git adds the line for you:

```sh
git commit -s -m "fix: ..."
git rebase --signoff main   # signs off commits you already made, then push with --force-with-lease
```

There is no separate agreement (CLA) to sign. Pull requests from Dependabot are exempt.

## Pull requests

- Branch from the latest `main` and keep your branch rebased on it (no merge commits from `main`).
- Keep a pull request to one change. Small pull requests land faster.
- Fill in the template: what changes, why, and how you tested it. A screenshot helps for anything
  people see.
- Run the repository's checks (its README or `CONTRIBUTING.md` lists them) and update its docs or
  changelog when people will notice the change.
- Write in US English, and say "agent" rather than "AI" where it reads naturally.
- Never include keys, tokens or personal data.

We aim to give every new issue and pull request a first reply within a week. Slatebox is
maintained by a small team; a nudge on an older pull request is welcome.

## How changes land

Maintainers land changes on `main` themselves rather than with the merge button, so `main` stays
a straight line:

1. A maintainer reviews your pull request and runs the checks on it.
2. They rebase it onto the current `main` (squashing small fix-up commits), keep you as the author
   (or add a `Co-authored-by:` line when they changed it), scan it for secrets and push `main`.
3. If your commits land unchanged, GitHub marks the pull request as merged. Otherwise the
   maintainer closes it with a thank-you and a link to the commit that landed.

## Licensing of contributions

Slatebox projects are MIT licensed unless a repository says otherwise. You contribute under the
repository's license ("inbound = outbound", as GitHub's Terms of Service, section D.6, also
provide). You keep your copyright. Your `Signed-off-by` line certifies, under the Developer
Certificate of Origin, that you have the right to submit the change under these terms.
