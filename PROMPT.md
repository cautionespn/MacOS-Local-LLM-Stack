<!--
  Generated from 10-macos-spec.md in the maintainer's private meta repository
  (Local-LLM-Stack-Meta) by tools/export_prompt.py. Do not edit here:
  change the spec there and export again.
-->

> **About this file.** This is the complete specification MacOS-Local-LLM-Stack is built
> from: give it to Claude with an empty folder to rebuild the repository,
> or with this repository to change it. It names some companion documents
> (`01-shared-core.md`, `40-ci-and-testing.md`, `50-release-runbook.md`,
> `60-lessons-learned.md`, `80-backlog.md`). Those live in the maintainer's
> private meta repository. The rules they share with this spec are copied
> in below; the rest are the maintainer's working notes.

# 10 — Rebuild spec: MacOS-Local-LLM-Stack (`llmstack-macos.sh` v3.11.2)

**Use this prompt to rebuild the repository from an empty folder, or to change it.**
- Give the whole file to Claude with the instruction: *"Build (or update) the repository described here. Follow it exactly; where it is silent, ask."*
- It is self-contained. The `SHARED` blocks are kept identical to `01-shared-core.md`.
- Pair it with `50-release-runbook.md` to ship, and with `60-lessons-learned.md` to avoid repeating mistakes.

| | |
|---|---|
| Repository | `cautionespn/MacOS-Local-LLM-Stack` (public, GPL v3) |
| Current version | 3.11.2 (2026-12-14), tag `3.11.2` |
| Catalogue generation | 3.4.0 |
| Verified on | deepthought, an M4 Pro with 64 GB (real install, sync, outdated-build check); CI on Ubuntu with simulated hardware; a conditional macOS-runner job |

---

## 1. Objective

The deliverables are:
- a single, shareable shell script that provisions a private, self-hosted LLM stack on macOS;
- a GitHub-style `README.md` documenting it;
- GitHub Actions workflows that lint and test the script and attach it to releases.

## 2. Target environment

- macOS on Apple Silicon (arm64) only. Refuse anything else in preflight, with a clear message.
- zsh is the user shell.
- The script runs under macOS's own `/bin/bash`, which is 3.2. Keep it 3.2-compatible and never require Homebrew bash: no `declare -A`, `mapfile`/`readarray`, `${var,,}`/`${var^^}`, namerefs, `&>>`, `|&` or `coproc`. Indexed arrays, `[[ =~ ]]` and `local` are fine; keep arrays non-empty or guard them, because 3.2 treats an empty array as unset under `set -u`. CI covers this only partly: `test-macos` runs `--recommend` and `--status` under 3.2, on pushes to main and manual runs only, outside the `CI Pass` gate; install, uninstall and refresh run under 3.2 only on real Macs. (An external review on 2026-10-19 claimed bash 4 was needed; it was wrong.)
- Assume a fresh OS install with no console login: the machine is administered over SSH.
- Make no assumption about user name or home path. Use `$HOME` and `id -un`, never `whoami`, which is deprecated.
- Nothing specific to the author's network. Anything site-specific is a flag or a config value.

## 3. Deliverables

1. **`llmstack-macos.sh`:** one file, executable, with no companion scripts.
2. **`README.md`:** follows GitHub conventions: a contents list, tables, and fenced blocks with language hints.
3. **`.github/workflows/ci.yml`:** see §14.
4. **`.shellcheckrc`:** the only lint configuration. It disables nothing globally and sets `external-sources=true`. It documents the two inline suppressions: `SC2016` on `STATUS_BODY` and the `brew shellenv` line, and `source=/dev/null` on the config file.
5. **The model catalogue:** generated on first run if absent and never overwritten afterwards.
6. **`.github/workflows/release-asset.yml`:**
   - On `release: published`, and on `workflow_dispatch` with a tag input, it attaches `llmstack-macos.sh` to the release.
   - It refuses if the tag (minus a leading `v`) differs from `SCRIPT_VERSION`.
   - It checks out the tag, runs the version check, runs `bash -n`, then runs `gh release upload <tag> llmstack-macos.sh --clobber`.
   - The tag goes through `env:`, never interpolated into the script.
   - The README's Quick start downloads `releases/latest/download/llmstack-macos.sh`.
7. **`LICENSE`:** GNU GPL v3. The script header and the README say so and point at it.
8. **`PROMPT.md`:** this file, exported with `tools/export_prompt.py` from the meta repo. That tool puts a short preamble in front, saying the files it names (`01-shared-core.md` and the 40–80 documents) live in the maintainer's private meta repo. Never edit `PROMPT.md` by hand; change this spec and export again.

## 4. Stack

| Component | Purpose | How it runs |
|---|---|---|
| Ollama | inference | Homebrew; system LaunchDaemon `com.local.ollama` |
| Open WebUI | web front-end | pip into a Python 3.11 venv (`~/openwebui-venv`); system LaunchDaemon `com.local.openwebui` |
| SearXNG | private web search | Colima + Docker container, or a remote instance (`--searxng-url`) |
| Draw Things | image and video generation (optional) | Mac App Store via `mas`, app id 6444050820; skip with `--no-drawthings` |

Install Homebrew, `python@3.11` and a container runtime only as needed. Prefer pip and a venv over containers for Open WebUI.

## 5. Service management

**System LaunchDaemons.**
- Ollama and Open WebUI are **system LaunchDaemons** in the `system` domain, at `/Library/LaunchDaemons/com.local.{ollama,openwebui}.plist`. They start at boot with no login session.
- Both privilege-drop to the invoking user via `UserName`. They never run as root.
- **Auto-login is never required, suggested or enabled.**
- Validate every generated plist with `plutil -lint` before loading, and fail loudly if one is malformed.
- Set `HOME` explicitly in each daemon's environment.
- After writing each plist, set its owner to `root:wheel` and its mode to `0644` explicitly. `sudo tee` does not guarantee ownership.

**`WEBUI_SECRET_KEY`.**
- It goes in the Open WebUI plist's `EnvironmentVariables`, so it is world-readable (0644).
- Document this trade-off in `--help` and in the README's Security section. It is fine on a single-user Mac. On a multi-user machine, suggest alternatives.
- Generate it as hex with `secrets.token_hex(16)`. Base64 `+` and `=` are silently dropped from plist environments.
- Persist it to `~/.config/llmstack/openwebui-secret` (0600) and reuse it on every run.

**Container runtime limits.**
- macOS container runtimes need a GUI login: Docker Desktop cannot be launched over SSH, and Colima is per-user. So use Colima, never Docker Desktop.
- A local SearXNG does **not** survive a reboot without a console login. Say so plainly in `--help`, the README and `llmstatus`.
- `--searxng-url` delegates search to a Linux host, where Docker is a real systemd service, and installs no runtime.

## 6. Modes and CLI

**Modes:**
- `--install` (default)
- `--update` (alias `--upgrade`)
- `--status`
- `--recommend`
- `--sync-models`
- `--uninstall`
- `--version`
- `--check-models`
- `--refresh-catalog`
- `--refresh-catalog-apply`
- `--adopt TAG` (repeatable, or comma-separated)
- `--adopt-fitting`
- `--help` (also `-h`)

**Options:**
- `--searxng-url URL`
- `--searxng-port PORT` (default 8888)
- `--webui-port PORT` (default 8080)
- `--model TAG`
- `--no-model`
- `--no-drawthings`
- `--discover` (refresh modes only)
- `--accept-new` (refresh modes only)

**Mode rules.**
- **`--help`** is comprehensive: synopsis, every mode and option, components, file layout, ports, startup behaviour *and its limits*, the security note, requirements, post-install steps, exit status and examples.
- **`--version`** prints `llmstack-macos.sh v3.11.2` and exits 0.
- **`--recommend` and `--status`** are read-only. `--recommend` ends by pointing at `--sync-models`, and notes a catalogue whose generation predates the built-in one.
- **`--uninstall`** confirms **each artifact separately**:
  - Every prompt defaults to no, and bare Enter skips.
  - Destroying user data needs two confirmations.
  - It never removes shared dependencies (Homebrew, Python, `mas`), and the summary says so.
- **`--update`:**
  1. Load the config.
  2. Copy `DATA_DIR` with `cp -R` to `~/.open-webui.backup-YYYYMMDD-HHMMSS`, aborting if the copy fails.
  3. Boot out both daemons and wait 2 s.
  4. `brew upgrade ollama`. If it fails, treat it as non-fatal.
  5. `pip install --upgrade open-webui` in the venv. On failure, warn that the data is safe and carry on.
  6. Local mode with Colima running: `docker pull`, `docker rm -f searxng`, then start the container again. Remote mode: say to update it on that host.
  7. Bootstrap both daemons, whatever happened above.
  8. Wait up to 60 s for both the Ollama API and Open WebUI.
  9. Print `UPDATE COMPLETE` and the backup path. Report the catalogue age and run `--check-models`.
  10. Print the daily pick, adding `ollama pull <tag>` if it isn't installed, then the `llmstatus` hint.
- **Settings precedence.** The install loads `~/.config/llmstack/config` first; options given on the command line then override it. Parse options into `CLI_*` variables (`CLI_SEARXNG_URL`, `CLI_SEARXNG_PORT`, `CLI_WEBUI_PORT`) and apply them in `resolve_settings` after `load_config`, in this order:
  1. `--webui-port` sets `WEBUI_PORT`.
  2. `--searxng-port` sets `SEARXNG_HOST_PORT`, sets `SEARXNG_MODE=local` and `SEARXNG_URL=http://127.0.0.1:<port>`. This is how a remote install returns to local search.
  3. `--searxng-url` sets `SEARXNG_URL` (trailing `/` removed) and `SEARXNG_MODE=remote`, so it wins over `--searxng-port`.
  4. Validate `WEBUI_PORT`, and `SEARXNG_HOST_PORT` in local mode, wherever they came from. A port from the config that is not 1–65535 stops with `Invalid port ... (WEBUI_PORT in ~/.config/llmstack/config)`; options were already checked when parsed.
  The install calls `resolve_settings`, so a plain re-run keeps a remote SearXNG, a non-default port and `WEBUI_BIND`. Status, update and uninstall only `load_config`: they act on what is installed, and these options do not apply to them.
