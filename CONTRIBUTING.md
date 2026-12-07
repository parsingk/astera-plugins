# Submitting a plugin

1. Release the package from your plugin's own repository as a GitHub Release asset named by its exact version, made
   with `astera plugins publish --path <folder> --artifact-url <release asset url> --publisher <you>`.
2. Open a pull request that adds the printed entry (or the new version) to `index.json`. A first plugin also adds your
   publisher to `publishers`, with the package names or `@scope/*` you publish. An entry may also name `docsUrl`, its
   documentation (an https address), and up to 6 `screenshots`, each `{ "path", "sha256", "alt" }`: a PNG or WebP file of
   at most 1 MiB added beside `index.json` in the same pull request, its sha256, and alt text of at most 200 characters
   saying what it shows. Screenshots appear on astera.run, not in the app.
3. Leave `sequence`, `generatedAt` and `expires` as they are: the signing run sets them, and the check refuses a pull
   request that changes them.
4. The check downloads your package and reads it as Astera will. It never runs your code. Its summary lists what a
   maintainer reviews by hand: a new plugin or publisher, a trust level or permission that grows.
5. A maintainer reviews, merges, and runs the signing workflow. Astera shows the new index on its next refresh.

[docs/plugin-registry.md](https://github.com/parsingk/astera/blob/main/docs/plugin-registry.md) says how the index is
read, signed and revoked. [PUBLISHERS.md](PUBLISHERS.md) says how a publisher registers, which names it may use, how a
plugin moves to another publisher, and when a plugin is marked deprecated.

## Review times

A maintainer gives a first reply within 7 days to a submission, a new version that asks for more (a permission, a
trust level, a network address), a publisher change and a deprecation, on a best effort basis by a small team. A
security report is answered within a week, as [SECURITY.md](SECURITY.md) says.

What a maintainer reads by hand, whatever the check says: every first submission and new publisher, every version that
asks for more than the one before it, every `trusted` plugin (it runs native code with the person's rights), a change of
publisher, and setting, changing or clearing a deprecation.

## Who supports a plugin

- **Official plugins** (marked official, published by Astera) are supported by Astera's maintainers. Report a problem
  in the [Astera repository](https://github.com/parsingk/astera/issues).
- **Community plugins** are supported by their publisher, at the entry's `issuesUrl`. The catalog's maintainers review
  listings and revoke a harmful version; they do not fix a community plugin.

## For maintainers

After every signing run, and right after signing a revocation, refresh the plugin pages on astera.run from the new index:
a snapshot with `astera plugins registry-snapshot`, then build, check and push the site as
[astera-web's README](https://github.com/parsingk/astera-web#plugin-pages) says. Until then the site shows the previous
index; a page past its index's expiry hides its install steps by itself.
