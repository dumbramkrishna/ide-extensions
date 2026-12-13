# Bug report: Seedcord IDE extensions

Date: 2026-12-13 · Commit tested: `e047eb9`

## How each bug was checked

- **Reproduced:** I loaded the built VS Code extension (`extensions/vscode/dist/extension.cjs`) in Node with a stand-in for the `vscode` API, ran it, and recorded what it did.
- **From the CLI's source:** I read the published `create-seedcord@0.8.0` package (its README and its bundled code). I was not allowed to run that CLI in this environment, so these findings come from its code, not from running it.
- **By reading the config:** I read the config file and did not run it.

The baseline checks all pass: `tsc --noEmit` (root and VS Code), `vp lint --type-aware`, and `vp pack` succeed. `vp fmt --check` reports 5 unformatted files (`package.json`, `mise.toml`, `vite.config.ts`, and both `project.json` files).

## Summary

| # | Severity | Area | Bug | Status |
|---|----------|------|-----|--------|
| 1 | High | Create Project | HTTP bots: runtime passed as a bare argument, so the CLI exits with an error | From the CLI's source + reproduced command line |
| 2 | High | Create Project | npm: no `--` separator, so every option is swallowed by npm | From the CLI's README + reproduced command line |
| 3 | High | Startup | `activate()` doesn't finish until the user answers a popup | Reproduced |
| 4 | Medium | Startup | The `package.json` file watcher is never disposed | Reproduced |
| 5 | Medium | Run Dev | "Starting the bot now..." / Run Dev do nothing | Reproduced |
| 6 | Medium | Detection | Newly created `package.json` files are ignored | Reproduced |
| 7 | Medium | Detection | Projects that use only `@seedcord/gateway` or `@seedcord/http` aren't detected | Reproduced |
| 8 | Medium | Security | The bot token is passed on the command line | Reproduced |
| 9 | Low | Detection | A broken `package.json` shows an error popup on every re-check | Reproduced |
| 10 | Low | Create Project | A Gateway bot can be created with no intents (`--capabilities ""`) | Reproduced + from the CLI's source |
| 11 | Medium | Nx config | `resync` and `ktlintFormat` are marked cacheable | By reading the config |
| 12 | Medium | Git hooks | The commit-msg hook needs Bun, which the project doesn't install | By reading the config |
| 13 | Low | VS Code project | Unused code and dependencies, and a heavy `discord.js` runtime dependency | By reading the code |
| 14 | Low | JetBrains | The plugin is still the IntelliJ template (placeholder text, unused dependency on the JavaScript plugin) | By reading the code |
| 15 | Unverified | CI | There may be no Java 21 for the Gradle/IntelliJ build | Not checked (Gradle can't run here) |

---

## 1. Creating an HTTP bot always fails

**File:** `extensions/vscode/src/commands/create.ts:200-202`

```ts
...(Array.isArray(runnerOrIntents)
  ? ['--capabilities', ...]
  : [runnerOrIntents.toLowerCase()]),   // pushes bare "server" / "edge"
```

**Reproduced.** For HTTP + Node with npm, the extension starts the terminal with:

```
npm create seedcord@latest my-bot --transport http server --token … --testing-guilds= --color Blurple --install --git
```

**From the CLI's source.** `create-seedcord` reads a `--runtime` flag (`flag:{name:'runtime', description:'server or edge, for an htt…'}`). Its own "re-run this command" output uses `--runtime ${runtime}`. Its argument parser accepts at most one positional argument:

```js
function ea(e,t){ if(e.length>1) throw new h(g.CreateBadUsage,[`Pass one directory at most.`]) … }
```

`server` therefore becomes a second positional argument after `my-bot`, and the CLI stops with **"Pass one directory at most."** This happens with every package manager, so the HTTP path in Create Project never works.

**Fix:** `['--runtime', runnerOrIntents]`.

## 2. With npm, every option is dropped

**File:** `create.ts:194-209`, `240-241`

**Reproduced.** The terminal runs `npm` with `create seedcord@latest my-bot --transport … --color … --install --git` and no `--` (see the command line above).

**From the CLI's README.** "npm passes flags on only after a `--`", with the example `npm create seedcord my-bot -- --transport gateway --capabilities reactions`. Without the separator npm reads `--transport`, `--token`, `--color` (a real npm setting), `--install` and `--git` as its own settings. The scaffolder receives none of the user's answers.

**Fix:** when `packageManager === 'npm'`, put `'--'` after the project name.

## 3. Activation hangs until the user clicks the startup popup

**File:** `extensions/vscode/src/extension.ts:27-31`, `52`

`activate` awaits `checkForSeedcord()`, and that awaits `window.showInformationMessage(…, 'Yes', 'No')`. A message with buttons only resolves when the user clicks or dismisses it.

**Reproduced:**
```
INFO Found seedcord at: …/package.json, would you like to start the bot now?
[after 500ms, user has not clicked] activate() settled: false; watchers created: 0
[user clicks "Yes"]
activate() settled: true; watchers created: 1
```

Until the user responds, the extension stays in the "activating" state and the `package.json` watcher doesn't exist. If the notification is ignored or collapsed into the notification centre, that lasts for the whole session.

**Fix:** don't await the prompt in `activate` (`void checkForSeedcord()`), and set up the watcher first.

## 4. The file watcher is never disposed

**File:** `extension.ts:52-54`

reactive-vscode runs the `defineExtension` setup inside an effect scope (`E.run(() => e(t))`). That scope is only active during the synchronous part of the setup. `useFileSystemWatcher` is called **after** `await checkForSeedcord()`, so its `onScopeDispose(cleanup)` call has no active scope and its cleanup is never registered.

**Reproduced:**
```
[after deactivate()] watcher dispose() calls: 0
```

Development builds would also log `onScopeDispose() is called when there is no active effect scope`.

**Fix:** call `useFileSystemWatcher` (and the `computed`) before any `await`.

## 5. "Start the bot" and Run Dev do nothing

**Files:** `extension.ts:39`, `src/commands/runDev.ts:15`

**Reproduced.** Clicking "Yes" shows "Starting the bot now..." and starts 0 terminals. Running `seedcord.runDev` while seedcord is available produces `messages=0, terminals=0`. Run Dev is a stub (`// Implementation for running the dev server goes here`), and `getDevCommand()` in `pm.ts` already exists but is never called.

## 6. New `package.json` files aren't detected

**File:** `extension.ts:55`

`useFileSystemWatcher` watches create, change and delete events, but only `onDidChange` is handled.

**Reproduced:**
```
[new package.json with seedcord created -> onDidCreate fired]
re-checks after create: 0
[existing package.json edited -> onDidChange fired]
re-checks after change: 1
```

Seedcord only gets found because an unrelated file changed. This matters straight after Create Project when the new bot is inside the workspace. Deleting a `package.json` doesn't trigger a re-check either.

## 7. Projects that use only the scoped Seedcord packages aren't detected

**File:** `src/helpers.ts:76-77` checks only for a dependency named exactly `seedcord`.

**Reproduced.** With `dependencies: { "@seedcord/gateway": "^1.0.0" }`, the extension shows "Could not find seedcord in the current workspace". The extension's own snippets import from `@seedcord/gateway` and `@seedcord/$1`, so such projects are clearly supported.

*Caveat:* whether every real project also depends on `seedcord` directly depends on what templates the scaffolder generates, which I didn't confirm. If it always adds `seedcord`, this matters less.

## 8. The bot token is passed on the command line

**File:** `create.ts:203`

**Reproduced.** `shellArgs` contains `"--token","MTIzNDU2Nzg5.SECRETPART.TOKENTAIL"`. Any local user or process can read the token from the process list (`ps`, Task Manager) while the scaffolder runs. Passing it through an environment variable or letting the CLI prompt for it (`--no-token`, then writing `.env`) avoids this.

## 9. Error popups repeat for a broken `package.json`

**File:** `helpers.ts:35-43`

**Reproduced.** One malformed `fixtures/broken/package.json` produced **4** "Failed to parse JSON" error popups: one at startup and one for each of 3 edits to an unrelated `package.json`. Failed parses aren't cached, so every re-check shows the popup again. Logging these instead would avoid the noise.

## 10. A Gateway bot can be created with no intents

**File:** `create.ts:92-104`

**Reproduced.** If no intents are ticked, `showQuickPick` returns `[]`, which passes the `!runnerOrIntents` check, and the extension passes `--capabilities ""`.

**From the CLI's source.** `bi("")` returns `[]` without an error, so the project is created with no intents. This is a UX gap, not a crash. The extension should either require at least one intent or ask the user to confirm.

## 11. Nx caching is enabled on tasks that change files

**Files:** `extensions/vscode/project.json:26-29`, `extensions/jetbrains/project.json:20-23`

- `VSCode:resync` (`pnpm install && nx run VSCode:build`) is marked `cache: true`. On a cache hit Nx replays the old output and skips `pnpm install`.
- `JetBrains:ktlintFormat` rewrites source files and is marked `cache: true`. On a cache hit no formatting happens.

**Fix:** remove `cache: true` from both.

## 12. The commit-msg hook depends on Bun

**File:** `.vite-hooks/commit-msg` contains `bunx commitlint --edit $1`.

This is a pnpm workspace. Bun isn't in `package.json` or `mise.toml`, so committing fails for any contributor without Bun installed. `commitlint` is already a dev dependency.

**Fix:** `pnpm exec commitlint --edit "$1"` (which also quotes `$1`).

## 13. VS Code project housekeeping

- `src/pm.ts` is never imported. Its three functions are identical except for the subcommand.
- `@reactive-vscode/vueuse` is a dependency but is never imported.
- `discord.js` is a runtime dependency only to list colour names. It isn't bundled (the built file keeps `require("discord.js")`), and neither are `@sapphire/result`, `dedent` and `validate-npm-package-name`. They must ship in the `.vsix`, and packaging pnpm's linked `node_modules` with `vsce` is fragile. The colour names match the CLI's list exactly (checked), so a hard-coded array, or bundling the dependencies, would remove this risk.

## 14. The JetBrains plugin is still the template

- `plugin.xml`: vendor URL `https://www.yourcompany.com`, and the description is the template text ("Enter short description for your plugin here."). JetBrains Marketplace rejects both.
- `<depends>JavaScript</depends>` is a hard dependency the code never uses. It limits which IDEs can install the plugin.
- The only feature is the sample "random number" tool window (`MyToolWindowFactory.kt`).
- `gradle.properties` doesn't set `kotlin.stdlib.default.dependency=false`, which the IntelliJ Platform Gradle Plugin recommends so the plugin doesn't bundle a second Kotlin standard library.

## 15. CI Java version (unverified)

`.github/workflows/ci.yml` has no `actions/setup-java` step and `build.gradle.kts` sets no `jvmToolchain`. The IntelliJ 2025.3 platform needs Java 21, and `mise.toml` pins Java 25 locally. If the runner's default `JAVA_HOME` is older, the JetBrains build (and Nx's Gradle project graph) may fail in CI. I couldn't confirm this because Gradle can't download dependencies in this environment. Running the build in CI or a recent CI log would settle it.

Other mismatches: CI uses Node 24, while `mise.toml` and `@types/node` use 22. `husky` is installed but unused (hooks live in `.vite-hooks`).

---

## What I could not test

- **Running `create-seedcord`.** This environment blocked running the downloaded scaffolder (and an npm test that only printed the arguments it received). Bugs 1, 2 and 10 rest on the CLI's published README and code, plus the exact command line the extension produced.
- **The JetBrains build and Nx's view of the project's tasks:** Gradle couldn't download dependencies in this environment.
- The test script is at `/tmp/claude-0/s/020119031457/scratchpad/harness.cjs`. Run it with `node harness.cjs <scenario>` from `extensions/vscode` after `vp pack`. Scenarios: `activation`, `events`, `scoped-pkg`, `bad-json`, `rundev`, `create-http-npm`, `create-gateway-pnpm`.
