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
**57 pull requests across 31 repositories** (22 owners/orgs — Python, TypeScript, and JavaScript):

#### Merged (26)
- [bahadirgezer/open-house#22](https://github.com/bahadirgezer/open-house/pull/22), [#23](https://github.com/bahadirgezer/open-house/pull/23), [#24](https://github.com/bahadirgezer/open-house/pull/24), [#27](https://github.com/bahadirgezer/open-house/pull/27), [#31](https://github.com/bahadirgezer/open-house/pull/31), [#32](https://github.com/bahadirgezer/open-house/pull/32) — DNS `site_name()` validator, EN/NL/FR garage duty question fixes, German cellar recognition, `--preview <hostname>`, keep included garage after `no extra costs`
- [esploro-group/carveout#160](https://github.com/esploro-group/carveout/pull/160), [#161](https://github.com/esploro-group/carveout/pull/161) — Enforce `StrictBool` on MCP `check_action` `require_approved`; mark scenarios as `not run` when blocked by lint errors
- [study8677/architecture-copilot#315](https://github.com/study8677/architecture-copilot/pull/315), [#336](https://github.com/study8677/architecture-copilot/pull/336), [#349](https://github.com/study8677/architecture-copilot/pull/349) — Recognize `.hcl` files; named LuaRocks `.rockspec` manifests; count `Rakefile` and `.rake` files as Ruby
- [study8677/memobox#102](https://github.com/study8677/memobox/pull/102) — Unambiguous maintenance % text summary near 20% cutoff
- [liuhaolin07/vulngate#25](https://github.com/liuhaolin07/vulngate/pull/25) — Ruby `Gemfile.lock` dependency adapter (TypeScript, supply-chain security)
- [KazKozDev/footnote-mcp#18](https://github.com/KazKozDev/footnote-mcp/pull/18) — Lazy `--version` CLI flag
- [Ibrahem-al/loadcap#267](https://github.com/Ibrahem-al/loadcap/pull/267), [#284](https://github.com/Ibrahem-al/loadcap/pull/284) — Multiple deduplicated job IDs; `pause --all` / `resume --all`
- [faizan200991/DataForge-ML#49](https://github.com/faizan200991/DataForge-ML/pull/49), [#50](https://github.com/faizan200991/DataForge-ML/pull/50) — SDK CLI error/timeout/non-leak tests; release archive tampering hardening & atomic staging
- [Richard-Ewing/planlock#3](https://github.com/Richard-Ewing/planlock/pull/3), [#4](https://github.com/Richard-Ewing/planlock/pull/4) — `planlock hook install|uninstall|status` with worktree support; Python pytest test-integrity adapter
- [Richard-Ewing/agent-ship-guard#7](https://github.com/Richard-Ewing/agent-ship-guard/pull/7), [#8](https://github.com/Richard-Ewing/agent-ship-guard/pull/8) — Zero-dependency SARIF 2.1.0 (`--sarif`); `.shipguardignore` with DP globstar matcher
- [modelpath-dev/Bitwiser-1q1#31](https://github.com/modelpath-dev/Bitwiser-1q1/pull/31), [#33](https://github.com/modelpath-dev/Bitwiser-1q1/pull/33) — Prevent `Dolphin.gguf` from matching the Phi template family; skip symlink tests on Windows `WinError 1314`
- [modelpath-dev/Facematch#129](https://github.com/modelpath-dev/Facematch/pull/129) — Skip non-S3 document URLs before S3 lookup
- [nvk681/Gumo#11](https://github.com/nvk681/Gumo/pull/11) — Prevent duplicate-title crawl outputs from overwriting each other

#### In Review (30)
- [esploro-group/carveout#170](https://github.com/esploro-group/carveout/pull/170) — Reject non-string `evidence` map keys with `InputError`
- [study8677/memobox#99](https://github.com/study8677/memobox/pull/99), [#104](https://github.com/study8677/memobox/pull/104) — Group C `stale_memory_misuses` count in text summary; reject appends to mixed context-unit JSONL
- [study8677/architecture-copilot#338](https://github.com/study8677/architecture-copilot/pull/338), [#352](https://github.com/study8677/architecture-copilot/pull/352) — Recognize `Program.vb` as a .NET entry candidate; recognize named `.duckdb` database files
- [debkrm/vantage#78](https://github.com/debkrm/vantage/pull/78) — Storage tests for `buildCurl` and `listTestSets` (TypeScript API record/replay CLI)
- [kartik70/oss-scout-plugin#6](https://github.com/kartik70/oss-scout-plugin/pull/6) — Standard-library `unittest` suite for `repo_cooldown.py`
- [ayanzaman1818-cell/NotchFly#6](https://github.com/ayanzaman1818-cell/NotchFly/pull/6) — Unit tests for universal BYOK LLM provider resolver (`brain/providers.py`)
- [ontaraai1207/artifactlens#7](https://github.com/ontaraai1207/artifactlens/pull/7) — Regression test separating `Escape` vs `Clear filters` in offline report
- [ontaraai1207/linkproof#7](https://github.com/ontaraai1207/linkproof/pull/7) — Case-insensitive search test across original and replacement URLs
- [esploro-group/carveout#161](https://github.com/esploro-group/carveout/pull/161) — Mark scenarios as `not run` in `carveout report` when blocked by lint errors
- [UnknownObject777/gstack-ui-qa#33](https://github.com/UnknownObject777/gstack-ui-qa/pull/33), [#34](https://github.com/UnknownObject777/gstack-ui-qa/pull/34), [#36](https://github.com/UnknownObject777/gstack-ui-qa/pull/36) — `run_id` path-traversal validation; run-relative & URL-encoded thumbnails; Linux + Windows CI workflow
- [ostrojs/http#48](https://github.com/ostrojs/http/pull/48) — Edge-case unit tests for `Request.only/except/boolean` and `Response` helpers
- [ostrojs/filesystem#32](https://github.com/ostrojs/filesystem/pull/32) — Implement `has()`, `delete()`, and `move()` on S3 adapter
- [ostrojs/installer#42](https://github.com/ostrojs/installer/pull/42) — Set `typescript: false` in `config/app.js` for pure JS apps
- [modelpath-dev/Bitwiser-1q1#35](https://github.com/modelpath-dev/Bitwiser-1q1/pull/35) — Run web tests in contributor checks workflow (approved)
- [EricJunior1/savewise-statement-importer#17](https://github.com/EricJunior1/savewise-statement-importer/pull/17) — Reject impossible clock times in `parseStatementDate`
- [Master-Bruce-Wayne/Xpenzee#43](https://github.com/Master-Bruce-Wayne/Xpenzee/pull/43) — Use unique React `useId()` for `Dialog` title label
- [Aaqibhafeezkhan/CSS-Animation-Studio#69](https://github.com/Aaqibhafeezkhan/CSS-Animation-Studio/pull/69), [#70](https://github.com/Aaqibhafeezkhan/CSS-Animation-Studio/pull/70) — Lexical CSS scanner; `@-webkit-keyframes` import support
- [Aaqibhafeezkhan/NoCodeComments#233](https://github.com/Aaqibhafeezkhan/NoCodeComments/pull/233), [#234](https://github.com/Aaqibhafeezkhan/NoCodeComments/pull/234) — Nginx configuration profile; systemd unit-file profile
- [Aaqibhafeezkhan/Form-Components-Builder#74](https://github.com/Aaqibhafeezkhan/Form-Components-Builder/pull/74), [#75](https://github.com/Aaqibhafeezkhan/Form-Components-Builder/pull/75) — Min/max selections for choice groups; synthetic sample submission JSON exporter
- [Bash-Entertainment/bash-fighter#498](https://github.com/Bash-Entertainment/bash-fighter/pull/498) — Preserve invalid `?join=` fallback notice until match starts + 390px wrapping
- [aniketatgithub/camelguard#69](https://github.com/aniketatgithub/camelguard/pull/69) — Validate `classes`/`confidentiality` containers in `tools_from_mcp`
- [aniketatgithub/conformal-gate#87](https://github.com/aniketatgithub/conformal-gate/pull/87) — Reject invalid nonconformity scores in `conformal_quantile`
- [matthewhun/quitus-oss#21](https://github.com/matthewhun/quitus-oss/pull/21), [#22](https://github.com/matthewhun/quitus-oss/pull/22) — Security-header and 8 MB receipt boundary regression tests

#### Closed / Superseded (1)
- [Ibrahem-al/loadcap#290](https://github.com/Ibrahem-al/loadcap/pull/290) — Slots Undo line (crossed paths with identical solution merged via `#287`)