# Release notes

## 1.2.0 — 2026-05-05

**Class-prototype-aware sugar.** Added `addProtoAlias` / `addProtoAliases` to
[aliases.js](./Aliases) and `addProtoGetter` / `addProtoGetters` to
[descriptors.js](./Descriptors). These delegate to their non-proto counterparts
with `Class.prototype` as the target so call sites read `Foo` instead of
`Foo.prototype` for the prototype-augmentation use case. Plus a singular
`addGetter` (the missing companion to `addGetters`) for adding a single getter
under one or more names. All five additions are pure sugar — existing
`addAlias(Foo.prototype, ...)` / `addGetters(Foo.prototype, ...)` callers are
unaffected.

**Trust-boundary clarification for `path.js`.** `get` / `set` / `forceSet` /
`remove` walk user-supplied keys without sanitizing magic property names
(`__proto__`, `constructor`, `prototype`). Callers passing externally-sourced
paths must validate them at the application boundary — the library does not.
Documented in [Path](./Path), `AGENTS.md`, and the README. No code change in
this release; an earlier session of this work briefly added defensive guards
in the path walkers, but they silently narrowed the API (e.g.,
`set(obj, 'constructor.name', 'Foo')` would have started returning
`defaultValue`) and were reverted in favor of the documentation approach.

**`js-check` adopted under the low-volume escape hatch precedent** (see
[dual-tsconfig-js-check](https://github.com/uhop/meta-toolkit) — cross-project
pattern). Initial scan: 10 errors / 0 real bugs / 5 conceptual fixes —
`Boolean ^ Boolean` → `===` in `comparators.js`; conditional-spread descriptor
construction in `descriptors.js`; `globalThis.Iterator.from` in `iterators.js`;
explicit `defaultValue = undefined` in `path.js` destructures; explicit
`return undefined` in `prototypes.js`. CI now runs
`npm run js-check --if-present` after `ts-check`. `tsconfig.check.json` uses
`"types": []` since meta-toolkit has no Node-specific code (first project in
the adoption track with this slot empty).

**Internal cleanup.** JSDoc removed from all 8 `src/*.js` files (288 lines) —
the `.d.ts` sidecars are the public type contract; JSDoc on `.js` was
redundant and drift-prone. Workflow housekeeping aligned with sister projects:
top-level `permissions: contents: read` in `tests.yml`, GitHub Actions bumped
to `actions/checkout@v6` and `actions/setup-node@v6`, PR branch filter
`[master]` → `[main]`, `codeql.yml` removed in favor of GitHub's default
scanning, and `dependabot.yml` groups npm + github-actions ecosystems with
`versioning-strategy: 'increase-if-necessary'` for npm. Internal `dereferable`
constant in `path.js` renamed to `canHaveProps` (no public-API impact).

**Dependency refresh.** prettier `^3.8.1` → `^3.8.3`, tape-six `^1.7.12` →
`^1.9.0`, tape-six-proc `^1.2.7` → `^1.2.9`, typescript `^5.9.3` → `^6.0.3`.
All gates green under TypeScript 6.

**CodeQL alerts.** Two open `js/prototype-pollution-utility` alerts on
`path.js` will re-fire on the next scan; they should be dismissed in the
GitHub UI as "won't fix → out of scope" with a link to the [Path](./Path)
§ Path safety note. The earlier `js/polynomial-redos` alerts were also
out-of-scope (input is library-author-curated property name strings, not
external data) but the regex was refactored to
`split(',').map(s => s.trim())` as a readability improvement.

## Earlier releases

- 1.1.9 _Updated dev dependencies._
- 1.1.8 _Added TS typing tests, CJS test. Fixed `.d.ts` typings for strict mode. Improved docs and workflows. Updated dev dependencies._
- 1.1.7 _Added JSDoc to all source files. Fixed `addGetters()` bug with symbol keys. Improved docs. Added AI-friendly project files._
- 1.1.6 _Updated dev dependencies._
- 1.1.5 _Updated dev dependencies._
- 1.1.4 _Updated dev dependencies._
- 1.1.3 _Technical release: added `types` to `package.json`._
- 1.1.2 _Added TS types._
- 1.1.1 _Updated deps._
- 1.1.0 _Added comparator utilities._
- 1.0.0 _Initial release._
