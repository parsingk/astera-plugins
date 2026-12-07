# Publishers

A publisher is whoever may list packages under certain names. `publishers` in `index.json` says who may publish which
names: an exact package name, or `@scope/*` for every package of a scope. The check refuses an entry whose publisher does
not list its name.

## Registering

A first submission adds its publisher to `publishers` in the same pull request: an `id` (lower-case letters, digits and
`-`, at most 64), the `name` people see, and the names or scopes it publishes. A maintainer reviews every new publisher
by hand. Pick the names you control: a scope you own on npm, or names your own repository carries.

## Naming

- The package name is the plugin's id, in the catalog and in Astera.
- The `@astera-app/` scope and names starting with `astera.` are kept for Astera's own plugins.
- A name that imitates another publisher's plugin or Astera itself, to be mistaken for it, is refused.

## Changing names

A pull request that changes a publisher's `ids` is reviewed by hand. Adding a name you publish is routine; taking a
name another publisher lists is a transfer (below).

## Transferring a plugin

A plugin moves to another publisher when:

- its current publisher agrees in the pull request, from the account that owns the plugin's source repository or the
  account the publisher's first submission came from; or
- it is abandoned (below), and a maintainer agrees to hand it on after reading what the new publisher will maintain.

A transfer is always reviewed by hand, and the signing run's commit names it. Astera does not let auto-update install a
version from another publisher: each person who installed the plugin approves the first version the new publisher
lists.

## Deprecated and abandoned plugins

An entry may carry `deprecated`: a reason, and optionally the id of another entry that replaces it. Astera marks the
plugin in its catalog and on an installed copy, lists it after the others and offers its replacement. Nothing is turned
off, and it can still be installed after its reason is shown.

A maintainer sets `deprecated`:

- when the publisher asks, for example because the plugin moved into another one; or
- when the plugin is abandoned: its publisher has not answered for 60 days an issue that breaks the plugin on the current
  Astera, or a security report.

Setting, changing or clearing a deprecation is reviewed by hand. A plugin that is harmful is revoked instead, as
[SECURITY.md](SECURITY.md) says. A publisher who comes back can ask for the deprecation to be cleared with a version that
fixes what was reported.
