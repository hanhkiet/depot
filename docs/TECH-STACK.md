# Gitea technology stack and theme compatibility

Proposed maintenance note for this fork. It records the existing build
inputs and a possible theme boundary. It changes no dependencies or defaults.

## Existing stack

[go.mod](../go.mod) declares Go 1.27 and the go1.27.5 toolchain.
[The database layer](../models/db/engine.go) uses XORM. Retain the existing
server, database abstraction and template rendering path.

[The frontend manifest](../package.json) declares Node.js 22.18.0 or later,
pnpm 12.30.1, Vite and Vue. The [head template](../templates/base/head.tmpl)
sets the theme attribute. [Stylesheet loading](../templates/base/head_style.tmpl)
uses the TypeScript and CSS asset entries and the current theme stylesheet.

## Optional theme boundary

Prefer a small, versioned CSS adapter using the existing theme mechanism.
Keep it usable from local assets without another checkout or online service.
Consider a template change only for a demonstrated styling or accessibility
gap. Keep business logic, permissions and database code independent of styling.

## Reproduction and review

- Record the revision, scope, tool versions and test budget. Reuse
  [go.sum](../go.sum), [pnpm-lock.yaml](../pnpm-lock.yaml) and the
  [Makefile](../Makefile). No toolchain upgrade is proposed.
- For a relevant backend check, confirm the selected test actually ran.
  [TestFormatByteSize](../modules/util/bytesize_test.go) illustrates a named
  test. A filter matching zero tests supplies no passing evidence.
- For a theme trial, compare a single change with the stock theme on the
  same local fixtures. Include keyboard focus, contrast and missing assets.
  Prefer fewer overrides when coverage is equal. Restore the stock theme
  on regression and request independent review before adoption.
- Recheck saved findings against the current template and asset revisions.
  Discard obsolete or withdrawn guidance. Prior results grant no permissions.