- **Ports.** Validate every port as an integer from 1 to 65535 before installing anything; reject anything else with a clear error. Before installing, check whether `--webui-port`, and `--searxng-port` in local mode, are in use. Warn with the holder's process name and PID from `lsof`. Don't abort.

<!-- SHARED:sync -->
### `--sync-models` (shared contract)

This mode brings installed models in line with the current picks. **The safety property is order: every chosen pull must succeed before anything is removed.** Every change needs a yes, every prompt defaults to no, and bare Enter means no.

1. **Daemon check.** `ollama list` must succeed. Otherwise say "Cannot reach Ollama. Start the stack (llmstart), then re-run. Nothing was changed." and exit 1.
2. **Catalogue lineage.** If the `Catalogue-Generation` marker is missing or older than the built-in generation:
   - Explain that newer models will not appear until the catalogue is replaced.
   - Say that a backup is kept and hand-added rows can be copied back.
   - Say that adding the current marker line stops the offer.
   - Then ask "Back up your catalogue and replace it with the built-in one?"
3. **Picks.** Compute every role's pick and collapse them to one line per unique tag, listing every role it serves. Treat a tag with no `:` as `:latest` everywhere. Show each pick as:

   ```
     <tag padded 30> <size> GB  <arch>  <state>  <roles>
   ```

   The state is one of:
   - `not installed`
   - `current`: the `ollama list` ID matches what the registry serves for the tag, asked with `Accept: application/vnd.ollama.manifest.list.v2+json, application/vnd.docker.distribution.manifest.v2+json`:
     - a **single manifest**: the ID equals the first 12 hex characters of its SHA-256;
     - a **manifest list** (a body with a `"manifests"` array and the media type `application/vnd.ollama.manifest.list.v2+json`, one entry per build, such as GGUF for llama.cpp and MLX safetensors): the ID equals the first 12 hex characters of **any** entry's digest. Ollama pulls one entry of its own choosing (MLX on deepthought with Ollama 0.40.22) and its ID is that entry's digest, so any entry is a current build of the tag.
   - `outdated`: no match.
   - `unchecked`: the registry was unreachable, the manifest could not be fetched, or a list had no entry digests.

   Before macOS 3.11.2 and Ubuntu and Windows 1.5.2 the check asked for the Docker manifest only. For a tag the registry also serves as a list, that is the GGUF entry, so an MLX pull was always `outdated` and its update downloaded nothing (deepthought, LLM-019 to LLM-021, 2026-12-14: Ollama 0.40.22 pulled `qwen4:35b-a3b` as MLX, ID `8669a5d169d3`, the list's second entry). Registry probes and the refresh's alias IDs still ask for the Docker manifest only.

   If no role has a pick, warn "Nothing in the catalogue fits this machine, so there is nothing to sync." and exit 0, before any registry check.

   Otherwise check reachability once. If the registry is unreachable, print "(Registry unreachable: installed picks were not checked for newer builds.)" and carry on.

   Then print the **pending suggestions** report (registry block), which also follows the "Nothing in the catalogue fits" warning.
4. **Choose.** Go through the picks in order:
   - For each `not installed` pick: "Pull <tag> (about <size> GB) for: <roles>?"
   - For each `outdated` pick: "Update <tag> for: <roles>? Your build is older than the registry's (download up to <size> GB)."
5. **Removal candidates** are installed models that are no current pick. Declining a pick's pull never makes it a removal candidate. If nothing is chosen and there are no candidates, say "Nothing to do: ..." and exit 0.
6. **Disk check.** Updates count at full size. If free disk is less than the chosen sizes plus 10 GB:
   - Warn, and say "Nothing was changed. To free space first, run --sync-models again, decline every pull, and answer yes to the removals you want."
   - Exit 1.
7. **Pull** everything chosen. On Ctrl-C during a pull or a resume pause, say "Pull interrupted. Nothing was removed. Re-run to resume the download." and stop: bash traps `INT`; PowerShell, where a stop skips `catch` but runs `finally`, prints it from a `finally` guarded by "not done and no ordinary error", around the whole resume loop. If any pull fails, list the failures, say "no models were removed", and exit 1.

   **Resume a cut-off pull.** When a pull fails, probe its tag's manifest once with the registry check. Only a 200 means the download was cut off; then pull the tag again automatically, measuring how much Ollama has saved between attempts. Any other answer stops resuming that tag at once.
   - **Saved progress** is read from the `blobs` folder of the platform's model store; each spec names the store and how it is read. It is the sizes of finished blob files (read so that the user's environment can't rescale them: GNU `ls` obeys `BLOCK_SIZE` and `LS_BLOCK_SIZE`) (`sha256-` and 64 hex digits, no suffix) plus the `Completed` values in Ollama's part files (`sha256-<64 hex>-partial-<n>`, one JSON object each). Ollama discards the bytes of a reset connection and saves a part's progress only when its connection ends cleanly or the pull stops, so this is exactly what the next attempt keeps. It is Ollama's internal format, not an API (checked against `server/download.go` on main, 2026-10-19). If the folder is missing or can't be read, or a part file has no `Completed` number, progress is **unknown**.
   - Measure before the first attempt and after each failed one, then print one line and pause before the next attempt. Amounts are `<x.x> GB` (10^9 bytes), or `<n> MB` under 1 GB:
     - progress grew: "Attempt <n> was cut off; <amount> more is saved. Resuming in <pause> s (Ctrl-C stops)."
     - no growth: "Attempt <n> was cut off and saved nothing new (<k> of 3 in a row). Resuming in <pause> s (Ctrl-C stops)." On the third such attempt in a row, print "No progress in 3 attempts in a row; giving up on <tag> for now." instead, and stop. Growth resets the count.
     - unknown (before or after the attempt): "Attempt <n> of 10 was cut off (saved progress can't be read here). Resuming in <pause> s (Ctrl-C stops)." On the tenth attempt or later (attempts are counted from the first, known progress included), print "Giving up on <tag> for now after <n> attempts." instead, and stop.
   - A tag that stops resuming is a failed pull. There is no cap while progress grows; the download's size bounds it.
   - Constants: `RESUME_STALL_LIMIT=3`, `RESUME_BLIND_LIMIT=10`, `RESUME_PAUSE_S=10` (PowerShell: `$Script:ResumeStallLimit`, `$Script:ResumeBlindLimit`, `$Script:ResumePauseS`). Test hook: `LLMSTACK_RESUME_PAUSE=<seconds>` replaces the pause when it is all digits, with nothing else (not even a trailing newline); anything else is ignored. It is not in the help.

   **Say why each pull failed.** Ollama's own error does not tell a missing tag from a dropped connection, so probe each failed tag's manifest once with the registry check (the same endpoint and timeout) and print it with a reason:
   - 200: `download failed (the tag is in the registry)`
   - 404: `tag not found in the registry`
   - anything else: `registry unreachable`

   Then print one hint for each reason that occurred, in that order:
   - "The registry has the tag, so the download itself was cut off. A VPN, proxy or security software between this machine and the registry may be resetting long downloads. Downloaded parts are kept, so re-running resumes them."
   - "Check the tag at https://ollama.com/library."
   - "The registry did not answer. Check this machine's network, then re-run."

   Never suggest checking the tag when the registry served it (MBP5800, 2026-10-05: Zscaler reset every blob download while the manifests loaded, and the old message blamed the tags).
8. **Remove**, one model at a time:
   - Show the model's name and size.
   - If `ollama show` lists an `embedding` capability, warn that Open WebUI may use it for document search.
   - Ask "Remove <model>?"
9. **Summary.** Print a `SYNC COMPLETE` banner, then the Pulled, Updated, Removed and "Kept, not a current pick" lists, each showing `(none)` when empty. If anything was removed, add a reminder to choose a new default model in Open WebUI.

When stdin is a list of answers, as in tests, loops that prompt must not consume that list. In bash, iterate over fd 3.
<!-- /SHARED:sync -->

**Resuming on macOS.** The store is `~/.ollama/models` (`OLLAMA_MODELS_DIR`, the daemon's `OLLAMA_MODELS`). The daemon runs as the stack owner, who also runs `--sync-models`, so the `blobs` folder is read directly.
- `_saved_bytes` prints the byte total, or nothing when progress is unknown. Finished sizes come from column 5 of `env -u BLOCK_SIZE -u LS_BLOCK_SIZE ls -ln`; part files are concatenated and their `"Completed":<n>` values summed with awk. If the number of part files differs from the number of `Completed` values, progress is unknown.
- `_pull_resuming <tag>` runs the attempts and returns 0 or 1. `sync_models` calls it instead of a bare `ollama pull`. The pause is `sleep`, inside the `INT` trap.
- `_human_bytes <n>` formats an amount as the contract says.

<!-- SHARED:registry -->
### Registry checks and catalogue maintenance (shared contract)

**Endpoint.** `https://registry.ollama.ai/v2/library/<name>/manifests/<tag>`, with header `Accept: application/vnd.docker.distribution.manifest.v2+json`.
- 200 means live and 404 means dead; no auth is needed.
- Any other status, a timeout or a network error means **unknown**.

**Fail-soft, always.**
- An unknown never changes the catalogue.
- Every call has a timeout of 8–15 s.
- Reachability is checked once up front by probing `llama3.3:70b`. **Any 200 or 404 counts as reachable**, so the check survives that tag being retired. If the registry is unreachable, the mode reports that and exits 0 with nothing written.
- CI depends on this.

**`--check-models`.**
- Probes every tag and prints a LIVE/DEAD/???? line for each, then a summary.
- **Only if at least one VERIFIED value changes** (200 sets `yes`, 404 sets `no`), it takes a timestamped backup (`models.catalog.backup-YYYYMMDD-HHMMSS`) and rewrites the file.
- Otherwise, if any tag is dead, it points at `--refresh-catalog`.

**`--refresh-catalog`.** Writes `models.catalog.proposed` beside the live file and never touches the live file.
- Walk the live file **in order**. Comments and blank lines pass through untouched, so headings keep their rows.
- A live row is rewritten with `VERIFIED=yes`. MIN_RAM, ARCH, ROLE and NOTES are preserved verbatim; they are human judgment.
- A dead row is commented out **in place**: `# DEAD (404 at registry, review/remove): <row with VERIFIED=no>`.
- An unknown row passes through unchanged.
- **Candidates come from the tags each family actually publishes.** The registry has no tag-list endpoint (`/v2/library/<name>/tags/list` returns 404; checked on deepthought, 2026-11-28, LLM-017), so the source is the family's tags page, `https://ollama.com/library/<family>/tags` (timeout 15 s). Collect every `href="/library/<family>:<tag>"` on it.
  - The page is HTML, so it is fail-soft. For a catalogue family whose page can't be fetched or lists no tag at all, fall back to probing `<family>:<size>` and `<family>:<size>-instruct` for the sizes 1.5b 3b 4b 7b 8b 9b 11b 12b 14b 22b 27b 30b 32b 34b 70b 72b. A page that loads but whose tags are all removed by the filter below (only `latest`, say) simply has nothing new: no fallback.
  - Print one progress line per family: `  [<i>/<n>] <family>: <k> new candidate(s)`. After a fallback the line continues `. Tags page unavailable for <family>; probed common sizes instead.`; a discovered family whose page can't be read prints `  [<i>/<n>] <family>: tags page unavailable`.
- **One candidate per model, not one per build.** From a page's tags:
  1. Drop `latest`.
  2. Drop every **hosted** tag: one with a `-`-separated token `cloud` (`cloud`, `27b-cloud`, `1017-cloud`). It runs on ollama.com, not on this machine, and its 0.1 GB manifest "fits" any machine (deepthought, 2026-12-14).
  3. Drop every tag with a **build token**. Split the tag on `-`; a build token matches, case-insensitively, `q[0-9].*`, `iq[0-9].*`, `int[0-9].*`, `f16`, `f32`, `fp8`, `fp16`, `fp32`, `bf16`, `nvfp4`, `mxfp8`, `qat`, `mlx.*`, `mtp.*` or `dflash.*`. So `27b-coding-mtp-q4_K_M`, `35b-a3b-mlx-bf16`, `125b-mlx`, `35b-a3b-int8`, `26b-a5b-iq4_NL`, `40b-a2b-qat-int4` and `12b-it-qat` are dropped, and `35b-a3b-coding` is kept. Before macOS 3.10.0 and Ubuntu and Windows 1.4.0, `int*`, `iq*`, `f16`/`f32`/`fp8`/`fp32` and `qat` were not build tokens, so `qwen3.5:35b-a3b-int8` (37.8 GB) became a live row and outranked `qwen3.6:35b-a3b` (23 GB) on size alone (deepthought, 2026-12-14).
  4. If nothing survives step 3, keep instead the tags whose only build token is a final `q4_K_M` (`qwen3.8-flash-next` publishes only builds such as `125b-a6b-q4_K_M`, 2026-11-28).
  5. Probe each survivor's manifest, longest tag first; only a 200 counts. Skip a tag already in the catalogue or already suggested, and skip a tag whose manifest ID (the first 12 hex characters of the SHA-256 of the manifest served for the Docker media type only) equals that of a catalogue tag or `# REVIEW:` suggestion of the same family, or of a candidate already kept: it is an alias (`qwen3.6:35b` serves the same model as `qwen3.6:35b-a3b`). Longest-first keeps the more explicit name. Pending suggestions must seed the IDs, or the alias of a suggestion still waiting for review is suggested on the next refresh (independent review, 2026-11-28).
  6. Skip a tag that is **another build** of a model already present. Its **model key** is the part after the colon, split on `-`, with build tokens and the tokens `it` and `instruct` removed (case-insensitive), the rest joined by `-`. A candidate is skipped when its model key equals that of a **different** tag that is a catalogue tag or `# REVIEW:` suggestion of the same family, or a candidate already kept: `gemma4:26b-a4b` beside the catalogue's `gemma4:26b-a4b-it-qat`, `qwen3.6:27b` beside a suggested `qwen3.6:27b-instruct`. Different manifests are not enough to make two builds two models. When several seeded tags share a key, the first in catalogue order (catalogue rows, then pending suggestions, then kept candidates) holds it, so two pending builds of one model can't block each other. Every pending suggestion seeds the keys, including those re-vetted under `--accept-new` (only the alias IDs leave those out), so a pending `27b` is accepted and a longer `27b-instruct` on the same page is skipped, not the reverse (independent review, 2026-12-14).
  - Families are always read from the live catalogue file: a family whose rows were all rejected or are dead is still scanned, so its models can come back (independent review, 2026-12-14). Tags, alias IDs and model keys come from the re-vetted proposal.
  - A `# REVIEW:` line is matched by its trimmed tag everywhere (suggested-before checks, `--adopt`, the report), as the catalogue allows padded fields.
- **`--discover`** also reads `https://ollama.com/library?sort=newest` (timeout 15 s) and takes the first `DISCOVER_NEWEST=60` distinct family names (`$Script:DiscoverNewest` on Windows) not already in the catalogue. Each is handled exactly like a catalogue family, except that a family whose tags page fails yields nothing (no size fallback: it would cost about 30 probes per family). A family does **not** need a `:latest` tag; requiring one hid `qwen3.8-flash-next` (LLM-016). The scrape is fragile HTML, so it is wholly optional and fail-soft: if the index can't be fetched, say "Could not fetch the library index; skipping discovery." and carry on.
- **Every field of a candidate is filled in by the program** (Chris, 2026-11-28: suggestions must not need hand-editing):
  - **SIZE** is the sum of the `size` fields of the manifest's config and layers, in GB (10^9 bytes), rounded **up** to one decimal place (22,621,314,381 bytes → `22.7`). If it can't be read, `REVIEW`.
  - **MIN_RAM** is the smallest machine class in `4 8 16 24 32 48 64 96 128 192 256 512` (GB) with SIZE ≤ 72% of the class (`MIN_RAM_FIT_PCT=72`; `$Script:MinRamFitPct` on Windows). This reproduces every built-in row (2.2→4, 3.4→8, 6.6 and 7.6→16, 15 and 16→24, 18 and 23→32), and CI checks that it still does. Above 512 GB, or with SIZE `REVIEW`, it is `REVIEW`.
  - **ARCH** is `moe` when a `-`-separated token of the tag matches `a<digits>b` (`35b-a3b`, `26b-a4b-it-qat`) or when the `arch` shown on the tag's page, `https://ollama.com/library/<family>:<tag>`, contains `moe` (`qwen35moe`). Otherwise `dense`. The page's `arch` names some MoE models without "moe" (`gemma4`, `gpt-oss`, `qwen4exp`, checked 2026-11-28), so such a model counts as dense: the stricter choice, since the dense speed gate then applies. The page is read only when the tag has no `a<digits>b` token. Parse the `arch` value as the text of the span that follows `<span class="hidden sm:block">arch</span>`, allowing whitespace and line breaks between and inside the spans, and trim it: a line break must never reach NOTES (independent review, 2026-11-28).
  - **ROLE** comes from the family page, `https://ollama.com/library/<family>`, whose capability badges are spans with class `bg-indigo-50` reading `vision`, `tools`, `thinking`, `audio` or `embedding` (checked 2026-11-28):
    - a family with the `embedding` capability yields **no** candidates;
    - a **coding model** gets one row, role `coding`. It is one whose family or tag contains `coder`, `coding` or `devstral`, or has a token (splitting on `-`, `:` and `.`) that begins with `code`: `qwen3-coder`, `starcoder2`, `codestral`, `codellama`, `north-mini-code-1.0`, `qwen3.6:27b-coding`. Before macOS 3.10.0 and Ubuntu and Windows 1.4.0 only `coder`, `codestral` and `devstral` counted, so `qwen3.6:27b-coding` became daily, vision and reasoning rows (deepthought, 2026-12-14);
    - any other gets a `daily` row, plus a `vision` row when the family lists `vision` and a `reasoning` row when it lists `thinking`, in that order;
    - if the family page can't be read, the candidate gets a `daily` row only and NOTES say `capabilities unknown`; with `--accept-new` such a family's candidates stay comments, because their roles may be incomplete.
  - **NOTES** is `Auto-added <YYYY-MM-DD> by --refresh-catalog (arch <page arch, trimmed, or "from tag" or "unknown">; <capabilities, comma-separated, or "no capabilities listed" when the page lists none, or "capabilities unknown" when it can't be read>). Edit freely.`
  - VERIFIED is `yes`.
- One row per role, so one candidate can give up to three lines.
- **Without `--accept-new`**, each row is appended **only as a comment**: `# REVIEW: <MIN_RAM>|<tag>|<SIZE>|<ARCH>|<ROLE>|yes|<NOTES>`.
  - The first one is preceded by `# --- Suggested by --refresh-catalog: run --adopt <tag>, or delete '# REVIEW: ' to adopt a row ---`. No second `# --- Suggested by --refresh-catalog` header is ever added (an older header, of any wording, counts).
  - A tag already present in a `# REVIEW: <anything>|<tag>|` line (the old all-REVIEW form included) is not suggested again.
- **With `--accept-new`** (refresh modes only; `-AcceptNew` on Windows), candidates from the catalogue's **own families** become **live rows**, appended under `# --- Added by --accept-new on <YYYY-MM-DD>: generated rows, edit freely ---`. Candidates found by `--discover` are still only `# REVIEW:` comments: an unfamiliar family must not become a pick unseen.
  - Pending `# REVIEW:` tags of the catalogue's own families are vetted again (not skipped as "already suggested"), and when one is accepted every `# REVIEW:` line for its tag is removed. A pending tag that is not accepted (gone from the page, no longer live, SIZE or MIN_RAM `REVIEW`) keeps its existing comment and gets **no** new one, so comments never pile up.
  - Pending tags of the family that are not on this run's candidate list still seed the alias IDs, so the alias of a pending tag that has dropped off the page is not accepted beside it.
  - A candidate whose SIZE or MIN_RAM is `REVIEW` is never made live; it stays a `# REVIEW:` comment.
  - Picks stay "the largest that fits", so an accepted model can become a pick. That is the point of the switch, and why `--refresh-catalog-apply` still shows the diff and asks once, defaulting to no.
- **Generated rows are re-vetted on every refresh** (with or without `--accept-new`). A live row whose NOTES still read as generated — they begin `Auto-added ` and end `Edit freely.` — is the program's, not a person's, so the current candidate rules apply to it again. It needs no network. Walking the file in order, such a row is commented out in place as `# REJECTED (<reason>): <row as read>` when:
  - its tag is hosted: reason `hosted on ollama.com, not local`;
  - its tag has a build token, other than a lone final `q4_K_M` (the form step 4 keeps for a family that publishes only builds): reason `a build, not a separate model`;
  - its model key equals that of a kept live row of the same family with a different tag — any row a person wrote (wherever it is in the file), or a generated row earlier in the file that was not rejected: reason `another build of <that tag>`;
  - it is a coding model and its ROLE is not `coding`, or it is not a coding model and its ROLE is `coding`: reason `role <ROLE> does not fit this model`.

  A rejected row is not probed. A row whose NOTES a person has changed is never re-vetted: it is human judgment. A tag with no row left live counts as **absent** for this run's candidates, so a model the rules still allow comes back correctly in the same run (`qwen3.6:27b-coding` returns as one `coding` row: live with `--accept-new`, else a `# REVIEW:` comment). Before macOS 3.10.0 and Ubuntu and Windows 1.4.0 nothing re-checked generated rows, so the 3.9.0 rules' mistakes stayed live (deepthought, 2026-12-14).
- **Pending suggestions are re-vetted the same way.** A `# REVIEW:` line is dropped from the proposal when its tag is hosted, has a build token (the same lone-`q4_K_M` exception), already has a live row (so a tag half-adopted by hand is not counted forever), or has the model key of a live row of its family with a different tag, or when its ROLE is not `REVIEW` and does not fit the coding rule. A tag whose lines are all dropped counts as absent, so it is suggested again, correctly, if the rules still allow it. These lines are generated comments, so nothing a person wrote is lost.
- The proposal's summary line reads `Summary: <live> live, <dead> dead, <s> new suggestion(s) added as "# REVIEW:" comments, <a> new live row(s), <r> generated row(s) rejected, <p> suggestion line(s) dropped.`
- The proposal leaves `Last-Updated` alone.
- Field trimming must not mangle apostrophes. In bash that means parameter expansion, never `xargs`.

**`--refresh-catalog-apply`.**
- Builds a proposal **in this run**. A leftover `.proposed` file from an earlier run is never applied, notably when the registry is now unreachable.
- **When the proposal is identical to the live file** (compared line by line with carriage returns removed, so a missing final newline or CRLF line endings don't count as a change), it prints `No changes: the proposal matches your catalogue.` and asks `Mark the catalogue as reviewed today (sets Last-Updated)?`, defaulting to no. On yes it backs up and sets `Last-Updated` to today, nothing else. Either way it deletes the proposal. Before macOS 3.10.0 and Ubuntu and Windows 1.4.0 it showed an empty diff, asked to replace the file with itself, and stamped the date as if rows had been reviewed (deepthought, 2026-12-14).
- **Setting `Last-Updated`** (here, on any confirmed apply, and on `--adopt` and `--adopt-fitting`) replaces the `# Last-Updated:` line, or adds `# Last-Updated: <today>` as the first line when the file has none, so the success message is always true.
- Otherwise it shows the diff and asks, defaulting to no.
- On yes: backs up, replaces the live file, sets `Last-Updated` to today, and deletes the proposal.

**`--adopt <tag>`** (`-Adopt <tag>` on Windows) makes pending suggestions live, by name. It is how a `--discover` find becomes a pick: a person names it, so no unfamiliar family becomes a pick unseen.
- It is a mode of its own. It takes one or more tags, by repeating the option or separating tags with commas (on Windows, a string array). `--discover` and `--accept-new` do not apply to it. A value that leaves no tag (`,`, a blank) stops with `--adopt needs a tag` and exit 1.
- On Windows, it checks that it can write the catalogue (Administrator) before showing the diff or asking.
- Every `# REVIEW:` line of each named tag is taken. A tag is refused, with its reason, when:
  - it has no `# REVIEW:` line: `not a pending suggestion`;
  - it already has a live row: `already in the catalogue`;
  - any of its lines has MIN_RAM, SIZE, ARCH or ROLE `REVIEW`: `has unfilled fields; run --refresh-catalog first, or edit the row by hand`;
  - it is hosted, or has a build token (the same lone-`q4_K_M` exception): the re-vetting reason.

  If any tag is refused, it prints every refusal, changes nothing, and exits 1, so a typo can't half-apply a list.
- It needs no network: the suggestion was vetted when it was made, and `--check-models` or a refresh re-checks it later.
- The new catalogue removes the tags' `# REVIEW:` lines and appends their rows as live rows, unchanged and in the order they appeared, under `# --- Adopted by --adopt on <YYYY-MM-DD> ---`. NOTES stay as generated, so later refreshes re-vet these rows like any other generated row.
- It shows the diff and asks `Adopt <n> model(s) into the live catalogue?`, defaulting to no. On yes it backs up, replaces the live file, sets `Last-Updated` to today (a person chose these rows), and prints the **pick changes** (below). On no nothing changes and it exits 0.

**`--adopt-fitting`** (`-AdoptFitting` on Windows) adopts, in one step, every pending suggestion that could be picked on this machine (Chris, 2026-12-14: "is there a way to adopt all at once?"). It is a mode of its own and takes no value. The adopt modes refuse to be combined with any other mode (`--help` and `--version` included), or with each other, stopping with `Choose one mode` and exit 1 before anything else runs, on every platform; an option's value (`--model --status`) is not a mode (the bash scripts otherwise let the last mode win, which here would silently drop a list of named tags).
- It detects the machine as `--recommend` does, then takes every tag in the report's "Would fit" list, which by construction holds only tags `--adopt` would accept.
- When no tag qualifies it prints `No pending suggestion fits this machine; nothing to adopt.` and exits 0, changing nothing.
- Otherwise it prints `These <n> model(s) fit this machine:` and one line per tag, `  <tag> (<size> GB, <arch>, <roles>)`, then writes the catalogue exactly as `--adopt` with those tags would (same header, `# --- Adopted by --adopt-fitting on <YYYY-MM-DD> ---`), shows the diff, asks the same question, and on yes prints the pick changes.
- Adopting by size alone can put an unfamiliar model in place of a curated pick, because each role picks the largest that fits; the pick changes are printed so that is never silent.

**Pick changes.** After a confirmed `--adopt` or `--adopt-fitting`, the script computes each role's pick before and after the change, on this machine, and prints:

```
Picks on this machine:
  daily:     qwen3.6:35b-a3b -> qwen4:35b-a3b
  reasoning: qwen3.8:27b (unchanged)
  ...
Run <script> --sync-models to pull the new picks.
```

Roles are listed in the usual order; a role with no pick shows `(none)`, so `(none) -> <tag>` and `<tag> -> (none)` are possible. The last line is printed only when at least one pick changed; otherwise it prints `No pick changed.`

**Pending suggestions.** `--recommend` (after its picks) and `--sync-models` (after its picks in step 3, or after its "Nothing in the catalogue fits" warning) count the `# REVIEW:` lines in the live catalogue. When there are any, they print:

```
<n> suggested model(s) in the catalogue await review (# REVIEW: lines). They are never picked until reviewed.
  Would fit this machine: <tag> (<size> GB), <tag> (<size> GB)
  To adopt one: run <script> --adopt <tag>, or delete the leading "# REVIEW: " from its rows in <catalogue path>.
  To adopt every one that would fit: run <script> --adopt-fitting.
  <k> of them are from families already in your catalogue: <script> --refresh-catalog-apply --accept-new adopts those.
```

When none of them fits, the lines after the count are replaced by:

```
<n> suggested model(s) in the catalogue await review (# REVIEW: lines). They are never picked until reviewed.
  None of them fits this machine: <reasons>.
  Nothing to do: they stay in the catalogue as comments.
```

- `<n>` counts distinct tags, not lines (one tag can have a line per role).
- "Would fit" lists distinct tags, in catalogue order, with a line whose SIZE and MIN_RAM are numeric, whose ARCH is `moe` or `dense` and ROLE is not `REVIEW` (the fields `--adopt` needs), whose SIZE is within the budget and MIN_RAM at most the system RAM, and, when the ARCH is `dense` and the platform has a dense cap, whose SIZE is within that cap. Those are the gates a pick must pass, so a tag listed there could be picked once adopted. Any tag `--adopt` would refuse is left out too (hosted, a build, already live, or with any unfilled line), so "Would fit" and `--adopt-fitting` always name the same tags (independent review, 2026-12-14). Fields are compared case-sensitively, as written in the catalogue. The line is omitted when none fits.
- The `--adopt-fitting` line is printed only when the "Would fit" line is.
- **When none fits**, the `--adopt <tag>`, `--adopt-fitting` and `<k>` lines are left out, because following any of them would add rows that are never picked here. Before macOS 3.11.1 and Ubuntu and Windows 1.5.1 the report still offered `--adopt`, and the `--adopt-fitting` that followed found nothing (deepthought, 2026-12-14). `<reasons>` gives each pending tag one reason, the first of these that applies, counted and joined by `, ` in this order:
  1. `can't be adopted`: hosted, a build, or already live (the refusals of `--adopt` other than unfilled);
  2. `is not filled in` / `are not filled in`: any of its lines has an unfilled field, as for "Would fit";
  3. `needs more memory` / `need more memory`: its first line's MIN_RAM is above the system RAM;
  4. `is over the model budget` / `are over the model budget`: its first line's SIZE is above the budget;
  5. `is dense and over the dense cap` / `are dense and over the dense cap`: its first line is dense and its SIZE is above the dense cap.

  The singular form follows a count of 1: `None of them fits this machine: 2 need more memory, 1 is dense and over the dense cap.` A tag that passes all five (none can, while "Would fit" is empty) counts as `can't be adopted`. "First line" means in catalogue order.
- `<k>` counts the distinct pending tags whose family has a live row. That line is printed only when `<k>` is above 0. Before macOS 3.10.0 and Ubuntu and Windows 1.4.0 the report offered `--accept-new` for every suggestion, though by design it never adopts a `--discover` find, so following it changed nothing (deepthought, 2026-12-14).
- `<script>` is the script's name as invoked (`$SCRIPT_NAME`; on Windows `.\llmstack-windows.ps1`, with `-Adopt <tag>`, `-AdoptFitting` and `-RefreshCatalogApply -AcceptNew`).
- Nothing is printed when there are no `# REVIEW:` lines. This is the only place these suggestions surface; before it, a confirmed apply added them and nothing said so (deepthought, 2026-11-28, LLM-016).

**`--update`** runs `--check-models` after updating.
<!-- /SHARED:registry -->

### Install flow (in order)

1. **Preflight.** Darwin and arm64 only. Warn if the Xcode Command Line Tools are missing.
2. **Settings,** then **detection and plan.** Call `resolve_settings`. Detect the hardware and print the `DETECTED SYSTEM` banner. It ends with two settings lines before the closing rule:
   - `  Web search:        local SearXNG (Colima) on 127.0.0.1:<port>`, or `  Web search:        remote SearXNG at <url>`
   - `  Open WebUI:        port <port>, bound to <WEBUI_BIND>`
   Then check ports, choose the model and warn on low disk. There is **no go-ahead prompt and no `--yes`**.
   - **Test hook `LLMSTACK_PLAN_ONLY=1`:** after the plan (model choice and catalogue age), print `Plan only (LLMSTACK_PLAN_ONLY=1); nothing was installed.` and exit 0, before `sudo -v`. CI uses it to test settings precedence. It is not in `--help`.
3. `sudo -v` up front, for the system LaunchDaemons.
4. **Homebrew,** installed if missing. Append `eval "$(/opt/homebrew/bin/brew shellenv)"` to `.zshrc` once. Then `brew install ollama` and `python@3.11`.
5. **Local SearXNG only:**
   - Warn if there is no console session (`launchctl print gui/$UID`).
   - `brew install colima docker`, then `brew services start colima`. Wait up to **120 s** (60 × 2 s) for `colima status`.
6. **Open WebUI.** Create the venv at `~/openwebui-venv` with `python3.11 -m venv` and run `pip install open-webui`. Create or reuse the secret file.
7. **SearXNG.** Write the settings file (removing a stray directory first) and start the container (see below). Wait up to **60 s** (30 × 2 s) for its JSON search.
8. **Ollama plist.** Write, lint, own and bootstrap it. Wait up to **30 s** for `/api/version`; failure is a hard error.
9. **Open WebUI plist,** then **Draw Things** (`mas install 6444050820`, unless `--no-drawthings`).
10. **The model.** Pull it, trapping Ctrl-C. A failed pull is non-fatal and points at the library.
11. **Config.** Write `~/.config/llmstack/config`, then the `.zshrc` block (§8).
12. **Verify.** Wait up to **90 s** (45 × 2 s) for Open WebUI, then print `SETUP COMPLETE` with next steps: `exec zsh`, create the admin account, turn on web search.

### Daemon and container details

**`com.local.ollama`:**
- `ProgramArguments`: `/opt/homebrew/bin/ollama serve`.
- `EnvironmentVariables`: `HOME`, `OLLAMA_MODELS=~/.ollama/models`.
- `RunAtLoad` and `KeepAlive` are true; `UserName` is the invoking user.
- Logs: `~/.ollama/ollama.daemon.log` and `ollama.daemon.err.log`.

**`com.local.openwebui`:**
- `ProgramArguments`: `~/openwebui-venv/bin/open-webui serve --host $WEBUI_BIND --port $WEBUI_PORT`.
- `WEBUI_BIND` defaults to **`0.0.0.0`**. It has no flag but is persisted in the config.
- `EnvironmentVariables`: `HOME`, `DATA_DIR`, `WEBUI_SECRET_KEY`.
- `SoftResourceLimits` and `HardResourceLimits` `NumberOfFiles` are 65536.
- `RunAtLoad` and `KeepAlive` are true.
- Logs: `$DATA_DIR/openwebui.log` and `openwebui.err.log`.
- The EXIT trap prints all four log paths.

**SearXNG container:**
- Name **`searxng`**, which the `llm*` functions and uninstall depend on.
- Image **`ghcr.io/searxng/searxng:latest`**. macOS uses ghcr; Ubuntu and Windows use `docker.io`.
- Options:
  - `-p 127.0.0.1:$SEARXNG_HOST_PORT:8080`
  - `--restart unless-stopped`
  - `-e SEARXNG_BASE_URL=http://127.0.0.1:<port>/`
  - **the single file** `~/.searxng/settings.yml` mounted read-only at `/etc/searxng/settings.yml`
- Health check: `wget -qO- http://127.0.0.1:8080/healthz`, interval 30 s, timeout 5 s, 3 retries, start period 20 s.

### Uninstall steps (in order)

Every step is a separate prompt, defaulting to no:
1. "Begin uninstall?"
2. Boot out the daemons, then delete the plists.
3. The SearXNG container, then `~/.searxng`, then Colima: `brew services stop colima`, `colima stop`, `colima delete --force`, `brew uninstall colima docker`.
4. The venv, then the Open WebUI data (two confirmations), then the models.
5. `brew uninstall ollama`.
6. The `.zshrc` block, with a backup, then `~/.config/llmstack`.
7. Optional: Draw Things, then the `~/.open-webui.backup-*` folders.

The summary says Homebrew, `python@3.11` and `mas` were left in place.

## 7. Hardware detection and sizing (macOS)

**Detection.**
- `sysctl -n machdep.cpu.brand_string` gives the chip. Strip any suffix such as ` (Virtual)` before looking it up.
- `hw.ncpu` gives the cores.
- `hw.memsize` gives RAM, in whole GB. If unreadable, as on Linux CI, use 8.
- Free disk comes from `df -g "$HOME"`, falling back to GNU `df -BG` for CI.
- Tier comes from the brand string: `*Ultra*`, `*Max*` or `*Pro*`; `*Apple*` otherwise means Base; anything else is Unknown.

**The budget** is 70% of unified memory.

**Bandwidth** comes from the per-chip table in Appendix A. The dense cap = bandwidth × 0.65 ÷ 8, to one decimal. Where one chip name has two bandwidth bins:
- **M3 Max and M4 Max:** decided by `hw.ncpu`, 16 for the higher bin and 14 for the lower.
- **M5 Max:** decided by GPU core count from `ioreg` (`"gpu-core-count" = 40` or `32`). Without it, 48 GB of RAM or more means the higher bin.
- **M6:** 16 GB or less means the lower bin.
- **Unrecognised Apple chips:** use the newest known generation's figure for their tier: Ultra 1200, Max 460, Pro 307, Base 153.
- **Non-Apple hosts (CI):** no bandwidth, so no dense cap; sized by memory alone.

`--recommend` prints the chip, tier, memory, bandwidth, a one-line note for the tier, the dense cap, free disk, the picks, the pending-suggestions report (registry block) and the catalogue age. The low-disk warning (free space under the model plus 10 GB) appears only in the install, not in `--recommend`.

<!-- SHARED:catalogue -->
### Model catalogue (shared contract, generation 3.4.0)

**Format.** One plain-text file. Pipe-delimited and hand-editable:
- `#` starts a comment.
- Blank lines are ignored.
- CRLF line endings are accepted on read.
- Files are written with LF.

Each data row is:

```
MIN_RAM_GB|TAG|SIZE_GB|ARCH|ROLE|VERIFIED|NOTES
```

| Column | Meaning |
|---|---|
| `MIN_RAM_GB` | Minimum **system** RAM (machine class). Compared with system RAM even when a GPU sizes the picks. |
| `TAG` | Exact Ollama tag, `name:tag`. Never invent one. |
| `SIZE_GB` | Download size of that exact tag. May be a decimal (`7.6`). |
| `ARCH` | `dense` or `moe`. |
| `ROLE` | `daily`, `reasoning`, `coding`, `vision` or `light`. |
| `VERIFIED` | `yes` only if the tag was confirmed in the Ollama registry; otherwise `no`. |
| `NOTES` | Free text, worded per platform. Never parsed. |

**Number handling.**
- Never feed a catalogue value to integer arithmetic.
- Compare sizes as decimals, culture-invariant: awk in bash, `[double]::Parse` with `InvariantCulture` in PowerShell.
- A row whose `MIN_RAM_GB` or `SIZE_GB` is not numeric (for example still `REVIEW`) is never picked.

**Header lines.**
- **`# Last-Updated: YYYY-MM-DD`** records when a *person* last reviewed the file.
  - Graded: under 90 days is recent; 90 to 180 is worth a look; over 180 is very likely stale.
  - `--recommend` and `--update` report the grade.
  - No tooling changes this line, except a confirmed `--refresh-catalog-apply`, which sets it to today.
- **`# Catalogue-Generation: X.Y.Z`** records which built-in catalogue the file descends from.
  - It is the MacOS-Local-LLM-Stack version in which the built-in rows last changed. That is currently **3.4.0**.
  - It is shared by all three repositories and bumped in all three together, only when the rows change.
  - A missing or older marker means "predates the built-in catalogue". `--recommend` notes it, and `--sync-models` offers a backed-up replacement.
  - Lineage is never judged from `Last-Updated`.

**Lifecycle.**
- The script writes the built-in catalogue on first use if none exists.
- It never overwrites an existing catalogue silently.
- What a read-only mode does when it cannot write differs per platform; each spec says which:
  - macOS: the catalogue is in the user's home, so it can always write.
  - Ubuntu: uses a temporary copy, deleted on exit.
  - Windows: uses the built-in text in memory.

**Selection.** Within each role, the **largest** entry that passes all three gates wins:
1. `SIZE_GB` ≤ the budget.
2. System RAM ≥ `MIN_RAM_GB`.
3. Dense entries only, and only when the platform defines a dense cap:
   - `SIZE_GB` ≤ dense cap.
   - Dense cap (GB) = bandwidth (GB/s) × 0.65 ÷ 8 tok/s.
   - Named constants: `DENSE_EFFICIENCY_PCT=65` (a percentage, divided by 100) and `DENSE_MIN_TPS=8`; on Windows, `$Script:DenseEfficiencyPct` and `$Script:DenseMinTps`.
   - MoE entries are exempt: only their active experts are read per token.

The bandwidth gate is the only MoE preference. Do not hard-prefer MoE: a dense model that passes may be better than any MoE that fits. Within a role, size tracks quality, so never list several quantizations of one model. Roles are shown in this order: daily, reasoning, coding, vision, light. The install pulls the daily pick, or the light pick when no daily pick fits.

**Built-in rows, generation 3.4.0.** These columns are identical on every platform; only NOTES differ.

| MIN_RAM_GB | TAG | SIZE_GB | ARCH | ROLE | VERIFIED |
|---|---|---|---|---|---|
| 4 | granite4.2:3b | 2.2 | dense | light | yes |
| 8 | qwen3.5:4b | 3.4 | dense | daily | yes |
| 16 | gemma4:12b | 7.6 | dense | daily | yes |
| 24 | gemma4:26b-a4b-it-qat | 16 | moe | daily | yes |
| 32 | qwen3.6:35b-a3b | 23 | moe | daily | yes |
| 8 | qwen3.5:4b | 3.4 | dense | reasoning | yes |
| 16 | gemma4:12b | 7.6 | dense | reasoning | yes |
| 24 | gemma4:26b-a4b-it-qat | 16 | moe | reasoning | yes |
| 32 | qwen3.8:27b | 18 | dense | reasoning | yes |
| 8 | qwen3.5:4b | 3.4 | dense | coding | yes |
| 16 | qwen3.5:9b | 6.6 | dense | coding | yes |
| 24 | devstral-small-2:24b | 15 | dense | coding | yes |
| 32 | qwen3.6:35b-a3b-coding | 23 | moe | coding | yes |
| 8 | qwen3.5:4b | 3.4 | dense | vision | yes |
| 16 | gemma4:12b | 7.6 | dense | vision | yes |
| 24 | gemma4:26b-a4b-it-qat | 16 | moe | vision | yes |
| 32 | qwen3.6:35b-a3b | 23 | moe | vision | yes |

The file groups these under comment headings: `# --- Light ...`, `# --- Daily drivers ...`, `# --- Reasoning ...`, `# --- Coding ...` and `# --- Vision ...`. Above them is a header that explains the format, the two header lines, the three gates, why architecture matters, and the VERIFIED column. All tags were verified live against the registry on 2026-09-30 and are re-checked by CI on every push.
<!-- /SHARED:catalogue -->

**macOS NOTES column.** These are the exact row texts, in file order.

```
4|granite4.2:3b|2.2|dense|light|yes|IBM Granite 4.2 3B. Tiny and fast, with a thinking mode. The floor: fits machines under 8 GB, such as VMs.
8|qwen3.5:4b|3.4|dense|daily|yes|Qwen 3.5 4B. Strongest general model under 5 GB. Text and image input.
16|gemma4:12b|7.6|dense|daily|yes|Google Gemma 4 12B. Strong all-rounder for 16 GB machines. Multimodal.
24|gemma4:26b-a4b-it-qat|16|moe|daily|yes|Gemma 4 26B MoE, about 4B active, QAT build. The strong MoE that fits a 24 GB budget.
32|qwen3.6:35b-a3b|23|moe|daily|yes|Qwen 3.6 35B MoE, 3B active. Fast on every chip tier. Multimodal. Needs 36 GB or more.
8|qwen3.5:4b|3.4|dense|reasoning|yes|Qwen 3.5 4B with its thinking mode.
16|gemma4:12b|7.6|dense|reasoning|yes|Gemma 4 12B. Strong maths and reasoning for its size.
24|gemma4:26b-a4b-it-qat|16|moe|reasoning|yes|Gemma 4 26B MoE. Reasoning on chips too slow for a dense 27B.
32|qwen3.8:27b|18|dense|reasoning|yes|Qwen 3.8 27B. Top small open model on independent indexes. Dense, so it needs M4 Pro-class bandwidth or better. Uses many tokens.
8|qwen3.5:4b|3.4|dense|coding|yes|Qwen 3.5 4B. Best coding option under 5 GB.
16|qwen3.5:9b|6.6|dense|coding|yes|Qwen 3.5 9B. Stronger agentic coding than Gemma 4 12B.
24|devstral-small-2:24b|15|dense|coding|yes|Mistral Devstral Small 2 24B. Strong agentic coding. Dense, so it needs Pro-class bandwidth.
32|qwen3.6:35b-a3b-coding|23|moe|coding|yes|Qwen 3.6 35B MoE with its coding sampling preset. Same weights as the daily tag.
8|qwen3.5:4b|3.4|dense|vision|yes|Qwen 3.5 4B. Image input on the smallest machines.
16|gemma4:12b|7.6|dense|vision|yes|Gemma 4 12B. Image input.
24|gemma4:26b-a4b-it-qat|16|moe|vision|yes|Gemma 4 26B MoE. Image input.
32|qwen3.6:35b-a3b|23|moe|vision|yes|Qwen 3.6 35B MoE. Leads Gemma 4 26B on vision evals.
```

Representative picks the tests pin:

| Machine | Expected picks |
|---|---|
| M4 Pro, 64 GB | daily `qwen3.6:35b-a3b`, reasoning `qwen3.8:27b` |
| M3 Pro, 36 GB | reasoning `gemma4:26b-a4b-it-qat` (a dense 27B is too slow at 150 GB/s) |
| M4, 32 GB | daily `gemma4:26b-a4b-it-qat`, coding `qwen3.5:9b` |
| M1, 8 GB | daily `qwen3.5:4b`, light `granite4.2:3b` |
| 7 GB VM (GitHub macOS runner) | light `granite4.2:3b` |

## 8. Files and the shell integration

| Path | Contents |
|---|---|
| `~/.config/llmstack/config` | settings, sourced by the shell functions at call time: `SEARXNG_MODE`, `SEARXNG_URL`, `SEARXNG_HOST_PORT`, `WEBUI_PORT`, `WEBUI_BIND` |
| `~/.config/llmstack/models.catalog` | catalogue |
| `~/.config/llmstack/openwebui-secret` | secret key (0600) |
| `~/openwebui-venv` | Open WebUI venv |
| `~/.local/share/open-webui/data` | `DATA_DIR`, pinned explicitly, plus the Open WebUI logs |
| `~/.ollama/models` | models |
| `~/.searxng/settings.yml` | SearXNG settings (`limiter: false`, formats `html` and `json`) |
| `/Library/LaunchDaemons/com.local.{ollama,openwebui}.plist` | daemons |

**The shell functions in `~/.zshrc`.**
- The block is delimited by `### LLM Stack Control (llmstack-macos.sh) ###` and `### End LLM Stack Control ###`.
- It defines `LLMSTACK_SCRIPT="<absolute path>"`, the `STATUS_BODY` functions, and `llmstop`, `llmstart`, `llmstatus` and `llmupgrade`.
- Replace the block, never append. First remove every block under the current marker and every legacy start marker:
  - `### LLM Stack Control (auto-generated) ###`
  - `# --- Local LLM stack control ---`
  - `# ============================================================`
- Back up `.zshrc` first.
- Match markers literally with `awk index()`, never as a regex.
- Never delete a range whose end can't be found: report it and skip.
- Warn about `alias llm(stop|start|status|upgrade)=` lines found outside any marked block (`check_stray_llm_defs`, which runs before the purge). In zsh, an alias that later became a function breaks parsing.
- Legacy start markers are matched up to the current end marker.
- Tell the user to `exec zsh`, not `source`.

## 9. Platform constraints to handle, not discover

These are covered in §5: no auto-login, Colima only, no local SearXNG across reboots without a login, and `--searxng-url` as the escape hatch.

## 10. Failure modes to pre-empt

Each of these has bitten a real deployment. Handle them in code.

1. The secret key must be hex (see §5).
2. Set `SoftResourceLimits` and `HardResourceLimits` `NumberOfFiles` to 65536 for Open WebUI, or web search dies with `Too many open files`.
3. Pin `DATA_DIR` explicitly and consistently. A mismatch creates an empty database that looks exactly like wiped credentials.
4. Docker creates a **directory** at a bind-mount path that doesn't exist. Detect and remove a stray `settings.yml` directory, and write the file before starting the container.
5. SearXNG listens on 8080 inside the container whatever its config says, so map `host-port:8080`.
6. `launchctl bootstrap` fails with error 5 when the daemon is already loaded. Always `bootout`, `sleep 2`, then `bootstrap`. Treat a bootstrap error as a warning: the curl readiness polls that follow are the real verification. (`PROMPT.md` in the repo still says "verify with `launchctl print`"; the code does not do that.)
7. Report the process and PID holding a busy port.
8. SearXNG needs `json` in `formats`, or Open WebUI gets nothing (a 403).
9. The `.zshrc` block rules in §8.
10. **Install error trap.**
    - Trap `EXIT` during install. On a non-zero exit, print the exit code, the log locations, and that re-running is safe.
    - Clear the trap on success.
11. **Ctrl-C during `ollama pull`.** Trap `INT` to say the pull was interrupted and can be resumed by re-running, then exit 1.
12. **Timeouts.** Every `curl` has `--max-time`: 2–5 s for status calls, 8–15 s for the registry.
13. Persist `WEBUI_BIND` in the config file.
14. **One status implementation.** `STATUS_BODY` is a single string, `eval`'d by `--status` and written verbatim into `.zshrc`. Never copy the logic.
15. Plist ownership (§5).
16. **No silent exits on empty grep.** Under `set -euo pipefail`, a `grep` that matches nothing inside `$(...)` aborts the script silently. Lookup functions end with `|| true` and print nothing on no match. This bit v3.5.0, when a catalogue had no marker line.

## 11. Script quality

- `set -euo pipefail`, and idempotent throughout.
- Readiness checks poll real endpoints; no fixed sleeps except short pauses around `launchctl` transitions.
- Show progress for long operations, and state download sizes up front.
- Never `source` an interactive rc file from the script.
- Colour only when `[ -t 1 ]` and `tput` work.
- `find ... -print0` with `read -r -d ''`.
- Comment *why*.

## 12. Documentation

The README must cover:
- what it installs, requirements and the Quick start (release download URL)
- the modes and options tables
- model selection and why bandwidth matters, with the chip table
- the catalogue and its two header lines
- the reboot limitation and its cause
- remote SearXNG, with a working Compose file for a Linux host
- the shell commands
- updating, uninstalling, file layout and ports
- a **Security** section (plist secret exposure, plist ownership)
- troubleshooting for every item in §10, with a diagnostic command each
- an FAQ, design notes and a **Changelog** by version

## 13. Working style

<!-- SHARED:working-style -->
### Working style (shared)

- State assumptions and design decisions before writing code. Name the options, weigh the trade-offs and justify the choice.
- Push back on risk or unneeded complexity instead of complying silently.
- Verify current facts (package names, image tags, model tags, endpoints, versions) instead of relying on recall. Say which ones were verified and which were not. **Never invent model tags.**
- Say plainly what is and is not verified, in the README too. A path tested only against stubs is not verified on real hardware.
- Deliver complete files, never diffs.
- Lint and test before delivering.
- Comment *why*, not *what*, especially at each workaround.
- Every network call has a timeout. Readiness polls real endpoints instead of sleeping.
- Every prompt defaults to no. Deleting Open WebUI data (accounts and chats) takes two confirmations; every other removal takes one. `--yes` (or `-Yes`) answers only the install's own go-ahead, never a removal, an uninstall, a driver install or a third-party licence.
- Idempotent: re-running is safe and never overwrites user data or the secret key.
<!-- /SHARED:working-style -->

## 14. CI

**Lint job** (Ubuntu):
- `bash -n`
- `shellcheck -x` configured only by `.shellcheckrc`
- shebang `#!/bin/bash`

**CLI test job** (Ubuntu). Everything is stubbed. A runnable reference of the techniques is in `40-ci-and-testing.md`.
- **CLI checks:**
  - `--help` and `-h` exit 0 and mention every mode and `--discover`.
  - `--version` works.
  - Unknown arguments, invalid ports (non-numeric, 0, negative, above 65535) and missing option values all exit 1.
- **`--recommend` and `--status`:**
  - `--recommend` prints `DETECTED SYSTEM`, writes the catalogue, reports its age, never overwrites an existing catalogue, and is idempotent.
  - `--status` shows Ollama, Open WebUI and SearXNG.
- **Catalogue format:** 7 fields per row, valid tags, VERIFIED `yes`/`no`, ARCH `moe`/`dense`, known ROLE, and at least one verified daily driver.
- **Simulated hardware.**
  - Stub `sysctl` (`FAKE_CHIP`, `FAKE_NCPU`, `FAKE_RAM_GB`) and `ioreg` (`FAKE_GPU`) first on `PATH`, with an isolated `HOME` per run.
  - Assert every bin in Appendix A, the future-chip fallback, the speed gate (dense over the cap is skipped, MoE exempt) and the representative picks in §7.
  - A non-Apple host gets no dense cap.
- **Sync** (stub `ollama`, stub `df -g`, stub `curl` registry, answers on stdin, a log of calls):
  - happy path, with pulls before removals
  - a failed pull blocks removals, and the failure names its cause: a live tag (download failed, with the VPN/proxy hint and no "check the tag"), a missing tag, or an unreachable registry
  - resuming, with `LLMSTACK_RESUME_PAUSE=0`. The stub `ollama pull` follows `FAKE_PULL_SCRIPT="<tag>=<letters>"`, one letter per attempt with the last repeating: `P` is cut off after saving more, `Z` is cut off saving nothing, `G` is cut off leaving a part file with no `Completed`, and `O` succeeds. It writes real part files and finished blobs into the isolated `HOME`'s store:
    - `PPO`: three pulls, two "more is saved" lines, listed under Pulled, and the removals go ahead
    - `Z`: three pulls, then the give-up line, the failure reason and no removals
    - `ZZPZZZ`: growth resets the count, so six pulls
    - `G`: ten pulls, "Attempt 9 of 10", then the give-up line
    - a missing tag (404) is pulled once, with no "Attempt" line
    - no blobs folder before the first attempt: progress unknown, ten pulls
    - `PPPPPPPPPPG`: progress becomes unknown at attempt 11, so it stops at once, "after 11 attempts"
  - the daemon down exits 1 with no calls
  - a missing marker is replaced only on yes, with a backup
  - an older generation is offered and the current one is not
  - an outdated pick is offered for update and a current one is not
  - **3.11.2:** with the registry serving a manifest list, an installed MLX entry and an installed GGUF entry are both `current`, an ID matching no entry is `outdated`, a list with no entries is `unchecked`, and a tag served as a single manifest is judged as before
  - a failed update blocks removals
  - an unreachable registry marks picks `unchecked`
  - a disk shortfall stops before any pull
- **Refresh** (stub registry and stub ollama.com pages):
  - order is kept and dead rows are commented in place
  - suggestions appear only as `# REVIEW:` and are never duplicated, the old all-REVIEW form included
  - the proposal leaves the date alone
  - apply stamps the date only on yes
  - a leftover proposal is never applied when offline
  - **3.8.0:** candidates come from the tags page: `35b-a3b`-style and `122b` tags are found; `latest` and build tags (`-q4_K_M`, `-bf16`, `-mlx`, `-mtp-…`, `-nvfp4`) are not; a family with only builds yields its `-q4_K_M` tag; an alias of a catalogue tag (same manifest) is skipped; SIZE is the manifest total rounded up (`22.7`) and ARCH is `moe` for `-a<N>b` and `REVIEW` otherwise; a failed tags page falls back to the size probes and says so; `--discover` reads `library?sort=newest`, takes a family with no `:latest`, and stops at `DISCOVER_NEWEST`; a second refresh skips the alias of a pending suggestion; a page listing only `latest` gives no candidate and no fallback
  - **3.9.0:** every field is filled: MIN_RAM by the 72% rule (and the rule reproduces every built-in row), ARCH from the tag token or the tag page's `arch` (`moe` in it) else `dense`, ROLE from the family page's capabilities (daily, plus vision and reasoning; coding only for coder names; an embedding family yields nothing; no page gives daily), NOTES generated; `--accept-new` makes catalogue-family candidates live under its dated header, re-vets and removes pending `# REVIEW:` lines it accepts, keeps `--discover` finds as comments, and keeps a candidate with SIZE `REVIEW` as a comment; a pending tag that can't be accepted keeps its one comment; the alias of a pending tag is not accepted; a family whose page fails gives no live rows; the report counts distinct tags (several role lines for one tag) and leaves out a suggestion whose MIN_RAM exceeds the machine's RAM, and mentions `--accept-new`; `--accept-new` outside a refresh mode is an error. The `test-macos` job also runs one stubbed `--accept-new` refresh under macOS's own `awk`, because BWK awk rejects a newline inside a `-v` value (independent review, 2026-11-28)
  - **3.10.0:** hosted (`cloud`) tags and the new build tokens (`int8`, `iq4_NL`, `qat`, `f16`) give no candidate; a candidate with the model key of a catalogue row (`26b-a4b` beside `26b-a4b-it-qat`) is skipped; `-code` and `-coding` tags get only the coding role; re-vetting comments out generated rows that are hosted, builds, another build of a kept row (hand rows anywhere, generated rows earlier) or the wrong role, leaves rows with edited NOTES alone, and brings a wrongly-roled coding model back as one coding row in the same run; pending `# REVIEW:` lines are re-vetted and dropped likewise; the summary counts rejected rows and dropped lines; apply with nothing to change asks only to mark the catalogue reviewed, stamps the date only on yes, and leaves no proposal; `--adopt` makes the named tags' rows live under its header (repeated and comma-separated), refuses an unknown, live, unfilled, hosted or build tag and then changes nothing for any tag (exit 1), stamps the date on yes and changes nothing on no; the report's "Would fit" applies the dense cap, names `--adopt`, and mentions `--accept-new` only for pending tags of catalogue families, with their count
  - **3.11.0:** `--adopt-fitting` adopts exactly the tags in "Would fit" that `--adopt` would accept (a dense row over the cap, an unfilled, hosted, build or live tag is left alone), under its own header, with one question; with none fitting it says so, changes nothing and exits 0; on no it changes nothing; after a yes both adopt modes print each role's pick before and after, `(unchanged)` for the rest, and the `--sync-models` line only when a pick changed; the report shows the `--adopt-fitting` line only with a "Would fit" line
  - **3.11.1:** when no pending tag fits, the report says so with the reasons counted in their order and with singular and plural forms (deepthought's three: `2 need more memory, 1 is dense and over the dense cap`; an unfilled tag; a live tag), where a live or build tag with an unfilled line counts as `can't be adopted`, a dense tag over both budget and cap as over the budget, and the first line decides between RAM and budget, and prints neither adopt hint nor the `--accept-new` line; with one tag fitting it still prints them
  - **3.8.0:** `--recommend` and `--sync-models` print the pending-suggestions report with the "Would fit" line limited to the budget, and print nothing when there are no `# REVIEW:` lines
- **Live tag guard.** Before blackholing the registry, fetch every shipped tag's manifest. A 404 fails the job; anything else warns.
- **Offline safety.** Blackhole `registry.ollama.ai` and `ollama.com` in `/etc/hosts`. Then `--check-models`, `--refresh-catalog` (with and without `--discover`) and `--refresh-catalog-apply` must each exit 0, write no proposal, and leave the catalogue byte-identical.

- **Settings precedence** (stub `uname` printing `Darwin`/`arm64` first on `PATH`, plus the hardware stubs, `LLMSTACK_PLAN_ONLY=1`, isolated `HOME`):
  - no config: the plan shows local SearXNG on 8888 and Open WebUI on 8080;
  - a config with `SEARXNG_MODE="remote"` and a URL: a plain run shows that remote URL (the 3.6.1 bug);
  - that config plus `--searxng-port 9999`: local on 9999;
  - that config plus `--searxng-url http://b:1/`: remote `http://b:1`;
  - a config with `WEBUI_PORT="3000"`: port 3000; adding `--webui-port 3100`: port 3100;
  - a config with `WEBUI_PORT="80800"`: exits 1 naming the config, and installs nothing;
  - each run exits 0 and leaves no `com.local.*` plist, venv or `.zshrc` block behind.

**macOS job** (Apple Silicon runner):
- Runs only on pushes to main or on `workflow_dispatch`, because macOS minutes cost 10×.
- Real detection: chip, memory, disk, tier, bandwidth and at least one pick.
- `--status`, and a valid catalogue.

**CI Pass** is the gate job. It needs `lint` and `test`, not the macOS job.

Every job uses `actions/checkout@v5` (Node 24); v4's Node 20 is deprecated on runners.

CI triggers on pushes and PRs to `main` (and `master`) and on `workflow_dispatch`. Offline-safety checks assert exit 0 for all three modes, no proposal for `--refresh-catalog` (with and without `--discover`), and a byte-identical catalogue.

---

## Appendix A — Memory bandwidth by chip (GB/s)

| Chip | GB/s | | Chip | GB/s |
|---|---|---|---|---|
| M1 | 68 | | M4 | 120 |
| M1 Pro | 200 | | M4 Pro | 273 |
| M1 Max | 400 | | M4 Max (14 cores / 16 cores) | 410 / 546 |
| M1 Ultra | 800 | | M5 | 153 |
| M2 | 100 | | M5 Pro | 307 |
| M2 Pro | 200 | | M5 Max (32 GPU / 40 GPU) | 460 / 614 |
| M2 Max | 400 | | M5 Ultra | 1200 |
| M2 Ultra | 800 | | M6 (16 GB or less / more) | 153 / 170 |
| M3 | 100 | | Unknown Ultra / Max / Pro / Base | 1200 / 460 / 307 / 153 |
| M3 Pro | 150 | | | |
| M3 Max (14 cores / 16 cores) | 300 / 400 | | | |
| M3 Ultra | 819 | | | |

The `--recommend` notes per tier:
- **Ultra:** "Very high memory bandwidth; large dense models are comfortable."
- **Max:** "High memory bandwidth; dense models up to the cap below run well."
- **Pro:** "MoE models are fast; dense models are limited to the cap below."
- **Base:** "Lower memory bandwidth; only small dense models, MoE where it fits."
- **Unknown:** "Sizing by memory alone; no dense-speed cap."

## Appendix B — The shell commands written into `.zshrc`

- **`llmstatus`** runs `_llmstack_status`, from `STATUS_BODY`.
- **`llmstop`:**
  1. `sudo launchctl bootout system/com.local.openwebui`, then the same for `system/com.local.ollama`.
  2. In local mode, also `docker stop searxng` and `brew services stop colima`.
- **`llmstart`:**
  1. In local mode: `brew services start colima`, wait up to 60 s for `colima status`, then `docker start searxng`.
  2. Bootstrap both plists.
  3. Print "Open WebUI needs 30 to 60 seconds".
- **`llmupgrade`** runs `"$LLMSTACK_SCRIPT" --update`, or explains where the script should be.

## Appendix C — Version history

| Version | Change |
|---|---|
| 3.11.2 | `--sync-models` understands manifest lists: a model Ollama pulled as its MLX build no longer shows as outdated after every update (deepthought, 2026-12-14) |
| 3.11.1 | When no pending suggestion fits this machine, the report says so and why, and no longer suggests `--adopt` (deepthought, 2026-12-14) |
| 3.11.0 | `--adopt-fitting` adopts every pending suggestion that could be picked on this machine in one confirmed step; `--adopt` and `--adopt-fitting` print which picks changed; the pending report mentions `--adopt-fitting` (Chris, 2026-12-14) |
| 3.10.0 | Refresh drops hosted (`cloud`) tags and more build tags (`int*`, `iq*`, `qat`, `f16`…), skips other builds of a model already present, gives `-code`/`-coding` models only the coding role, and re-vets generated rows and pending suggestions, commenting out the ones the rules now reject; `--adopt <tag>` makes named suggestions live (the way a `--discover` find becomes a pick); the pending report's hint is accurate and its "Would fit" applies the dense cap; an apply with nothing to change only offers to mark the catalogue reviewed (deepthought, 2026-12-14) |
| 3.9.0 | Suggestions arrive complete (MIN_RAM, ARCH, ROLE and NOTES filled in by the program); `--accept-new` adds new models from the catalogue's own families as live rows in one confirmed apply |
| 3.8.0 | `--refresh-catalog` reads each family's real tags from its ollama.com tags page (one candidate per model, aliases skipped, SIZE and ARCH filled in); `--discover` scans the newest 60 families and no longer needs `:latest`; `--recommend` and `--sync-models` report pending `# REVIEW:` suggestions (deepthought, LLM-016) |
| 3.7.0 | `--sync-models` resumes a cut-off pull by itself while Ollama's saved progress grows; it stops after 3 attempts in a row with none, or after 10 when progress can't be read (MBP5800, Zscaler) |
| 3.6.3 | `--sync-models` says why each pull failed: it probes the manifest, so a dropped download on a live tag is no longer blamed on the tag (MBP5800, Zscaler) |
| 3.6.2 | The install loads the config before applying options, so re-runs keep settings (backlog 4a); `--searxng-port` returns to local mode; plan shows the web-search and Open WebUI settings; `LLMSTACK_PLAN_ONLY` test hook; `actions/checkout@v5`; `PROMPT.md` exported from this spec |
| 3.6.1 | GPL v3 stated consistently; release-asset workflow; Quick start uses the latest release |
| 3.6.0 | `--sync-models` detects outdated builds by manifest digest and offers updates |
| 3.5.1 | `Catalogue-Generation` marker; refresh proposals keep the file's shape and never apply unreviewed rows; silent-exit fix (§10.16) |
| 3.5.0 | `--sync-models` |
| 3.4.0 | Three gates, per-chip bandwidth table, largest-wins, live tag guard, generation 3.4.0 rows, `.shellcheckrc` |
| 3.3.0 | Registry validation and refresh modes |
| ≤3.1.1 | Original installer: daemons, Colima, SearXNG, Draw Things |
