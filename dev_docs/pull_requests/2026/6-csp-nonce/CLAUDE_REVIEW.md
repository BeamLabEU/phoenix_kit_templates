# PR #6 — Editor preview styles under a nonce policy (Claude review)

Scope: everything since the last Hex release, `v0.2.5..4ffdc53`: PR #6
(`7daeebc`…`c848c79`, merged as `ed92deb`), the follow-up `20c28f6` (see
`CODEX_REVIEW.md`) and the lock update `ddc6d4c`.

## Verified

- **Tokenizer.** `PhoenixKit.Templates.CSP.stamp_styles/2` was probed against
  comments (`<!-->`, `--!>`, unclosed), raw-text and RCDATA elements
  (`textarea`, `title`, `xmp`, `noembed`, `noframes`, `plaintext`), `<noscript>`
  (markup, as the `sandbox=""` frame has scripting off), quoted and unquoted
  values holding `<style>`, `<a<style>`, `<p a=b<style>`, `<p =" <style> ">`,
  `class=it's`, `</style >` vs `</stylex>`, tags cut off by the end of the
  input and a DOCTYPE. Each answer matched what a browser tokenizes.
- **Linear time.** 0.4–1.2 MB of `<style a="`, `<!--`, `<style><p ` and
  `<p a='` take 0–46 ms. A 158 KB realistic email stamps in ~9 ms.
- **The nonce source.** Core's `PhoenixKitWeb.CSP.nonce/1` reads the process
  dictionary, which `on_mount` fills from the live session; the editor's
  `update/2` runs in the LiveView process, so it reads the nonce of the
  document the frame lands in, also after live navigation. With a single
  `csp_nonce_assign_key` the style nonce is also the script nonce; that is
  harmless here, as a message with `<script` is never stamped and the frame is
  `sandbox=""` (scripts off whatever the policy says).
- **Change tracking.** `preview_nonce` is assigned in `update/2`, so an
  unchanged nonce does not resend the preview (covered by the existing
  "does not send the preview again" test).

## Findings and fixes

- **IMPROVEMENT - MEDIUM: a message's own `nonce` blocked its style.**
  `stamp/2` skipped any `<style>` that already had a `nonce` attribute
  (`nonced?/1`). A stored template cannot know a page's per-request nonce, so
  such a tag (pasted from a web page, say) was always refused in the preview,
  while a mail client, which applies no policy, shows the style. HTML keeps
  the first of two same-named attributes, so writing the page's nonce first is
  enough: the browser reads it and drops the message's. `nonced?/1` and its
  regex are gone (they were the subject of fix `05e35f3`); every complete
  `<style>` opening now gets the nonce. The three tests on detecting an
  existing nonce became one, which also parses the result with lexbor and
  asserts the nonce read is the page's. An editor test covers a message with
  `nonce=own`.
- **IMPROVEMENT - LOW: stamping on the Text tab.** `preview_pane/1` ran the
  tokenizer on every render, including with the *Text* tab shown, where the
  frame is not rendered. It now stamps only when the HTML is shown. The new
  editor test switches to *Text* and back and checks the stamp.
- **NITPICK: unwrapped docs.** The `:style_nonce` attribute doc in
  `editor.ex` and the README paragraph had lines of 120+ characters left from
  an edit; reflowed, and the doc states the new nonce rule.

## Left as is

- `Code.ensure_loaded?(PhoenixKitWeb.CSP)` runs on each `update/2`. Without
  PhoenixKit that is a code-path lookup, cached by the code server in Mix
  (`cache: true` paths) and immediate in a release: not worth memoizing,
  and a memo would break the test that defines the module at runtime.
- `CHANGELOG.md` has no entry for this work yet; it belongs to the release
  commit (`hex-publish`).

## Gate

`mix format --check-formatted`, `mix compile --warnings-as-errors`,
`mix credo --strict`, `mix dialyzer`, `mix deps.unlock --check-unused` and
`MIX_ENV=test mix test` (9 doctests, 306 tests, 0 failures) all pass.
