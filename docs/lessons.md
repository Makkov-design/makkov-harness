# Engineering lessons

Short records of what a change taught, so the next change does not relearn it. Newest first.

## 2026-12-06 · A folder exactly like ours is not ours unless a record says so

- **Ownership comes from the record, never from the content.** The install took any skill folder whose fingerprint matched ours for its own, so a folder the `skills` CLI had put there was recorded and later deleted. Matching content proves nothing about who put a folder there; only a manifest line in that folder does. The install now keeps a matching folder in place only when an install here lists that skill, and otherwise sets it aside like the person's own. Enforced by the scenario "over a design-md-library another installer put there" in both installer suites (failed on the earlier installers, and runs for the Node installer through the adapter).
- **Drop a journal record before restoring what would contradict it.** The uninstall put the person's folders back and only then struck the harness's `skill=` lines, so a run stopped in between would see a restored folder exactly like ours still listed and delete it on the next run. The `skill=` lines now go before the restore. Enforced by the `u-restore` stop point and its "stopped" case in the same scenario, which failed with the old order. Same family as "write the journal entry at the moment the state changes" below.

## 2026-12-06 · Installers next to another skill installer

- **Test with the folder another tool already wrote.** The sequence tests start from folders this harness wrote or from the person's own skills that differ from ours. A copy with the same content that another installer put there (the `skills` CLI from skills.sh) was missing from them. The harness install takes such a folder over as its own and records it in the manifest, and its uninstall then deletes it, although the other tool still lists it. Fixed in the next change: a copy like ours counts as the harness's only when an install in that folder recorded it, so the other tool's folder is set aside and put back like the person's own. The scenario (plain, after an update, two agents on one folder) is in both installer suites and failed on the installers before the fix.
- **Hash generated files from what git stores, not from a Windows working tree.** `fingerprints.mjs --write` ran in a checkout where some skills had CRLF line ends, and rewrote the fingerprints of five skills this change never touched. The local test passed because its line-end guard looks at one file only; CI, on LF, failed. Run the script in a checkout with `core.autocrlf=false` (CONTRIBUTING.md says so). The stronger fix, reading the files from the git index, is left for a change to `install/node/`.

## 2026-11-24 · Install gate: no rule that passes

