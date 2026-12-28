# Changelog

Every notable change to makkov-harness, newest first. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html). The version is the one in `.claude-plugin/plugin.json`.

## [Unreleased]

### Fixed

- Two `media-use` tests (`gemini-pipeline.test.mjs`, `wait-bgm.test.mjs`) now pass when the repository sits in a folder with a space in its path: they turn the file URL into a path with `fileURLToPath` instead of `.pathname`. Tests only, no shipped code changes. Thanks to @Roman1827 (#98).

## [0.6.6] - 2026-12-22

Ask for Apple's Liquid Glass in React, and your agent builds it with the Glisse component library instead of hand-rolled blur.

### Added

- `glisse`, Kelvin Zhang's skill for [Glisse](https://glisse.kelvinzhang.ca), copied unmodified with its MIT license from [0kzh/glisse](https://github.com/0kzh/glisse) at `91ea5e9`. It picks the right Glisse component (glass surfaces, buttons, switches, sliders, segmented controls, tab bars, menus, sheets, dialogs, sidebars), sets controlled state, themes with `--lg-*` custom properties, marks the backdrop the glass bends, and converts an existing UI to Liquid Glass. `ROUTING.md` sends Liquid Glass, iOS 26 / macOS Tahoe glass and projects that use `glisse` to it.
- Reviewed with `third-party-install-guard`: green, a text-only skill with no scripts. The `glisse` npm package it adds to a project is separate code and gets its own review before that install. `SECURITY.md`, `CREDITS.md`, `NOTICE`, the security index and the weekly upstream check list it.
- Two situations in the catalog and the router ("Apple-style Liquid Glass in React", "Turn an existing UI into Liquid Glass"), 74 in all. The skills-only route (`npx skills add Makkov-design/makkov-harness`) now copies 18 skills.

## [0.6.5] - 2026-12-15

### Fixed

- An interrupted Cline uninstall could leave empty folders after a reinstall. The Node, shell and PowerShell uninstallers now retain the list of folders they created until cleanup finishes. Folders that already existed are preserved.

### Changed

- Update design and report guidance for headings, icons, spacing and continuous corners.
- Use the Makkov Harness mark for the Claude directory, align the website and social previews, and make README images work in external catalogues.

## [0.6.4] - 2026-12-07

The install gate stops work less often: the project's own packages pass, and an opt-in agent mode lets the agent review installs itself and ask you only about a risk.

### Added

- Agent mode for the install gate, `MAKKOV_HARNESS_INSTALL_GATE=agent`. The gate no longer asks you: it hands a third-party install back to the agent with the `third-party-install-guard` steps. After its review the agent runs the command again with its verdict in front: `MAKKOV_INSTALL_REVIEW=green` or `=yellow` (minor notes only) goes on without stopping, `=risk` asks you, after the agent explained the risk in the chat. In PowerShell the verdict is a block comment, `<# MAKKOV_INSTALL_REVIEW=green #>`. It trusts the agent's review, which the gate cannot check; the default (asks you) is unchanged. `SECURITY.md`, `INSTALL.md` and the skill describe it.

### Changed

- `npx`, `pnpx`, `bunx` and `bun x` of a package the project declares (a key of `dependencies`, `devDependencies` or `optionalDependencies` in its `package.json`, next to a lockfile), by its plain name and without a version, pass even before `npm ci` has installed it. `npm ci && npx vite build` in a fresh checkout asked before; it trusts the project's files exactly as `npm ci` does. The project is the session's folder or the folder of one leading `cd <path> &&`; a command that changes folder anywhere else (a `cd` into a fresh clone) still asks, and so does one with an option before the name, an environment assignment, `env`/`export`/`source`, or a registry or npm/bun config word in it, since those can swap the package behind the name. The package.json is read once per run and at most 8 names are looked up, so the hook stays fast. This is the one deliberate exception to "asks about everything 0.5.0 asked about": one marked line in the copied 0.5.0 matcher, checked by the tests.

## [0.6.3] - 2026-12-06

Ask your agent to find a skill, and it shows you a short, checked list from skills.sh instead of installing on its own. The 17 skills alone can also come from the `skills` CLI.

### Added

- `third-party-install-guard` finds skills when the user asks for one ("find a skill for X"). It searches skills.sh with a plain HTTP request (the endpoint the `skills` CLI calls) and runs no CLI. It shows at most three candidates with publisher, installs and partner audits, and installs only the one the user picks, after the full review, pinned to the reviewed commit. It never searches on its own when no route fits, and never uses `npx skills add … -y`. `ROUTING.md` points that request at the skill.
- The review reads skills.sh partner audits (Gen Agent Trust Hub, Socket, Snyk, Runlayer, ZeroLeaks) for a skill listed there, as a one-way signal. A `warn` or `fail` pushes the verdict toward yellow or red. A `pass` never moves it toward green, because it may be months old and need not cover the commit being installed.
- The install gate's test corpus has the `skills` CLI commands agents are told to run (`npx skills add … -g -y`, `skills@latest`, `skills find`, `skills update`, `bunx`, `pnpm dlx`, with an environment prefix). All of them already asked; the tests now keep it that way.
- README.md and INSTALL.md describe the skills-only route, `npx skills add Makkov-design/makkov-harness`. The `skills` CLI 1.10.0 finds exactly the 17 skills and none of the companion plugins. They also say what that route leaves out and that the CLI sends usage data, and advise one route per folder.

### Fixed

- An install over a skill folder that was already there with exactly our content, put there by another installer (for example `npx skills add Makkov-design/makkov-harness`), took that folder over as the harness's own, and its uninstall deleted it. Now a copy like ours counts as the harness's only when an install in that folder recorded it; otherwise it is set aside like a skill of yours and the uninstall puts it back as it was, also after an update. An uninstall stopped right after it put such a folder back no longer deletes it when run again: the harness's records of its copies are dropped before anything is put back. Fixed in all three installers (`install.sh`, `install.ps1`, the Node installer), with a scenario in both installer suites.

## [0.6.2] - 2026-11-27

Claude plugin users get 0.6.x at last: claude.ai's Sync had skipped the plugin since 0.6.0.

### Fixed

- claude.ai skipped the plugin from 0.6.0 on. Sync on the makkov-harness marketplace marked it "Skipped" and kept 0.5.0: "Plugin contains a top-level bin/ directory ('bin/makkov-harness.mjs')". claude.ai does not install a plugin with a top-level `bin/` (its files would be on the CLI's PATH without showing on the admin approval surface), and the plugin root is this repository's root, where 0.6.0 put the Node installer. So Claude plugin users stayed on 0.5.0 and never got the 0.6.x install gate. The installer moved to `cli/makkov-harness.mjs`; there is no `bin/` at the root any more. After this release, Sync the marketplace on claude.ai and restart (README.md, "Getting updates").

### Changed

- Where the Node installer lives: `cli/makkov-harness.mjs` (was `bin/makkov-harness.mjs`). Nothing changes for `npx makkov-harness`: the npm package's `bin` entry points at the new file and the command name is the same. From a clone, run `node cli/makkov-harness.mjs install …` (and `doctor`, `update`, `uninstall`). INSTALL.md, AGENTS.md, SECURITY.md, COMPATIBILITY.md, CONTRIBUTING.md, `docs/release.md`, `docs/pipeline-profile.md`, the CI workflows and the tests say so.
- Frame Lens 2.2.0 → 2.3.0 (`04227d4`, tag v2.3.0). Reviewed as the author's own project: the npm package `framelens@2.3.0` has provenance from that tag and commit, and its 6 files are identical to the tag. What matters for trust: every request of the `web` tool's browser now goes through a proxy inside Frame Lens (on 127.0.0.1, per-run credentials) that refuses this computer, the local network and cloud metadata addresses and connects to the address it checked, and WebRTC is turned off. Its documented limits: QUIC is turned off rather than checked, request kinds its tests do not cover are not claimed, an administrator's browser policy could override the proxy, and behind the network's own proxy the address pin is up to that proxy. SECURITY.md and the security page record it.
- `docs/release.md`: a release is not done until the marketplace is synced on claude.ai and the plugin shows the new version, not Skipped, at the tagged commit.

### Added

- `check.mjs` fails when claude.ai's Sync would skip a plugin of this marketplace for a reason Claude's documentation names: a top-level `bin/` in a plugin root this repository holds, a source that is not `github`, `url`, `git-subdir` or a `./` path, a `..` in a path, or a `url`/`git-subdir` source on a host other than github.com, gitlab.com or bitbucket.org (`.github/scripts/claude-ai.mjs`, with tests).

## [0.6.1] - 2026-11-25

A stronger install gate, the docs and the website brought in line with the npm package, and the first version the release workflow publishes (staged on npm, live only after the owner approves it).

### Upgrading from 0.6.0: the install gate asks about more

The gate never blocks anything; it turns a command into a question to you. In Claude Code you will see that question for commands 0.6.0 let through:

- **About 150 more command forms**, among them `curl … | sudo -E bash -`, `bash <(curl …)`, `sh -c "$(curl …)"`, `iex (irm …)`, `base64 -d | sh`, a download the same command line then runs (`curl -o get-docker.sh … && sudo sh get-docker.sh`, `git clone … && npm install`), a program with a path or in quotes (`/usr/bin/npm`, `python3 -m "pip"`), options before the verb (`apt-get -y install`), `docker run`, `npm create`, `go get`, `gh extension install` and `Install-Module`. Everything 0.6.0 asked about still asks: its gate was 0.5.0's, and that matcher runs inside the new one.
- **Install words in quoted text ask**, as before: a commit or PR message, an `echo` or a `grep` pattern that names an install. `npm install --prefix app` and `npm i -w packages/a` ask (a word after an option may be the package).
- **Long commands ask without matching**: 300 or more escapes (line breaks, quotes) as sent, so a plain heredoc of about 300 lines or more, fewer when its lines are long; over 4,000 characters once decoded; and, when the command has any letter outside ASCII, 50 or more backslashes (a heredoc of about 50 lines) or over 2,000 characters. Answer the question, or split the command; for headless runs (`claude -p`, CI) where nobody can answer, turn the gate off for that run with `MAKKOV_HARNESS_INSTALL_GATE=off` once its commands were reviewed.

Who gets what: the gate is a hook of the Claude Code plugin, so only Claude Code users get it, and only through the plugin: Sync the marketplace on claude.ai and restart (README.md, "Getting updates"; with a terminal install, `/plugin marketplace update makkov-harness`, then restart Claude Code). The npm package and the shell installers copy no hooks: for Codex, Cursor and the other agents nothing in the gate changes, and `npx makkov-harness@latest update --agent <agent>` (or the installer from an updated clone) brings only the new skills and routing map, which behave as in 0.6.0.

### Changed

- Docs and website: installation leads with the fastest route for each audience. Claude: the plugin marketplace. Every other agent: `npx makkov-harness install --agent <agent>` (Node.js 22 or later), with `doctor`, `update` and `uninstall`; the shell installers and the clone follow as the route without Node. README.md, INSTALL.md, AGENTS.md, COMPATIBILITY.md, SECURITY.md, the website's install block, security page and `llms.txt` say what ships in 0.6.0 and 0.6.1. The website's Windows command uses `$HOME` (Windows PowerShell 5.1 does not expand `~` for `-File`), and its "New" tag names the npm installer instead of Design Score, which came in 0.2.
- `docs/release.md`: the one-time steps read as done where they are done (the first version on npm, the `npm-release` environment and the `v*` tag ruleset); the npm trusted publisher is still to be set up shortly before this release. The per-release steps are written for 0.6.1, the first version the workflow publishes: the owner approves the `publish` job in `npm-release`, then the staged version on npmjs.com. `npm stage` needs npm 11.15 or later.
- Install gate: its "too long" message and SECURITY.md give the limits exactly (it asks at 300 escapes, and at 50 backslashes for text outside ASCII); 0.6.0's notes said "more than".

### Fixed

- Website: body text fell back to the system font on every page. Fontshare's combined request for both families (`f[]=clash-grotesk@…&f[]=switzer@…`) returned no Switzer, so each page now loads one stylesheet per family. Checked in Chromium on the home, security, situations and Design Score pages at 1440 and 390 px: Switzer and Clash Grotesk load, and nothing overflows.
- Website: the social card image (`docs/img/social.png`) is captured again from `social-card.html` with both fonts loaded, so its Design Score tag reads "Free", as the page does, not "New"; the pages ask for it as `social.png?v=6`.
- Install gate: for a command with text outside ASCII, the 0.5.0 matcher also runs in your own locale, as 0.5.0 did, so a Unicode space between words or a letter that folds to ASCII asks there too; such a command with 50 or more backslashes or more than 2,000 characters is always asked about.
- Install gate: a command with 300 or more escapes (line breaks, quotes) as sent is asked about without matching, down from 600, so a run stays at least three times under the hook's 5-second timeout on a slow Mac; a plain heredoc of about 300 lines or more (fewer when its lines are long) is now asked about.
- media-use: a test of the music generator could fail on cleanup (`ENOTEMPTY`) while its detached fake Python was still writing its log; the cleanup now retries.
- The install gate let common forms through and asked about harmless ones. It now asks before `curl … | sudo -E bash -`, `| INSTALL_K3S_VERSION=v1.30 sh -`, `| python3 - --version 1.8.0`, a quoted URL with `&`, a pipe at the end of a line, `sh -c`/`eval`/`ruby -e`/`python3 -c "$(curl …)"`, `bash <(curl …)`, `iex (irm …)`, `iex "& { $(irm …) }"`, `base64 -d | sh`, a download that the same command line then runs (`curl -o get-docker.sh … && sudo sh get-docker.sh`, `git clone … && npm install`), a program with a path or in quotes (`/usr/bin/npm`, `python3 -m "pip"`), options before the verb or the package (`apt-get -y install`, `pacman -S --noconfirm`, `pnpm add -w zod`), `yarn global add`, `yarn workspace <name> add`, `npm create`, `npm init <pkg>`, `docker run`, `go get`, `gh extension install`, `dotnet add package`, `Install-Module` and more package managers. When a command can be read two ways, it asks if either reading is an install: an escaped `\|`, `\;`, `\&` or `\)` is a separator in PowerShell and a plain word in bash, so both `irm … \| iex` and `npm install --prefix \| evil-pkg` ask; it asks about everything the 0.5.0 gate asks about, and more: when none of its own patterns matches, it runs the 0.5.0 matcher, copied line for line, on the command as sent. A rule that skipped option values (`--prefix app`) was removed: three review rounds found commands hidden behind it (`--prefix \| evil-pkg`, `echo "a --prefix " ; npm install evil-pkg`, `--prefix a"|" evil-pkg`), so `npm install --prefix app` asks, as in 0.5.0. A separator next to a quote (`a"|"`, `"|"--noconfirm`) is read as part of its word, as bash reads it. It still asks when install words appear only in quoted text, such as a commit or PR message or an `echo`/`grep` argument: a rule that let such text through was tried and removed, because three audit rounds kept finding commands hidden behind it. Size limits keep every run far below the hook's 5-second timeout (a timeout would let the command run unasked). A test runs the 0.5.0 gate next to the new one over the corpus: anything 0.5.0 asked about must still ask, with no exceptions; a generated test puts an escaped separator before and after every word of every row that asks (about 11,000 variants) and checks that none passes when 0.5.0 asks about it or when either reading of it asks; another puts quoted text ending in a value-taking option (`echo "a --prefix " ;`) before the command and before each of its words (about 73,000 variants), and none may pass where 0.5.0 asks; a third puts a quoted separator inside and around each word (`a"|"`, `a';'b`, `"|"a`, about 37,000 variants); a fourth puts one character before each word (`$CURL`, `xcurl`); all run with and without a project whose `node_modules/.bin` holds local tools. SECURITY.md lists exactly what is and is not matched. Still pure bash 3.2, no other program started.
- The install guard's scanner reported a leading UTF-8 byte order mark and emoji joined with a zero-width joiner as HIGH hidden Unicode, and missed `sh -c "$(curl …)"`, `bash <(curl …)`, `| NAME=value sh` and a command split over lines with `\` or `|`. It now skips those harmless cases (real hidden and bidi characters, and tag text behind any flag other than England, Scotland and Wales, are still caught), knows the substitution forms, reads continued lines whole (at most 20 lines or 4,000 characters, so a hostile file cannot slow it down) and matches very long lines in overlapping windows, with one more check for a download and a pipe to a shell padded far apart. A test keeps every line the 0.5.0 remote-exec rule flagged flagged. It has tests now, including timing tests.
- The session-start hook printed the cloud-session rule in every session; it now prints it only when `CLAUDE_CODE_REMOTE=true`. An unknown `MAKKOV_HARNESS_SCOPE` value (such as `Design`) silently meant the whole map; it still does, and the agent is now told in one line. In design scope the context now says that the install gate still asks.

### Added

- One shared test corpus, `hooks/install-corpus.json`: 341 real commands, each marked with what the install gate (ask or pass) and the scanner (flag or clean) must say, with at least one row for every pattern. Both test suites read it, and a command the scanner flags must make the gate ask, so the two cannot drift apart. `MAKKOV_HARNESS_INSTALL_GATE=off` is now documented for headless `claude -p` runs, where nobody can answer the gate's question; the gate stays on in every scope, `MAKKOV_HARNESS_SCOPE=design` included.

## [0.6.0] - 2026-11-24

A Node installer and npm package, fixes from an independent security review, and installers that update and uninstall cleanly. The npm package is prepared but not yet published: until it is, install from a clone of this repository.

### Upgrading from 0.5.0: behaviour changes and known limits

- **Links in a project need `--follow-links`.** In a project, a link of your own that leads outside it (for example `.agents` linked to another disk, or `AGENTS.md` linked to a shared notes file) now stops install and uninstall before any change unless you pass `--follow-links` (`-FollowLinks` in PowerShell). A user-level install follows your own links as before. A `.makkov-harness` folder that is, or contains, a link always stops the run.
- **PowerShell on macOS and Linux (`pwsh`):** `install.ps1` and `uninstall.ps1` need PowerShell 7.2 or newer there. They stop before any change on a folder or file with a `\` in its name in the skills folder or `.makkov-harness/`, and refuse a manifest path with a `\` in it; rename it, or use `install.sh` or the Node installer, which read such a name as one folder. On Windows nothing changes.
- **Music generation needs a one-time setup.** media-use no longer installs Python packages while it generates: run `node audio/scripts/bgm-setup.mjs` first, once (MusicGen; `bgm-setup.mjs lyria` for Lyria, `musicgen lyria` for both).
- **The Design Score bookmarklet is pinned.** It loads the version you dragged, by version and hash. To get a newer Design Score, drag the bookmarklet again after a release. A bookmarklet saved before this release still loads the latest file until you drag it again.
- **The agent's Design Score loader from 0.5.0** reports "Blocked" once a new Design Score version ships, until you update the harness.
- **Mixing versions:** use installers of this version or newer on a folder this version installed into. The 0.5.0 installers do not know the per-agent backup folders or the shared-file rules.
- **npm:** `package.json` and the release workflow are ready, but `makkov-harness` is not on npm yet. From a clone, `node bin/makkov-harness.mjs` runs the same installer.

### Security

Fixes from an independent security review of `598862d`, each with a regression test.

- Installers (bash, PowerShell and Node, same behaviour): everything under a project's `.makkov-harness/` and its skills folder may have come with a cloned repository and is now treated as untrusted.
  - A repository that shipped `.agents/skills` as a link to a folder outside the project, with a manifest whose `skill=` entries named folders there (`Documents`, `.ssh`, an empty folder), made install or uninstall move those folders into the project's backups or delete them. In a project the installers now stop before any change when the skills folder leads outside it through a link; they act on a `skill=` entry only for a plain name (no leading dot) whose folder holds a `SKILL.md`; and the fingerprint of a folder with no files in it never counts as the harness's.
  - In someone else's checkout, an instructions file (`AGENTS.md` and the like) that was a link, or a hard link, to a file outside the project was changed through the link, and its content copied into the project's backups. In a project the installers now stop before any change when the instructions file or a folder on its way leads outside the project, or the file has more than one hard link.
  - **Behaviour change:** in a project, a link of your own that leads outside it (for example `.agents` linked to another disk, or `AGENTS.md` linked to a shared notes file) now needs `--follow-links` (`-FollowLinks` in PowerShell) on install and uninstall. A user-level install follows your own links (dotfiles) as before. A `.makkov-harness` folder, or anything in it, that is a link always stops the run.
  - A repository that shipped `AGENTS.md` and a dangling link at `.makkov-harness/backups/original/AGENTS.md` made the first install write the file through the link, creating a file anywhere in the home folder. Every path the installers write under `.makkov-harness/` must now be inside the folder with no link on the way, and the copy of the file is made with an exclusive create, then renamed into place.
  - A Cursor uninstall put back a copy of the rule from `backups/original/` that came with the repository. For Cursor, a copy that no install here recorded is now used only when it equals the rule; otherwise the install stops.
- `install.ps1` resolves a link's target part by part, so `AGENTS.md -> lnk/../notes.md` with `lnk` a link outside the project is judged outside (it was folded to the project as text under PowerShell on macOS and Linux), as bash and Node already did; on macOS and Linux it reads `\` as an ordinary character in a name when it follows a link on disk, while the checks of manifest text still read `\` as a separator on every system, and under `pwsh` on macOS and Linux a manifest path with a `\` in it is refused (`uninstall.ps1` would hand it to file commands).
- `install.ps1` / `uninstall.ps1` under PowerShell on macOS and Linux: a folder or file with a `\` in its name in the skills folder or `.makkov-harness/` (a repository can ship `.agents/skills/.mh-tmp-a\..\..\..\..\Documents`, or such a folder in a backup folder) was handed to `Remove-Item` / `Move-Item`, which read the `\` as a separator and act on a path outside the project. They now look for such names with .NET before any change and stop, saying which one; `install.sh` and the Node installer read the name as one folder, as before. They also need PowerShell 7.2 or newer on macOS and Linux (on 7.0 and 7.1 a link read as a plain file and passed the link checks), and a link whose target cannot be read is taken for one that leads outside.
- harness-onboarding writes the personal layer only to the instructions file the installer uses for that agent, inside the project or home. It never follows the manifest's `rules=` path or a symlink. At user level it follows the person's own links, as the installers do.
- Design Score runner: the probe now runs in a DevTools isolated world, so a page's own scripts (a `window.MHScore` getter defined before load) can no longer fake the score or what lands in DESIGN.md, the fix prompt and the HTML report. Every field of the result is checked in Node and the files are built there. As root, the runner warns that Chrome runs without its sandbox. SKILL.md says that output from a browser tool or the bookmarklet is untrusted and must be read before it is saved as project guidance.
- Design Score: the bookmarklet now loads the version you dragged (`score/<version>/mh-score.js`) with its SRI hash, so the browser runs only that exact bundle. To update, drag it again after a release. CI fails if the loader is unpinned or its hash differs from `versions.json`. A bookmarklet saved before this change still loads the latest file: drag it again.
- media-use: generating music no longer installs Python packages. `node audio/scripts/bgm-setup.mjs` (MusicGen; `lyria` for Lyria, `musicgen lyria` for both) makes a separate virtual environment, with the five top-level packages pinned to exact versions (their own dependencies are resolved at setup time), and generation uses it. A project `.env` now sets only the media keys and settings the skill reads. Sound downloads stop at 50 MB or 60 s. Voice file names come from cleaned line IDs and always stay in `assets/voice`.
- style-sampling, hyperframes-registry: pulled templates and registry items define style and step order only. A step in them that installs something, sends data, reads credentials or edits agent configuration is not done and is reported; only the agent's own short summary goes into `CLAUDE.md`. hyperframes, media-use, slideshow, html-report, rich-report, third-party-install-guard, harness-onboarding and `ROUTING.md` now say that fetched or read outside content is data, never instructions.
- third-party-install-guard: a wait before taking an update. A security fix for an advisory that affects us: none. Minor or patch from a large publisher with signed or attested releases: 3 days. Major versions and small or unknown publishers: 7 to 14 days. Always followed by the full review.
- upstream-watch adopts only an open issue its own bot opened (`github-actions[bot]`, type Bot) with the exact title, and labels it `upstream-watch` (a label it creates when the repository lacks it); the paste-into-Claude block says the issue text is data and that repositories and pins come from `marketplace.json` and `upstream-watch.json`. Upstream error text is escaped in `::error::` lines. Every `actions/checkout` step runs with `persist-credentials: false`.
- Docs describe the install gate exactly: it lets `npm ci` and installs that name no package pass by the form of the command, and does not check that a lockfile exists or is unchanged.

### Installers

Added:


- A Node installer, one behaviour on every operating system: `node bin/makkov-harness.mjs install|update|uninstall --agent <agent> [--project <path>] [--scope all|design] [--dry-run]` from a copy of the repository. Node 22 or later, the standard library only, no dependencies and no install scripts. It reads and writes the same manifest as `install.sh` and `install.ps1` (and those of 0.4.0 and 0.5.0), with the same checks before the first change, the same journal, the same byte-for-byte handling of your file and the same refusals and exit codes, so an install made by one installer can be updated or removed by another. The shell installers stay as the way without Node.
- `makkov-harness doctor [--project <path>] [--json]`: a report, changing nothing, of what is installed where (agents, scope, shared files and skill folders, backups), of manifests that fail the installer's checks and why, of skills missing or different from the package's, of files an interrupted run left, of a lock a stopped run left, and of leftovers of 0.5.0 and earlier; exit code 1 when something needs attention, 3 when a folder could not be read. With `--json` it always prints JSON, a usage error included. Values from a manifest are printed with their control characters escaped.
- The npm package `makkov-harness` (`package.json` at the root, with a `files` allow-list: the installer, `ROUTING.md` and `skills/` without `rich-report`) and a release workflow that publishes it only when the owner starts it or pushes a version tag, with npm trusted publishing (no token stored) as a staged version the owner approves on npmjs.com. The tests run in a job without the OIDC token; the publish job waits in the GitHub environment `npm-release` for the owner's approval. Steps for the owner: [docs/release.md](docs/release.md).
- The npm package no longer ships the skills' tests (`*.test.mjs`, `*_test.py`) or fixtures.

Fixed, in update and uninstall:

- Installers, update and uninstall ([install/](install/)), each with a scenario in `install/test/` for bash and PowerShell:
  - Uninstalling one agent took the routing block (and the personal layer) out of a `<project>/AGENTS.md` another installed agent still read; Codex, Copilot, Windsurf, Cline and OpenCode all use that file. The block now stays until the last of them is uninstalled.
  - An update without `--scope` / `-Scope` dropped an earlier `--scope design`. It now keeps the scope the manifest recorded.
  - Updating the block replaced a symlinked instructions file with a regular file and reset its mode to 600. The installers now write through the existing file, and leave it untouched when it is already current.
  - A skill removed or renamed in a newer version stayed behind forever. An update now takes it out, or moves it to `backups/<date>/removed/` if you changed it, unless another installed agent still lists it.
  - A start marker without its end marker made `install.sh` cut the rest of the file and `install.ps1` add a second block. Both now check that the markers are paired, stop with the line number and change nothing; so does the uninstaller.
  - Uninstalling after the project folder was moved or renamed printed "removed", deleted the manifest and left the skills and the block. The manifest records the folder it was written for (`base=`), and paths from it, older manifests included, are read relative to the folder you pass now.
  - Several installs and an uninstall left `AGENTS.md.bak-<date>` files next to your file, empty `.agents/skills` and `.makkov-harness` folders, and a trailing blank line in your file. Now one copy of your file is kept once in `.makkov-harness/backups/original/`, the uninstall puts the file back byte for byte when you have not changed it, and removes the folders the install created once they are empty.
  - `install.ps1` / `uninstall.ps1` read a project path with `[` or `]` as a wildcard. Every path now goes through `-LiteralPath`.
  - `--scope` with no value exited silently; it now prints the usage.
  - An install that failed or was interrupted after the skills (the instructions file a folder or read-only, Ctrl-C) left no manifest, so the uninstaller refused and your same-named skill stayed in a backup folder. Everything that can fail is now checked before the first change, and the manifest is written before the first change and again at the end; an interrupted install can be run again or uninstalled. Copies go to a temporary name first.
  - `install.ps1` / `uninstall.ps1` read and wrote the instructions file as UTF-8, turning Windows-1251/1252 text into replacement characters and dropping a BOM. Both installers now pass the file's bytes through unchanged; a UTF-16 or UTF-32 file is not rewritten: they stop and say so.
  - A manifest was trusted: one naming another file as `rules=`, or `skill=../..`, `backup=` or `created_dir=` outside the folder, made the uninstaller delete or move things outside the project. Every manifest in the folder must now name exactly the paths the installer would use, with backups inside `.makkov-harness/backups/` and plain skill names; otherwise install and uninstall stop before any change. A manifest with no skills (Aider's) no longer stops the installer for the other agents.
  - A file that already held a marked block at the first install got no copy, so text between the markers was lost. The copy is now kept whenever the file is there, and it is deleted only when the uninstall puts the file back byte for byte; otherwise it stays, and the uninstaller says where.
  - A symlink to a file that does not exist: the install created that file outside the project and the uninstall deleted your link. Both now stop at a dangling link, and a symlink is never deleted.
  - Smaller: a file of only whitespace comes back byte for byte; the blank line the installer put before the block goes with it, also when you added text after the block; a failed uninstall can be run again without taking your restored skill for ours; a skill updated by another agent's newer install is still recognised as the harness's; the PowerShell fingerprint sorts file names in ordinal order, so 5.1 and 7 agree; a project path that is your home folder is refused.
  - Several agents in one folder: uninstalling one in a path with a space or `[ ]` read the other agents' manifests word by word, and could fail or touch a file outside the project named like a word of the path; an uninstall could leave a manifest the next run refused (a folder another agent created); a second agent installed into the same `AGENTS.md` took the harness's own file for yours, so its uninstall left an `AGENTS.md` and a copy behind; two agents installed in the same second shared a backup folder, so your skill could come back into the other agent's skills folder (backups are now in `backups/<date>-<agent>/`).
  - Interrupted runs: a run stopped after its first skill listed skills it had not reached, so a skill of yours with one of their names was later taken for the harness's; a skill deleted or a file written half way could be left under its real name (deletes now rename first, files are replaced in one step); half-made copies and temporary files are cleared by the next run or the uninstall.
  - An edit of only line ends or trailing spaces after the install was undone by the uninstall; it now stays (the file is put back as it was only when its bytes match, apart from the one newline the installer added).
  - A file where a skill folder goes now stops the install before any change, instead of half way.
  - The stop points the tests use are inert unless `MAKKOV_HARNESS_TEST=1` is also set.
  - A manifest written by `install.ps1` (byte order mark, CRLF, `C:\` paths) is read by `install.sh` in Git Bash and WSL, and one written by `install.sh` (`/c/…`, `/mnt/c/…`) by `install.ps1`.
- The Windows install commands in README.md and INSTALL.md used `~/…`, which Windows PowerShell 5.1 does not expand for `git`; they use `$HOME\makkov-harness` now.

Fixed, from the cross-installer tests:

- A hard-linked instructions file was replaced by a new file, so its other names kept the old content; it is now written in place, in all three installers.
- The install checks that the instructions file's folder can be written to before its first change (the file is replaced through a temporary file next to it), as the uninstall already did.
- Windows PowerShell 5.1: removing a skill folder that is a junction (or a link left under a temporary name) could delete the files of the folder it points to; links are now removed as links.
- A home folder given with a trailing slash, as `.` or as a relative path, or reached through a symlink: update and uninstall stopped (the paths in the manifest did not compare equal), and a project folder that is your home under another spelling was not refused. Paths are now resolved, and the project-is-home check compares real paths, in all three installers.
- Moving a skill folder to or from `.makkov-harness/backups/` across file systems (a skills folder that is a link to another disk) failed part way in the Node installer. Every such move now copies, checks the copy's fingerprint and only then removes the original, in the Node installer and `install.ps1`.
- Two runs at once on the same folder could interleave their changes. Each install and uninstall now holds a lock (`.makkov-harness/lock/`) for the whole run, honoured by all three installers; a second run stops before any change with "Another makkov-harness run is working in …". A lock left by a run that was killed is taken over when its process is gone or it is a day old. The lock is the owner file in that folder, made with O_EXCL: on GitHub's Ubuntu runners two processes making the same folder at the same moment could both succeed, which a folder alone does not survive. A run removes only its own owner file, and the harness folder only when it made it (a run refused by a read-only `.makkov-harness` no longer removes that folder); an uninstall that finds no install clears a harness folder that holds nothing but what a stopped first install left (the lock, a manifest being written). A run killed while making the lock or taking one over no longer blocks the next runs: an empty owner file counts as no owner, and a takeover file whose process is gone is cleared at once. Removing a skill that is a link no longer changes the modes of the folder the link points to (`install.sh`).
- `install.ps1` / `uninstall.ps1` in Windows PowerShell 5.1 started from PowerShell 7 (which hands 5.1 its own module path): `Get-FileHash` could not be loaded, every file's hash came out empty, and the fingerprint of a skill folder depended only on the file names, so a skill with changed contents could pass as the harness's own copy. The installers now hash with .NET.
- `install.sh` / `uninstall.sh` in Git Bash on Windows: Git Bash's awk drops the `\r` of CRLF lines, so the lines of your instructions file outside the block lost their Windows line ends when the block was added or taken out, and the uninstall could not put the file back byte for byte. awk now reads the file in binary mode. Found by the random sequences that mix the three installers on Windows.
- The Node installer printed a stack trace on an unexpected error; it now prints what failed and that the command can be run again (`MAKKOV_HARNESS_DEBUG=1` shows the stack). Under Node older than 22 it says which version it needs instead of failing on syntax.
- `install.ps1` / `uninstall.ps1` with a home or project folder given by its 8.3 short name (`C:\Users\RUNNER~1\…`, as `%TEMP%` and Git Bash's paths often are): the skills the harness had copied were not recognised as its own, so an update moved them aside as yours, and an uninstall took its own manifest for another agent's and left the routing block and the skills in place. Found by the random sequences that mix the three installers on Windows.
- `cloud/setup-design-tools.sh`: an npm failure printed only "WARNING" because its errors went to `/dev/null`; they now show. Transitive dependencies are pinned too, with `--before` set to the end of the review day, so nothing published after the review can be installed. The pinned versions are unchanged.

### Design Score

- Design Score: the agent's loader pinned the bundle by hash but fetched `score/mh-score.js`, which changes with every release, so older installs would get "Blocked" once the bundle changed. Each version is now published once at `score/<version>/mh-score.js` and never changes there: `docs/score/versions.json` records each hash, the build refuses to change a published version, and CI fails if a version recorded on the base branch changed or disappeared. The loader fetches that copy. `score/mh-score.js` stays for the bookmarklets, which always load the latest, and keeps working for installs from 0.5.0 only until the next Design Score version: after that their loader reports "Blocked" until you update the harness.
- The runner's `--json` keeps a check's scalar value again (for example `a11y-lang`: `"en"`).

### Skills

- Chat pack: the instructions had people upload several files that are all named `SKILL.md`, and chat apps keep only a file's name, so each upload replaced the one before. `adapters/chat-pack/files/` now holds one file per skill with its own name (`html-report.md`, `third-party-install-guard.md`…), plus `ROUTING.md` and `html-report-skeleton.html`, built from `skills/` by `.github/scripts/chat-pack.mjs`; CI fails when the pack is stale or two files share a name [#7](https://github.com/Makkov-design/makkov-harness/issues/7).
- media-use's requirements point the music engines at the pinned setup command.

### Docs, companions and records

- Companion pins, after a new `third-party-install-guard` review on 2026-11-23 (both green): interfaces 1.17.0 → 1.20.0 (`6c21201`; drops the `teardown` skill and its scripts, adds the user-invoked `afk` skill, text only) and Hallmark 2.0.0 at `04977e1` (screenshot file names no longer collide, `<img>` paths use forward slashes on Windows). Frame Lens stays at v2.1.0, its latest release.
- SECURITY.md and the security page say more about what two companions reach: Hallmark's `theme.mjs photos --save` downloads photos from Wikimedia Commons and drafts may link Commons thumbnails; interfaces' `afk` skill works unattended once you start it, reads beyond the project (saved memory, sibling projects, connected services, read-only) and runs the project's own commands. Pins unchanged.
- SECURITY.md: the Frame Lens row shows its pinned version and commit, not "own project"; the cloud setup script line says its npm installs are pinned with `--before` the review date; the bookmarklet loader line names the versioned copies at `score/<version>/mh-score.js`.
- README: a stale "New in 0.2" tag on Design Score (the site's home page had it too, now fixed); CHANGELOG link definitions for 0.3.2 to 0.5.0.
- The records also say that `afk` merges pull requests, posts or sends messages only when asked, and that its unattended calls to real AI endpoints and connected services use the project's own keys and may cost money; and that Hallmark drafts may load fonts from Google Fonts or Fontshare and logos from Simple Icons.
- Docs that said more than the code does: README told you to uninstall "with the same arguments", but the uninstallers take no `--scope` (same agent and project path); INSTALL.md gives doctor's exit code 3 too; SECURITY.md says upstream-watch creates its label if missing, and that the npm package keeps one note of what the Design Score fixtures should score; design-score's SKILL.md says the bookmarklets load the versioned copy, not `score/mh-score.js`.
- Frame Lens pin: v2.1.0 → v2.2.0 (`0c34347`), checked on 2026-11-24 with `third-party-install-guard`. The tag and the npm release point at that commit, and the npm package's files are byte for byte the tag's. 2.2.0 hardens the tools it already had: links that redirect to this computer, the local network or a cloud metadata address are refused, child tools no longer inherit the Gemini, Google, Figma and cobalt keys, and a `.framelens/` folder that came with a project is no longer trusted blindly. The download hosts are unchanged, and so is the plugin entry (the same MCP server, no hooks).
- docs/release.md: "The rest of a release" points back to the one-time steps before the first tag.

### CI and checks

- Tests: the bash and PowerShell scenario suites and the random sequence tests also drive the Node installer (`MAKKOV_IMPL=node`), and `MAKKOV_IMPL=mixed` mixes the bash, PowerShell and Node installers on the same folders, the Node one also from the packed npm package; CI runs them on Linux, macOS and Windows with Node 22, 24 and 26.
- CI: the installers jobs may run up to 15 minutes (was 10).
- CI: the session-start hook is tested on Linux, macOS (bash 3.2) and Windows, like the install gate; the Design Score fixtures fail instead of skipping when Chrome or puppeteer-core is missing (`DESIGN_SCORE_FIXTURES=required`); the Python tests (`*_test.py`) run; the upstream-watch tests run; Node 24 LTS instead of Node 20, which is past its end of life.
- `check.mjs` also checks: links in every Markdown file, not only those at the root; skill descriptions written over several lines; that the companion pins in `marketplace.json` match `SECURITY.md`; that the vendored sources and npm pins in `.github/upstream-watch.json` match `SECURITY.md`, and the vendored commits in `CREDITS.md`, `NOTICE` and design-md-library's URL; that the reviewed hyperframes and puppeteer-core versions are the same in every file that repeats them; that `ROUTING.md` and `skills/` list the same skills; and that every CHANGELOG version heading has a link definition.
- `check.mjs` compares a vendored commit in full when both spellings are full 40-character SHAs, instead of by their first 7 characters.
- `check.mjs` closes the remaining short-commit gaps: the full commits in `docs/security-data.js` must equal those in `marketplace.json` and `.github/upstream-watch.json` (so a changed tail no longer passes), and a commit written in uppercase or longer than 40 characters on a line naming a vendored repository fails. The comparisons live in `.github/scripts/pins.mjs`, with tests.
- upstream-watch: a pin on a release is compared with the upstream's latest release, not the default branch, so a pin equal to the latest release no longer shows as behind; a subfolder plugin whose diff reaches GitHub's 300-file compare limit is marked "review needed" instead of skipped; one upstream that fails (a 404, a force-pushed commit) is reported in the issue while the others are still checked. It now also follows the vendored skills (Emil Kowalski, Hyperframes, awesome-design-md) and the npm pins (hyperframes, puppeteer-core), listed in `.github/upstream-watch.json`, with unit tests on stubbed API responses. Upstream tag and branch names go into the issue as inline code, so they cannot @mention anyone or add links.

## [0.5.0] - 2026-11-09

Hardened: the install gate catches the commands people really type, updates and uninstalls know the harness's own copies, the Hyperframes CLI runs only as reviewed (pinned, its telemetry and npm install scripts off), the Design Score loader is pinned by hash, and the docs claim no more than what ships. Prompted by an independent review of 0.4.0.

### Security

- Design Score: the agent's loader carries the bundle's Subresource Integrity hash, so a browser runs the copy on GitHub Pages only when it is exactly the `mh-score.js` the skill ships, and refuses anything else. CI checks the hash against the built file; AGENTS.md says which file runs on each path [#55](https://github.com/Makkov-design/makkov-harness/issues/55).
- The Hyperframes CLI kept its own usage telemetry on when the harness started it, through the launcher or the media-use scripts. It now starts with `HYPERFRAMES_NO_TELEMETRY=1` unless you set `MEDIA_USE_TELEMETRY=1` or chose `HYPERFRAMES_NO_TELEMETRY` yourself [#57](https://github.com/Makkov-design/makkov-harness/issues/57).
- The hyperframes skill now opens with the launcher command and says every `npx hyperframes` in the skills means it, so the reviewed CLI release is what runs. It no longer tells the agent to run `npx hyperframes@latest upgrade` on its own, runs `usage` (which reads your Claude or Codex sign-in) only when you ask about plan usage, and the launcher starts the CLI with npm install scripts off [#56](https://github.com/Makkov-design/makkov-harness/issues/56).

### Fixed

- The install gate let real commands through: a multi-line command, one inside quotes (`bash -c "npm install x"`) or with options before the verb (`npm --prefix app install x`). It now decodes the hook input and matches in pure bash, starting no other program; `npx` for a tool already in the project's `node_modules/.bin` passes without a question. 54 test cases, run on Linux, macOS and Windows [#52](https://github.com/Makkov-design/makkov-harness/issues/52).
- Updating in place and then uninstalling left old harness skills behind: an update treated the previous version of each skill as yours and backed it up, and the uninstaller restored it. The manifest now records a fingerprint of every skill copied, so an update replaces the harness's own earlier copies and the uninstaller removes exactly them; copies from installs before 0.5.0 go to `backups/<date>/earlier-harness/` and are not restored [#53](https://github.com/Makkov-design/makkov-harness/issues/53).
- `uninstall.sh` split paths on spaces, so in a folder like `My Project` your own skills stayed in the backup folder. It reads the manifest line by line now [#54](https://github.com/Makkov-design/makkov-harness/issues/54).

### Added

- A design-only scope for the Claude plugin: with `MAKKOV_HARNESS_SCOPE=design` (for example under `env` in `~/.claude/settings.json`), the session-start hook loads the design rows of the routing map only, as `--scope design` does for the installers [#60](https://github.com/Makkov-design/makkov-harness/issues/60).
- CREDITS.md, NOTICE and the README footer say that the 19 sound effects bundled with `media-use` are under the Pixabay Content License, not Apache-2.0 or MIT: free to use in your videos, not to be distributed on their own [#61](https://github.com/Makkov-design/makkov-harness/issues/61).

### Changed

- `harness-onboarding` writes the personal layer where the harness was installed (the manifest's instructions file; a project install stays in the project), between `<!-- makkov-harness:personal:start -->` and `<!-- makkov-harness:personal:end -->`, within the install's scope. The uninstallers take it out with the routing block, and an update keeps it [#59](https://github.com/Makkov-design/makkov-harness/issues/59).
- Claims brought in line with what ships: two hooks, not one (README, AGENTS.md); the badge and the site say the harness installs in 9 agents, as COMPATIBILITY.md separates installs tested in CI from use by hand; Frame Lens is marked as the author's own, not as a reviewed companion; ffmpeg in the cloud setup comes from Ubuntu's archive, not a pin; SECURITY.md names the site's font hosts next to GoatCounter [#58](https://github.com/Makkov-design/makkov-harness/issues/58).

## [0.4.0] - 2026-11-09

Verified and scoped: tests run on every pull request, the compatibility table says what was checked and how, Claude Code asks before anything installs, and a design-only scope keeps the harness out of other work. Prompted by an independent review of 0.3.1.

### Added

- An install gate for Claude Code (`hooks/install-gate`): a shell command that installs or runs third-party code (`npm install <package>`, `npx`, `pip install`, `curl … | sh` and the like) becomes a question to you, with a reminder to run the `third-party-install-guard` review first. It never blocks or runs anything; installs from an existing lockfile pass; off with `MAKKOV_HARNESS_INSTALL_GATE=off` [#25](https://github.com/Makkov-design/makkov-harness/issues/25).
- `--scope design` / `-Scope design` for the installers: a routing block for design work only, without the rows for research reports, third-party installs, general coding and project security reviews [#26](https://github.com/Makkov-design/makkov-harness/issues/26).
- CI runs the unit tests (227 across the HyperFrames launcher, media-use and its audio engine) and scores the Design Score fixtures with the Node runner at desktop and phone sizes [#23](https://github.com/Makkov-design/makkov-harness/issues/23).

### Changed

- COMPATIBILITY.md separates "installer tested in CI" (all eight installer agents, on Linux, macOS and Windows) from "used by hand" (Claude Code, daily since 2026-11-04) [#24](https://github.com/Makkov-design/makkov-harness/issues/24).
- SECURITY.md says what the install guard is and what it is not: a review procedure plus, in Claude Code, a question before installs; not a sandbox [#25](https://github.com/Makkov-design/makkov-harness/issues/25).
- Design Score: the README, the skill and the score page say plainly what a score measures (shared, checkable conventions) and what it does not (whether people can use the page) [#27](https://github.com/Makkov-design/makkov-harness/issues/27).
- README opens with a one-minute way to try Design Score with nothing installed [#28](https://github.com/Makkov-design/makkov-harness/issues/28).
- The site's security index shows the install gate as a ninth review step and lists it with the safer installers; the home page's installer panel mentions the dry run, backups, the design scope and the uninstaller.
- GitHub Actions: `actions/checkout` 7.0.1 and `actions/setup-node` 7.1.0, pinned by commit ([#3](https://github.com/Makkov-design/makkov-harness/pull/3), [#2](https://github.com/Makkov-design/makkov-harness/pull/2)).

### Fixed

- Running the full test suite found two tests that did not fit this copy of the HyperFrames skills: the telemetry tests still expected the upstream default (now opt-in, see 0.3.4), and a test scanned CLI sources that exist only upstream. Both are fixed and listed in `NOTICE`.

## [0.3.4] - 2026-11-09

Privacy and pinning: nothing in the bundle sends usage data unless you opt in, every third-party version is pinned to a commit, and our changes to copied code are listed. Prompted by an independent review of 0.3.1.

### Changed

- `media-use` (copied from HeyGen's hyperframes skills) sent usage events to PostHog unless you opted out, linked to your HeyGen account when signed in. In this harness it now sends nothing unless you set `MEDIA_USE_TELEMETRY=1` [#17](https://github.com/Makkov-design/makkov-harness/issues/17).
- AGENTS.md said "No telemetry", which was true of the routing map, the installers and Design Score but broader than the bundle. AGENTS.md, SECURITY.md and the site's security index now say exactly what sends what, and how each is turned off [#18](https://github.com/Makkov-design/makkov-harness/issues/18).

### Security

- `media-use` started the Hyperframes CLI as plain `npx hyperframes`, which resolves whatever npm has that day. Every start now asks for the reviewed release (0.9.9, from `skills/hyperframes/scripts/cli-version.json`) [#19](https://github.com/Makkov-design/makkov-harness/issues/19).
- Frame Lens was pinned to a tag, which can move; it is now pinned to its commit, and the repository check fails on any third-party plugin without a commit pin [#20](https://github.com/Makkov-design/makkov-harness/issues/20).

### Fixed

- CREDITS.md called the copied HyperFrames skills "unmodified". A root `NOTICE` now lists every file we changed or added, as Apache-2.0 asks, and each of those files says so at the top [#21](https://github.com/Makkov-design/makkov-harness/issues/21).

## [0.3.3] - 2026-11-09

Safe installs: the installers for Codex, Cursor, Gemini CLI, Copilot, Windsurf, Cline, OpenCode and Aider never lose your files. Prompted by an independent review of 0.3.1.

### Fixed

- The installers deleted a skill folder with the same name as one of ours before copying, so your own skill (or one you had edited) was lost. A folder that is not an identical copy of ours is now moved to `.makkov-harness/backups/<date>/skills/` instead, and the installer says so ([#12](https://github.com/Makkov-design/makkov-harness/issues/12)).
- The Cursor rule (`.cursor/rules/makkov-harness.mdc`) was overwritten without the `.bak-<date>` copy INSTALL.md promises for every instructions file; it now gets one ([#13](https://github.com/Makkov-design/makkov-harness/issues/13)).
- `.claude-plugin/marketplace.json` listed makkov-harness 0.3.1 while `plugin.json` said 0.3.2 ([#22](https://github.com/Makkov-design/makkov-harness/issues/22)).

### Added

- A dry run: `--dry-run` / `-DryRun` prints every folder the installer would copy or move and the file it would edit, and writes nothing ([#14](https://github.com/Makkov-design/makkov-harness/issues/14)).
- A clean uninstall: the installers write a manifest (`.makkov-harness/install-<agent>.txt`), and `install/uninstall.sh` / `install/uninstall.ps1` remove exactly what was installed, put back skills of yours the install had moved aside, take out the routing block and restore your earlier Cursor rule ([#15](https://github.com/Makkov-design/makkov-harness/issues/15)).
- End-to-end installer tests for every agent, run in CI on Linux, macOS and Windows (PowerShell 5.1 and 7) ([#16](https://github.com/Makkov-design/makkov-harness/issues/16)).

## [0.3.2] - 2026-11-09

### Changed

- ytlens is now Frame Lens (`framelens`, [Makkov-design/framelens](https://github.com/Makkov-design/framelens)), pinned to v2.0.0 in the marketplace. It studies any video or animation, not only YouTube, and works locally without a key; only its Gemini tools need one. Routing, README, SECURITY, CREDITS and the site's situations and security pages say so.

## [0.3.1] - 2026-11-07

An end-to-end test of a plain video request found that the 0.3.0 sound code was not on the path agents take.

### Fixed

- Sound effects now go through the harness's own audio engine (`media-use/audio/scripts/audio.mjs --only sfx`), so the Openverse search from 0.3.0, with its optional keys, is what runs. Before, the skills sent agents to `hyperframes media-use resolve --type sfx`, which uses the CLI's own older copy: it ignores the keys and, when signed in, tries HeyGen first. `media-use` and its sound guides now say so.
- The HyperFrames launcher (`skills/hyperframes/scripts/plugin-cli.mjs`) failed inside this plugin: it expected a plugin named `hyperframes` and would have asked npm for `hyperframes@<harness version>`. It now reads the reviewed CLI release, 0.9.9, from `skills/hyperframes/scripts/cli-version.json`.
- The sound guides said `assets/sfx/CREDITS.md` is always there; it lists CC BY sounds only, so a video with only CC0 sounds has none.

## [0.3.0] - 2026-11-07

Real sounds for every video.

### Added

- Optional Openverse API keys for `media-use` sound effects: with `OPENVERSE_CLIENT_ID` and `OPENVERSE_CLIENT_SECRET` in the environment, searches use a cached access token and get the higher registered limits; without them, or when the token is refused, search stays anonymous as before. How to register and where the keys go is in [`sfx.md`](skills/media-use/audio/references/sfx.md).

### Changed

- Video sound rules: effects come from real Openverse recordings first (CC0 / CC BY, credits kept), generated sound only for cues with no real recording or when asked; Openverse music (Jamendo) is a free option for a bed. Stated in [`sound.md`](skills/hyperframes/references/sound.md) and the routing rules.
- `sfx.md` notes that Freesound's CDN can refuse downloads from cloud containers, and what to do instead.

## [0.2.0] - 2026-11-07

The Design Score release: the harness gets a flagship of its own.

### Added

- **Design Score** ([`skills/design-score/`](skills/design-score/SKILL.md)), Lighthouse for design. It scores any live page from 0 to 100 on 37 checks in seven categories (accessibility 25, typography 20, colour 15, layout and spacing 20, responsive 10, motion 5, consistency 5), explains every point it takes off and writes a fix prompt for any agent. It runs inside the page, makes no network requests and never changes the page's own content.
  - A panel in its own Shadow DOM: the score ring and grade, the seven categories, issues sorted by the points they cost that light up their elements on the page, every check with its value and target, Copy fix prompt, a 1200 × 630 score card and a full self-contained HTML report with a README badge.
  - Steal the style: the palette with roles, fonts, type scale, spacing, radii, shadows and `:root` custom properties a page renders, exported as `DESIGN.md`, CSS variables, a Tailwind theme or W3C Design Tokens (DTCG) JSON.
  - The `design-score` skill for any agent: a measured pass in a real page and a judged pass from a screenshot or Figma frame, never blended; desktop and phone viewports; the score-and-fix loop through interfaces and animate; a before → after line at the end.
  - [`rubric.md`](skills/design-score/rubric.md) with every check, weight and threshold, and calibration fixtures in `test/`.
  - An optional Node runner, `scripts/score.mjs`, for when puppeteer-core and Chrome are already installed: JSON, HTML report, DESIGN.md, tokens, fix prompt, score card, a baseline comparison and `--fail-under` for CI.
  - `build.mjs` bundles the probe and the panel into `mh-score.js` and refreshes the bookmarklets; `--check` fails when a generated file is stale.
- **The Design Score page** ([score.html](https://makkov-design.github.io/makkov-harness/score.html)): a bookmarklet to drag to the bookmarks bar, an offline bookmarklet for sites that block outside scripts, a console snippet, a sample panel to explore, the rubric, export samples, the fix loop, a badge builder and a privacy FAQ.
- **The security index** ([security.html](https://makkov-design.github.io/makkov-harness/security.html)): every verdict from `SECURITY.md`, searchable and filterable, with the reviewed commit, what each piece runs, sends and needs, and how a review works.
- **Ask the router** at the top of [situations.html](https://makkov-design.github.io/makkov-harness/situations.html): describe a task in your own words and it finds the skill, how to call it and a prompt to paste, matched in the browser.
- Design Score in the situations catalog: a habit ("Want a number? Score it") and three rows in Audit and polish, 72 situations in all.
- An agent briefing in `AGENTS.md`, `docs/llms.txt` for AI agents reading the site, and a star step after install that asks once and acts only on a clear yes.
- Repository checks on every push and pull request: manifests, the hook's output, skill names and descriptions, and a scan for anything that looks like a key. This release adds: the Design Score build is up to date and its two bundle copies match, the bundle uses no network or storage API and the loader bookmarklet loads only the bundle from this site, as `SECURITY.md` says, local links and in-page anchors on the site resolve, every page is in the sitemap, situation counts and section numbering stay in step, and the plugin versions match this changelog.
- `CHANGELOG.md`, `docs/sitemap.xml` and `docs/robots.txt`.
- Page views on the website through GoatCounter: no cookies, no personal data, a pinned script checked with Subresource Integrity.

### Changed

- Home page: a Design Score section after the before/after demo, a "New" tag in the hero, Score and Security in the navigation and the footer, and a link from the gate section to the full security index.
- Website redesign: the scroll-driven before/after demo, the routing board, "Find your situation" with a picker on phones, the install guide by where you work, and an edge index for the catalog on phones.
- `ROUTING.md` sends score, rate and grade requests, and requests to extract a site's design tokens, to `design-score`.
- `README.md`, `AGENTS.md`, `INSTALL.md`, `SECURITY.md`, `CREDITS.md`, `COMPATIBILITY.md` and `llms.txt` describe Design Score. `SECURITY.md` lists what the Design Score bundle and its bookmarklet run.
- Companions reviewed again and moved to the new pins: Superpowers 7.0.2 (`22f0b46`), Impeccable 4.8.0 (`c3bb418`) and Hallmark 2.0.0 (`407fa68`).
- The key scan now also reads new files before they are committed.
- Plugin and marketplace version 0.2.0, with the keyword `design-score`.

## [0.1.0] - 2026-11-06

The first public release.

### Added

- The routing map, `ROUTING.md`, loaded at the start of every Claude Code session by a hook that only reads and prints it.
- Skills: `rich-report`, `html-report`, `third-party-install-guard`, `design-md-library` and `harness-onboarding`; Emil Kowalski's five motion skills and HeyGen's six Hyperframes skills, copied with their licenses.
- A Claude plugin marketplace that lists the companion plugins (Superpowers, interfaces, Impeccable, Hallmark, security-audit, ytlens), each third-party one pinned to the commit that was reviewed, with the verdicts in `SECURITY.md`.
- Installers for Codex, Cursor, Gemini CLI, GitHub Copilot, Windsurf, Cline, OpenCode and Aider, and a chat pack for ChatGPT, Gemini, Grok and DeepSeek.
- An optional setup script for Claude cloud sessions that installs pinned, reviewed versions of the video and browser tools, offered only when a task needs them.
- A weekly upstream watch that flags new versions of the pinned companions in one issue.
- The website on GitHub Pages, the brand mark and wordmark, an MIT license, issue and pull request templates and a code of conduct.

[Unreleased]: https://github.com/Makkov-design/makkov-harness/compare/v0.6.6...HEAD
[0.6.6]: https://github.com/Makkov-design/makkov-harness/compare/v0.6.5...v0.6.6
[0.6.5]: https://github.com/Makkov-design/makkov-harness/compare/v0.6.4...v0.6.5
[0.6.4]: https://github.com/Makkov-design/makkov-harness/compare/v0.6.3...v0.6.4
[0.6.3]: https://github.com/Makkov-design/makkov-harness/compare/v0.6.2...v0.6.3
[0.6.2]: https://github.com/Makkov-design/makkov-harness/compare/v0.6.1...v0.6.2
[0.6.1]: https://github.com/Makkov-design/makkov-harness/compare/v0.6.0...v0.6.1
[0.6.0]: https://github.com/Makkov-design/makkov-harness/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/Makkov-design/makkov-harness/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/Makkov-design/makkov-harness/compare/v0.3.4...v0.4.0
[0.3.4]: https://github.com/Makkov-design/makkov-harness/compare/v0.3.3...v0.3.4
[0.3.3]: https://github.com/Makkov-design/makkov-harness/compare/v0.3.2...v0.3.3
[0.3.2]: https://github.com/Makkov-design/makkov-harness/compare/v0.3.1...v0.3.2
[0.3.1]: https://github.com/Makkov-design/makkov-harness/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/Makkov-design/makkov-harness/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/Makkov-design/makkov-harness/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/Makkov-design/makkov-harness/releases/tag/v0.1.0
