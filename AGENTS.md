# phoenix_kit_templates

A dependency-free renderer for message templates, with a file API for the
host's override files (`PhoenixKit.Templates.Overrides`). `phoenix_kit` depends
on this package, so it depends on neither PhoenixKit nor Gettext; keep it that
way.

## Checks

```bash
mix format
mix credo --strict
mix dialyzer
MIX_ENV=test mix test
```

## No user interface

The package has no LiveView code, no markup and no JavaScript, and no
dependency on `phoenix_live_view`. The editor of the override files is
`phoenix_kit_templates_editor`, a PhoenixKit module built on `Overrides`' write
API; the component this package carried up to 0.2.6
(`PhoenixKit.Templates.Editor`, with its `PhoenixKit.Templates.CSP` helper) was
removed in favour of it. Do not add a UI here: it would need PhoenixKit (for
permissions, routes, translations), and PhoenixKit depends on this package.
