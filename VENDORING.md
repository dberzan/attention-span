# Vendoring notes — dberzan/attention-span

A **patched vendored fork**, not a contribution fork. It exists so the output styles and the `/style`
command install as a Claude Code plugin and become controllable from Settings → Capabilities →
Plugins, instead of sitting as loose files under `~/.claude/`.

## Frozen at

Upstream `alexgreensh/attention-span` @ `b860c9f8f3c7e7135fa292387217a8947be599df` (VERSION 0.6) — the
commit vetted on 2026-08-16. Upstream HEAD was still at this exact commit when the fork was taken, so
there is no drift to reconcile.

## Patch applied on top of the vetted commit

`.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` — **added**. That is the only
change; no shipped file was modified.

Nothing else was needed, because **this repo was already plugin-shaped and nobody had noticed**.
Claude Code recognises a plugin by `.claude-plugin/` *or* by conventional top-level directories, and
its own error text names them: `commands/, skills/, agents/, hooks/, themes/, output-styles/,
monitors/, workflows/`. Upstream already ships `output-styles/` and `commands/` at the top level, so
adding the manifest was sufficient — no files moved, no paths rewritten.

## Why this fork exists at all

The 2026-08-16 vet examined this repo and found it substantively clean: no installer, no scripts, no
network calls, no executable-bit file anywhere, and all four installable markdown files read in full
by hand. It was installed flat because at the time nothing routed a non-skill component anywhere else.

That left it uncontrollable. Loose output styles and commands under `~/.claude/` appear in no plugin
surface, so they cannot be toggled, attributed, or drift-watched — the same findability gap that ADR
`docs/decisions/2026-08-16-no-flat-skill-installs.md` closed for skills, arriving through a different
door. Daniel's call, 2026-08-17: this should be a plugin too.

## No `disable-model-invocation`

That flag governs *skills*, and this repo ships none. Output styles are activated deliberately by the
user, and the `/style` command is invoked by name — neither is auto-invoked by the model, so there is
nothing to suppress and no per-turn listing cost to avoid.

## Taking an upstream update

Never fast-forward. Re-vet the new commit through `security:install-guard`, replay the manifest patch,
then bump `pinned_sha` in `~/.claude/security/vendored-forks.json`.
