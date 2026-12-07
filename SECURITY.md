# Security

Report a plugin that steals data, runs code it should not, or tricks people into granting it permissions privately,
through this repository's private vulnerability reporting (Security, Report a vulnerability), not in an issue. A reply
comes within a week.

Never paste a token, a secret or a whole log in a public issue: issues are public, and a log can hold what a plugin
read. Send what is needed privately, with secrets taken out.

What happens next:

- A maintainer confirms the report and adds the affected versions to `revoked` in `index.json` with a reason, then runs
  the signing workflow. Astera turns off installed copies of a revoked version on its next refresh and never offers it
  again.
- When a plugin is actively harmful, a maintainer revokes first and reviews after: the versions go into `revoked` with
  the reason, the signing workflow runs, and the publisher is told. A fixed version is then reviewed like a first
  submission before it is listed.
- A version that asks for a new permission, a trust level or a network address is read by hand before it is listed, as
  is a change of publisher ([PUBLISHERS.md](PUBLISHERS.md)).
- A stolen catalog signing key is retired with a new key list signed by a root key, as
  [docs/plugin-registry.md](https://github.com/parsingk/astera/blob/main/docs/plugin-registry.md#compromise-and-recovery)
  describes.

Automatic checks never make a package safe. A maintainer reads every first submission, every new permission or trust
level, and every `trusted` plugin, which runs native code with the person's rights.
