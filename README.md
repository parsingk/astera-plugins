# Astera plugins

Astera's official plugin catalog. Astera reads it with no setup from
`https://parsingk.github.io/astera-plugins/index.json`, checks its signature with the root keys built into the app, and
installs from it only the exact bytes the index names.

- **Submit a plugin:** [CONTRIBUTING.md](CONTRIBUTING.md). Publishers, names, transfers and deprecation:
  [PUBLISHERS.md](PUBLISHERS.md).
- **Report a listed plugin:** open a "Report a listed plugin" issue, or report a security problem privately as
  [SECURITY.md](SECURITY.md) says.
- **How the catalog is read, signed and revoked:**
  [docs/plugin-registry.md](https://github.com/parsingk/astera/blob/main/docs/plugin-registry.md) in the Astera
  repository.

## Files

- `index.json`: the catalog. `publishers` lists who may publish which package names.
- `index.json.sig`: its signature, made by the signing workflow with the catalog key.
- `keys.json`, `keys.json.sig`: the catalog keys that may sign `index.json`, signed by one of Astera's offline root keys.
- `.github/workflows/validate.yml`: checks every pull request against the deployed signed catalog, read-only and with
  no secret. It never runs a submitted package.
- `.github/workflows/sign.yml`: started by hand on main, in the protected `catalog-signing` environment. It sets
  `sequence`, `generatedAt` and `expires`, refuses anything else that differs from the reviewed commit, signs, commits
  and deploys.
- `.github/workflows/pages.yml`: publishes `index.json`, `keys.json` and their signatures, nothing else.
- `.github/workflows/expiry-reminder.yml`: once a day, opens an issue 30 days before `index.json` or `keys.json`
  expires. It holds no secret and runs no Astera tooling.

Pull requests change plugins, versions, `revoked` and `publishers`; they leave `sequence`, `generatedAt` and `expires`
as they are, and the check refuses one that changes them.
