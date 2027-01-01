# Hi, I'm Alessio Capelli 👋

I build practical, zero-dependency developer tooling and open-source software focused on **security, reliability, and safe AI-agent workflows**.

### Featured Project
- **[envshroud](https://github.com/alessiocapelli9-max/envshroud)** ([`v0.5.1`](https://github.com/alessiocapelli9-max/envshroud/releases/tag/v0.5.1)) — Zero-dependency Node.js CLI, stdio MCP server, reusable GitHub Action, and streaming library that prevents `.env` secrets and API keys from leaking into terminals, CI logs, or AI coding agent context windows.
  - 26 built-in credential patterns + opt-in Shannon entropy detection + validated `customPatterns` (`.envshroudrc.json`)
  - Chunk-boundary-safe streaming redaction (`label`, `mask`, `hash`) with custom prefix holdback
  - 6 secret-safe MCP tools (`server.json`, `llms.txt`) for Claude Code, Claude Desktop, Cursor, Windsurf, and Cline
  - `scan --diff <ref>`, shell-injection-hardened GitHub Action (`diff` input), SARIF 2.1.0, inline PR annotations, and `diff --format markdown` (49 tests, Ubuntu/Windows/macOS CI)
  - Active community project: **4 forks** and **3 merged external contributor PRs** ([`@techkayacodes` #19](https://github.com/alessiocapelli9-max/envshroud/pull/19), [`@Phoenix0531-sudo` #20](https://github.com/alessiocapelli9-max/envshroud/pull/20), [`@uniplanck` #21](https://github.com/alessiocapelli9-max/envshroud/pull/21)) + 1 awaiting rebase ([#8](https://github.com/alessiocapelli9-max/envshroud/pull/8)) — browse open [`good first issue`](https://github.com/alessiocapelli9-max/envshroud/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) tickets!

### Other Projects
- **[relay](https://github.com/alessiocapelli9-max/relay)** — Family caregiving app.

### Open Source Contributions
**38 pull requests across 23 repositories** (16 owners/orgs — Python, TypeScript, and JavaScript):

#### Merged (12)
- [Ibrahem-al/loadcap#284](https://github.com/Ibrahem-al/loadcap/pull/284) — Add `--all` to `pause` and `resume`
- [study8677/architecture-copilot#315](https://github.com/study8677/architecture-copilot/pull/315) — Recognize ordinary `.hcl` files in language statistics
- [faizan200991/DataForge-ML#50](https://github.com/faizan200991/DataForge-ML/pull/50) — Release archive tampering hardening, atomic staging & security tests
- [faizan200991/DataForge-ML#49](https://github.com/faizan200991/DataForge-ML/pull/49) — SDK CLI error, timeout, and non-leak regression tests
- [Richard-Ewing/planlock#4](https://github.com/Richard-Ewing/planlock/pull/4) — Python pytest structural test-integrity adapter
- [Richard-Ewing/planlock#3](https://github.com/Richard-Ewing/planlock/pull/3) — `planlock hook install|uninstall|status` with worktree support
- [Richard-Ewing/agent-ship-guard#8](https://github.com/Richard-Ewing/agent-ship-guard/pull/8) — `.shipguardignore` exclusions with DP globstar matcher
- [Richard-Ewing/agent-ship-guard#7](https://github.com/Richard-Ewing/agent-ship-guard/pull/7) — Zero-dependency SARIF 2.1.0 (`--sarif`) output for GitHub Code Scanning
- [Ibrahem-al/loadcap#267](https://github.com/Ibrahem-al/loadcap/pull/267) — Accept multiple deduplicated job IDs across pause, resume, stop, cancel, and stop-after-save
- [modelpath-dev/Bitwiser-1q1#31](https://github.com/modelpath-dev/Bitwiser-1q1/pull/31) — Prevent `Dolphin.gguf` from matching the Phi template family (Python & TypeScript)
- [modelpath-dev/Facematch#129](https://github.com/modelpath-dev/Facematch/pull/129) — Skip non-S3 document URLs before S3 lookup
- [nvk681/Gumo#11](https://github.com/nvk681/Gumo/pull/11) — Prevent duplicate-title crawl outputs from overwriting each other

#### In Review (26)
- [Ibrahem-al/loadcap#290](https://github.com/Ibrahem-al/loadcap/pull/290) — Print `Undo:` line after `slots set` / `slots remove`
- [UnknownObject777/gstack-ui-qa#36](https://github.com/UnknownObject777/gstack-ui-qa/pull/36) — Linux + Windows GitHub Actions CI workflow
- [ostrojs/http#48](https://github.com/ostrojs/http/pull/48) — Edge-case unit tests for `Request.only/except/boolean` and `Response` helpers
- [ostrojs/filesystem#32](https://github.com/ostrojs/filesystem/pull/32) — Implement `has()`, `delete()`, and `move()` on S3 adapter
- [ostrojs/installer#42](https://github.com/ostrojs/installer/pull/42) — Set `typescript: false` in `config/app.js` for pure JS apps
- [modelpath-dev/Bitwiser-1q1#33](https://github.com/modelpath-dev/Bitwiser-1q1/pull/33), [#35](https://github.com/modelpath-dev/Bitwiser-1q1/pull/35) — Skip symlink tests on Windows `WinError 1314`; run web tests in contributor checks workflow
- [UnknownObject777/gstack-ui-qa#33](https://github.com/UnknownObject777/gstack-ui-qa/pull/33), [#34](https://github.com/UnknownObject777/gstack-ui-qa/pull/34) — Validate `run_id` against path traversal; resolve relative screenshot paths & URL-encode thumb links
- [EricJunior1/savewise-statement-importer#17](https://github.com/EricJunior1/savewise-statement-importer/pull/17) — Reject impossible clock times in `parseStatementDate`
- [Master-Bruce-Wayne/Xpenzee#43](https://github.com/Master-Bruce-Wayne/Xpenzee/pull/43) — Use unique React `useId()` for `Dialog` title label
- [Aaqibhafeezkhan/CSS-Animation-Studio#69](https://github.com/Aaqibhafeezkhan/CSS-Animation-Studio/pull/69), [#70](https://github.com/Aaqibhafeezkhan/CSS-Animation-Studio/pull/70) — Lexical CSS scanner for strings/comments/escapes; `@-webkit-keyframes` import support
- [Aaqibhafeezkhan/NoCodeComments#233](https://github.com/Aaqibhafeezkhan/NoCodeComments/pull/233), [#234](https://github.com/Aaqibhafeezkhan/NoCodeComments/pull/234) — Nginx configuration profile; systemd unit-file profile
- [Aaqibhafeezkhan/Form-Components-Builder#74](https://github.com/Aaqibhafeezkhan/Form-Components-Builder/pull/74), [#75](https://github.com/Aaqibhafeezkhan/Form-Components-Builder/pull/75) — Min/max selections for choice groups; synthetic sample submission JSON exporter
- [bahadirgezer/open-house#22](https://github.com/bahadirgezer/open-house/pull/22), [#23](https://github.com/bahadirgezer/open-house/pull/23), [#24](https://github.com/bahadirgezer/open-house/pull/24) — DNS `site_name()` validator, garage duty question fix, German cellar recognition
- [Bash-Entertainment/bash-fighter#498](https://github.com/Bash-Entertainment/bash-fighter/pull/498) — Preserve invalid `?join=` fallback notice until match starts + 390px wrapping
- [aniketatgithub/camelguard#69](https://github.com/aniketatgithub/camelguard/pull/69) — Validate `classes`/`confidentiality` containers in `tools_from_mcp`
- [aniketatgithub/conformal-gate#87](https://github.com/aniketatgithub/conformal-gate/pull/87) — Reject invalid nonconformity scores in `conformal_quantile`
- [KazKozDev/footnote-mcp#18](https://github.com/KazKozDev/footnote-mcp/pull/18) — Lazy `--version` CLI flag
- [matthewhun/quitus-oss#21](https://github.com/matthewhun/quitus-oss/pull/21), [#22](https://github.com/matthewhun/quitus-oss/pull/22) — Security-header and 8 MB receipt boundary regression tests
