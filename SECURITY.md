# Security policy

This policy covers vulnerabilities **in Marionette itself** (the `marionette-redteam` package, this
GitHub Action, and the MCP server), for example a way to make Marionette leak your API key, run
code, or report a false pass.

## Reporting

**Please don't open a public issue.** Report privately through GitHub:
[Report a vulnerability](https://github.com/Simplelifecult05/marionette-action/security/advisories/new).

Include the version (`marionette --version`), steps to reproduce, and the impact.

- We acknowledge reports within **3 business days**.
- We aim to ship a fix for confirmed high-severity issues within **30 days**, and we'll credit you
  in the release notes unless you'd rather not be named.
- Please give us a reasonable chance to fix the issue before disclosing it publicly.

## Out of scope

- Prompt-injection weaknesses in **your** model or app that Marionette found. That's the tool
  working. Fix them in your app.
- A probe that a model passes or fails. If you think a verdict is wrong, open a
  [False result](https://github.com/Simplelifecult05/marionette-action/issues/new?template=false-result.yml) issue.

## Supported versions

Only the latest release of `marionette-redteam` and the latest `v1` tag of this Action receive
security fixes.