- **A rule that lets something through is where bypasses live.** W2 (`--prefix \| evil-pkg`), X1 (`echo "a --prefix " ; npm install evil-pkg`) and Z1 (`--prefix a"|" evil-pkg`) all came through one rule: joining an option with its value so that `npm install --prefix app` would pass. Each fix of that rule opened the next hole. The owner had it removed; the gate now asks about everything the 0.5.0 gate asks about, and more, and a test checks that with no list of exceptions. A security check that only asks should add matches, not skip text.
- **Prove "never weaker" by construction, not pattern by pattern.** Even with that rule gone, a review found two older differences no test covered: `npx --cache tsc evil-tool` next to a local `tsc` (the new npx parse read the option's value as the tool) and `$CURL … | sh` (0.5.0 matched `curl` anywhere in a word). The gate now keeps the 0.5.0 matcher, copied line for line and checked against the fixture by a test, and runs it when nothing else matched.

## 2026-11-24 · Install gate: two readings, not one rewrite

- **When the shell is not known, match every reading; never replace one with another.** The hook runs for both the Bash and the PowerShell tool, and `\|` means a word in one and a pipe in the other. A first fix rewrote `\|` into a pipe, which closed the PowerShell case and opened its mirror: `npm install --prefix \| evil-pkg` is a folder and a package in bash, and the rewrite made the gate stop at the pipe. The fix that holds keeps the command as written and adds both readings next to it, so adding a reading can only add asks. A generated test (an escaped separator before and after every word of every row that asks) caught a case neither audit listed: a quoted package after such a value.
- **A widening is safe; a removal is a pass rule.** A follow-up read a quoted string after `--prefix` as the option's value and took it out before matching. The gate cannot tell an opening quote from a closing one, so `echo "a --prefix " ; npm install evil-pkg` passed: the removed text rule again, through a new door. It was reverted. What was kept only lets a pattern match more (a package or an `npx` name may start with a quote), and a test proves it: every command and generated variant that asks without those two pieces still asks with them.

## 2026-11-24 · Install gate: the text rule removed

- **A pass rule that keeps needing patches costs more than the false asks it saves.** The rule that let install words in quoted text through (commit messages, `echo`, `grep`) was patched after every audit round, and every round found new ways to hide a real command behind it: a quote inside another quote, a `#` comment, a heredoc body, a typed `;`, a `$'…'` string, a line ending in `\` or `|`, PowerShell quoting. The owner chose to remove it: the gate now asks whenever an install form appears anywhere, and a commit message that mentions `npm install` gets a question. Safety rules that only ask should not have pass rules that depend on parsing the shell's quoting.

## 2026-11-24 · Install gate audit, round 3

- **When a pass rule needs a third patch, shrink it instead.** The "text is only text" rule was patched for `#` comments and heredoc bodies, and the next audit still found three more places where a quote is not a quote: a heredoc body line ending in `\` or `|` (joined with the closing line, so the gate missed where the heredoc ended), `$'…\'…'`, and the PowerShell tool, where a backslash does not escape a quote. The rule now covers only what can be checked by reading: the Bash tool, a single-quoted value or a double-quoted one with no `$`, backtick or backslash, and nothing else in the command that changes what a quote means. The heredoc exception is gone; a heredoc message with install words asks.
- **One grammar per shell.** A hook that runs for two tools must know which one it is reading before it trusts a quote.

## 2026-11-23 · Install gate audit, round 2

- **Quotes are not the only thing that changes what a quote means.** The text rule tracked quoting but not `#` comments and heredoc bodies, where a `'` is plain text; a stray quote there paired with a later one and hid the command between. A pass rule must give up (ask) whenever the command has a construct it does not model, rather than model it halfway.
- **A typed separator can look like a decoded one.** The decoded command turns a line break into ` ; `, so a typed ` ; ` after a heredoc delimiter passed for a real line break. Check structure on the text as sent, where the two differ.
- **A bound added for speed needs a fallback for what falls outside it.** Capping spans and windows in the scanner let a `curl … | sh` padded past the cap through. One cheap, unbounded-but-linear check per line (has `curl`, later has `| sh`) restores what the bounded rule cannot see.
- **"Better than before" needs a test, not a reading.** A differential test now runs the released gate and scanner rule next to the new ones over the corpus; anything the old one caught and the new one lets through fails, unless it is on a short, reviewed list with a reason each.
- **Cover both spellings of a form.** `curl -o file` asked but `curl … > file` did not; `?a=1&b=2` in quotes asked but `\&` did not. When a pattern is added, add its twin in the same commit.

## 2026-11-23 · Install gate audit, round 1

- **A regex change ships with a worst-case timing test, or not at all.** An optional path prefix (`[^ ]*/`) put in front of every program name made the gate quadratic on one long word: 20 KB took 2.5 s, and at the hook's 5-second timeout Claude Code runs the command without asking. A hook that fails open must have hard size limits (cut long words, ask above a length) and a test that feeds it 100 KB of hostile shapes with a time bound. The same holds for the scanner: an unbounded line join turned a 1 MB file of `\`-continued lines into minutes.
- **A "pass" rule added to cut false positives is an attack surface; write it from the shell's grammar, not from text shapes.** Blanking `-m "…"` wherever it appeared let `echo "step -m " && npm install evil && echo " done"` through, because the regex paired the wrong quotes. A pass rule needs the quoting state (the quote must be outside any other quote), the command it belongs to (git/gh/echo only), and the data flow (not piped, not inside `$( )`). Where any of that is unknown, ask.
- **An exemption must list the real values, not their shape.** "Black flag + 1–6 tag letters + cancel" was meant for England, Scotland and Wales and let any hidden text through in six-letter chunks. Allow exactly the known sequences and test that a near miss is still caught.
- **Write install patterns from the vendors' own one-liners.** `| INSTALL_K3S_VERSION=v1.30 sh -`, `| python3 - --version 1.8.0`, a URL with `&` in quotes and a pipe at the end of a line all come straight from real install pages and all passed. Collect them into the corpus first.
- **One option table for four tools is a bug.** `-w` takes a value in npm and none in pnpm; joining it everywhere hid `pnpm add -w zod`. Check every value-taking option per tool.
- **Every pattern alternation needs a corpus row.** A mutation run deleted nine alternations without a failing test. One row per alternative closes that.
- **A security default must not change as a side effect of another setting.** Turning the gate off with the design scope surprised users who had set the scope for routing only; the lead kept the gate on in every scope.
- **Linux green is not macOS green for a regex.** macOS's libc regex allows at most 255 in `{n}` (`RE_DUP_MAX`); `{401}` failed to compile there and silently never matched. bash 3.2 also rewrites strings slowly, so size limits go before any `${x//a/b}` decoding. Keep every bound at 255 or less, and read the macOS job before calling a hook change done.
- **Count the work, not only the size.** bash 3.2 rewrites each match of `${x//a/b}` slowly, so 9,900 escaped quotes in 20 KB took over 4.5 s on macOS while Linux took 20 ms. A limit on the number of escapes (counted with one bounded regex) is what keeps the decode step fast there.

## 2026-11-23 · Install gate and scanner coverage

- **A regex answers "is there any match", not "is this the right parse".** POSIX ERE (what bash `=~` uses) finds a match if *any* reading fits. An option that may take a value (`npm install --prefix app`) can always be read as a flag followed by a package, so alternation cannot exclude it. Rewrite such options into one word first (`--prefix=app`), then match. Do the rewrite case-sensitively: `-w` and `-W` differ.
- **Decode JSON escapes in the right order.** Set escaped backslashes aside before turning `\n` into a separator, or `\` + newline (a line continuation) and a literal `\n` in a `printf` both decode wrong. Do not use `$'\001'` as the placeholder: bash uses that byte internally (CTLESC); `$'\037'` is safe.
- **A shell runs its stdin; most interpreters do only without a script.** `curl … | bash -s -- --yes` runs the download, `curl … | python3 -m json.tool` only reads it. Match shells with any options, and python/node/perl/ruby only when bare or given `-`.
- **Two checks that encode the same knowledge drift unless one data file feeds both.** The gate (commands) and the scanner (file text) now read `hooks/install-corpus.json`, with one invariant: a command the scanner flags must make the gate ask. Add a real-world command there first, then fix whichever check disagrees.
- **Messages are text, but a command substitution in a message still runs.** Blank quoted `-m`/`--body` values, except when they contain `$(` or a backtick, with the usual `"$(cat <<'EOF' … EOF)"` commit message as the one exception.
- **Hidden-Unicode rules need an allowlist for real text.** A leading BOM and the zero-width joiner inside emoji sequences are everyday content; exempt exactly those shapes and test that the same characters elsewhere are still caught.
- **Where bash 3.2 cannot run locally, the macOS CI job is the check.** Building bash 3.2 from source was not possible in the cloud session; keep to bash 3.2 features (no `${x,,}`, no `declare -A`, no `mapfile`) and read the macOS job's result before merging.

## Installers: update and uninstall (installer fixes after 0.5.0)

- **The installer never destroys bytes it cannot restore, decides everything that can fail before the first
  write, records what it is about to do before doing it, and treats its own manifest as untrusted input.** The
  first audit of this change found five ways to break each of these (a failed first install with no manifest,
  a re-encoded file, a manifest pointing outside the project, a marked block with no copy, a dangling link). Each
  rule now has a place in the code (pre-flight, journal, the original copy, `mh_valid_manifest`) and a scenario.
- **Read files as bytes in PowerShell.** `ReadAllText` decodes, so Windows-1251 text becomes U+FFFD and a BOM
  disappears. Latin-1 (code page 28591) maps every byte to one character and back, so the bash and PowerShell
  installers agree byte for byte.
- **Run text tools in the C locale.** macOS's awk in a UTF-8 locale stops at the first byte that is not valid
  UTF-8 (a Windows-1251 file), half way through an install; GNU awk on Linux does not, so only the macOS CI job
  showed it. `lib.sh` sets `LC_ALL=C`, and a check whose tool fails counts as failed, never as passed.
- **A file can belong to more than one install.** Codex, Copilot, Windsurf, Cline and OpenCode all write
  `<project>/AGENTS.md`; Codex and Cline in the home folder share `~/.agents`. Every "is this still in use?"
  check has to cover every shared resource (skills, the instructions file, folders), not only the first one
  that came to mind. The uninstaller now asks the other manifests about all three.
- **Write through, do not replace.** `mktemp` + `mv` turns a symlink into a regular file and gives it the
  temp file's mode (600). Rewrite the existing file in place (`cat tmp > file`), and skip the write when the
  content is already current, so a second run really changes nothing.
- **Validate before the first write.** An unpaired marker made one installer truncate the file and the other
  append a second block. Parsing the file first and stopping with the line number, before any skill is
  copied, keeps a failed run from leaving half an install.
- **Do not store only absolute paths.** A moved project made the uninstaller "succeed" while finding nothing.
  The manifest now records the folder it was written for (`base=`); older manifests are rebased by reading the
  base back from their own skills path. When a path from a manifest does not exist, that is a signal, not a
  reason to report success.
- **Every flag a user can give once must survive an update.** `--scope design` was stored and never read.
  When the installer writes a setting to the manifest, the next run defaults to it.
- **Removal must be exact, not just "close".** Appending added a blank line the uninstall never took away.
  Keep one copy of the user's file as it was, and when the result matches it apart from trailing newlines,
  put the copy back byte for byte.
- **Two implementations drift unless the tests pin behaviour.** The bash and PowerShell installers had
  different append and marker rules. Each behaviour is now one named scenario in both test files, and the
  shared logic sits in `lib.sh` / `lib.ps1`, side by side.
- **Test the fix against the old code.** Running the new scenarios against the scripts on `main` gave 64
  failures before the fix and none after, which shows the tests catch the bugs they name.
- **On Windows, `Get-Item` describes the link, not the file.** `(Get-Item link).Length` is 0 for a symlink, so
  `install.ps1` took a symlinked, non-empty `AGENTS.md` for an empty one and replaced its content with the routing
  block; the uninstall then left an empty file. Decide on content by reading the file (`ReadAllText`), and keep a
  check right after the install that the person's own lines are still there, not only at the end of the scenario.
- **When CI is the only place a platform runs, make the failing test print its evidence.** Four rounds of guessing
  at write APIs went nowhere; one run that printed the manifest, the resolved link and the intermediate result
  found the real cause at once.
- **A safety hook blocks `rm -rf "$HOME"`** even when HOME points at a temp folder. In ad hoc checks, keep the
  temp folder in its own variable and never remove through `$HOME`.
- **Word splitting hides in lists of paths.** `for m in $shared` worked until a project path had a space; then it
  read `My` and `Project` as two manifests. Keep lists of paths one per line and read them with `while IFS= read -r`.
  No shellcheck was available; every unquoted `for x in $var` in `install/` was reviewed by hand.
- **Write the journal entry at the moment the state changes.** Listing every skill before copying any meant an
  interrupted run claimed folders it never reached. Each entry now goes in just before its copy, after your folder
  is set aside.
- **Random sequences find what scenarios miss.** A seeded fuzz of install, update and uninstall over three agents
  found two agents sharing a backup folder when installed in the same second, and half-deleted skill folders after
  a kill: neither was in any hand-written scenario. Keep the seed in the failure message so it can be re-run.
- **Kill the process group, not the shell.** `kill -9` on the script's PID left its `cp` running into the next step;
  run the target in its own process group (`set -m`) and kill the group, as closing a terminal does.
- **A pull request that conflicts with main gets no CI run at all, so "no red checks" is not green.** Before calling a
  head green, list its check runs and require a completed, successful run of every job on that exact head SHA.
- **Two implementations agree only where a test drives both.** The Node installer reuses the shell suites through a
  thin adapter (`install/test/node/`) and the sequence test mixes all three installers on one folder; a rule that
  differs shows up as a folder that does not end as it began.
- **A package is not the repository.** npm never packs a `.gitignore`, so a skill copied from the package and from a
  clone differ by one file and by fingerprint; the package records the repository's fingerprints
  (`install/node/fingerprints.json`) and CI runs the sequence test with the packed tarball, not only the checkout.
