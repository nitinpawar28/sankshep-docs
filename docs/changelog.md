# Changelog

Notable changes by release. The current release is **5.0.3**.

!!! note "Corrected against the tags"

    Two entries below were previously filed under the wrong release, and the largest change in 1.6.0 was
    missing entirely. Each attribution here has been checked with `git tag --contains` against the commit
    that made it.

## 5.0.3

*2027-01-01*

- **The container image is no longer published; install from NuGet.** Wording on these pages was made plainer.

## 5.0.2

*2026-12-09 — a security release for the container image, ten fixes, and dependency updates; nothing a caller
sends or parses changes.*

The 5.0.1 container image carries glibc 2.39-0ubuntu8.12, which has a HIGH vulnerability (CVE-2026-136270), and
the .NET 10.0.15 runtime, which the 10.0.16 servicing release has since patched; the image of this release has
neither. The 5.0.2 image is the last one published and has the fix; no image gets further fixes. The `dotnet tool` package runs on your host's glibc and
.NET runtime, so for it your host's own updates are the remedy, and upgrading brings the fixes below.

### Security

- **The image upgrades glibc to 2.39-0ubuntu8.13**, which fixes CVE-2026-136270. Ubuntu published the fix hours
  after Microsoft built the .NET 10.0.16 image this release starts from, so the image upgrades `libc6` and
  `libc-bin` itself, to exactly that version, until a rebuilt base image exists.
- **The image runs on .NET 10.0.16**, up from 10.0.15. Microsoft's release notes list 23 vulnerabilities fixed
  in it, some in Windows-only components.

### Fixed

- **`find` cites the current line range of a chunk after an edit above it.** An unchanged method kept its old
  `path:start-end` after lines were added above it, so the locator numbered the wrong lines. No index rebuild is
  needed: a stale range heals the next time its file is re-indexed.
- **`outline` on a subdirectory prints locators `read` can resolve:** `## server/Orders.cs`, not `## Orders.cs`.
- **`outline` lists files in a fixed order**, so the same repository gives the same outline on every machine.
- **`recall format=markdown` and `report` write Gregorian dates whatever the machine's locale.** On a Thai or
  Arabic regional setting a 2026 date was written as 2569 or 1448.
- **The two vector backends agree on ties**, so which one serves an index no longer shows in `find`'s answer.
- **Editing `.gitignore` wakes the watch-mode refresh**, so a file a removed rule had hidden is indexed at once.
- **A query in an accented or non-Latin alphabet keeps its words whole.** "Größe" and "обработчик" used to
  leave no keyword at all. Chinese, Japanese, Korean and Thai are not segmented.
- **A bundled file no longer ends the search for the files after it.** A one-line minified script larger than
  the whole `tokenBudget` made every file ranked after it "withheld" while the budget was nearly empty. It is
  now passed over and named once as withheld.
- **Masking a line that holds many connection strings takes time in proportion to the line.** A one-line file
  with two thousand of them took more than two seconds.

### Changed

- **The VS Code agent files `sankshep init` writes also name Visual Studio's edit and terminal tools**,
  `editfiles` and `runcommandinterminal`, beside VS Code's `edit` and `execute`. Run `sankshep init` again to
  update files you have not edited; a file you edited is left alone.
- **Dependency updates.** SQLite 3.54.0, the .NET 10.0.16 packages, and Microsoft.ML.Tokenizers 3.0.0, which
  ships four fewer third-party packages. Token counts, and the ids the embedding model receives, are unchanged.

## 5.0.1

*2026-11-26 — two fixes; nothing a caller sends or parses changes.*

- **`find mode=exact` and `mode=regex` no longer search Sankshep's own `.sankshep/` state directory.** In a
  repository that did not gitignore it, every answer ended with a "could not be read, NOT searched" warning
  naming the databases the server itself holds open. Every walk now skips `.sankshep/`, as it skips `.git/`.
- **The `review` prompt states the base it was given**, instead of "the work against HEAD~1, which is HEAD
  unless the user names another commit or branch".

## 5.0.0

*2026-11-26 — a clean break: the tool surface is redesigned, every tool is renamed, and none of the old
names is kept as an alias.* See [Upgrading to 5.0.0](upgrading-5.0.md). `index.db` is rebuilt once on the
first start after upgrading.

### Migrating from 4.x

| 4.x | 5.0.0 | What to change |
|---|---|---|
| `get_context(paths, query, tokenBudget, level)` | `read(paths, query, tokenBudget, level, symbols, secrets, lineNumbers)` | Rename the call. Lines now carry an `N|` prefix; pass `lineNumbers=false` to drop it. A path may end in `:start-end` |
| `search_code(query, topK)` | `find(query, mode, paths, glob, caseSensitive, maxResults, contextLines, secrets)` | Rename the call, and `topK` to `maxResults`. `mode=semantic` is the default and is the old search |
| `summarize_repo(path, maxTokens)` | `outline(path, maxTokens, include)` | Rename the call. `maxTokens` now defaults to 4,000 and bounds the whole answer |
| `index_repo(path, force)` | `index(path, force)` | Rename the call. Allow for one full re-index on the first start |
| `token_report()` | `report(window, format)` | Rename the call. Read `format=json` if a program parses it |
| `export_decisions()` | `recall(format=markdown)` | Write the returned `markdown` field to `DECISIONS.md` yourself |
| `compose_task_prompt(task, paths, tokenBudget)` | `implement(task, paths, tokenBudget)` | Rename the prompt |
| no agent files | `sankshep init` | Run it once per repository to get the four agents and the `.mcp.json` entry |
| secrets returned as written | masked as `[MASKED len=N]` | Pass `secrets=reveal` (stdio) or set `SANKSHEP_SECRETS=reveal` when you need the values |

### Breaking changes

- **`get_context` is now `read`.** Every line is numbered by its source line (`N|`), so an answer can cite
  `path:N` without reading the file again; `path:12-40` returns those exact lines unminimized; a named
  Markdown, manifest or config file comes back as written instead of being skipped; `symbols` keeps named
  bodies whole. Rename the call, and drop any parsing of the old header, which now begins
  `// ---- Sankshep read`.
- **Secret values are masked by default.** `read` replaces them with `[MASKED len=N]`, keeps the rest of a
  connection string, and lists every masked value by file, line and key. Pass `secrets="reveal"` (stdio) or
  set `SANKSHEP_SECRETS=reveal` on the server to see them.
- **Balanced keeps the bodies the query is most about**, at most twelve per file, instead of every body that
  mentions any query word; the elision marker is ASCII and cites source lines, `{ /* L12-40 elided */ }`.
- **`search_code` is now `find`.** `mode=exact` and `mode=regex` scan the working tree — use them instead of
  grep — and `mode=symbol` finds where a type or method is declared; none of the three needs an index.
  `mode=semantic` (the default) is the old search. `topK` is now `maxResults`. Every hit is numbered `N|`
  and masked.
- **`index_repo` is now `index`**, and the index covers Markdown and manifests, masks secrets before storing
  anything, and windows long document sections. **`index.db` is rebuilt once** on the first start after
  upgrading: allow for one full re-index.
- **`summarize_repo` is now `outline`.** It leads with an inventory of the projects, packages, scripts,
  images and pipelines under the directory, each cited by line, then the declarations, each with its line.
  `maxTokens` (default now 4,000) is a ceiling on the whole answer: over it, the outline is cut at a line and
  says so on its second line.
- **`export_decisions` is removed.** `recall format=markdown` returns the `DECISIONS.md` text; write it where
  you want it. No tool overwrites a file in your repository any more.
- **`token_report` is now `report`.** Every tool and prompt call is recorded, one row per call, with its
  outcome, time and the tokens it returned; `report(window, format)` shows them for this session, the last
  24 hours, the last 7 days or all time, as text or JSON, with the compression claim kept apart. `stats.db`
  moves to schema 3 on first start; 4.x totals are kept as legacy and shown on their own line, never added
  in. An unreadable `stats.db` is now an error from `report`, `sankshep://stats` and `/api/stats` (503)
  instead of zeros.
- **`compose_task_prompt` is now `implement`**, with the same arguments. Its prompt now says what it could
  not include — files withheld, cut, unreadable or skipped, named one by one, and conventions over their
  budget — where before it carried only the code that arrived.

### Added

- **`sankshep report --repo <path>`** prints the report without an MCP client, reading a copy of `stats.db`
  so nothing in the state directory changes.
- **Agents out of the box: `sankshep init`.** Writes an Explorer, an Architect, an Implementer and a Reviewer
  for VS Code Copilot, Claude Code and Cursor, a section of `AGENTS.md`, and the `.mcp.json` registration.
  The agents read and search through Sankshep rather than the shell. A file you edited is never overwritten
  (exit 3 says one was skipped; `--force` overwrites); `--dry-run` shows what would change. See
  [Agents](agents.md).
- **Prompts `explore`, `architect` and `review`** start the same workflows from any client that offers MCP
  prompts.
- **Server instructions.** `initialize` now tells the client how to use Sankshep: `find` instead of grep,
  `read path:a-b` before an edit, cite from the `N|` prefixes.
- **A hint when input is piped to a bare `sankshep`**, naming `sankshep serve --repo <path>`.

## 4.0.0

*2026-10-13 — five breaking changes; on the default stdio path most installs feel none of them.*
See [Upgrading to 4.0.0](upgrading-4.0.md). No index rebuilds in this release.

### Breaking changes

- **A routable `--http` bind refuses to start without `SANKSHEP_ALLOWED_HOSTS`.** The server used to accept
  any `Host` when the variable was unset, which left the DNS-rebinding defence off exactly where it matters.
  Set it to the names clients use, or to `*` to accept any `Host` deliberately. A value naming no host, or
  `*` mixed with names, is refused too. The Helm chart sets the list, and renders `*` when
  `allowedHosts.enabled` is `false`.
- **An API key under 32 characters, or only one of `SANKSHEP_OAUTH_AUTHORITY` / `SANKSHEP_OAUTH_AUDIENCE`,
  refuses to start** with one line on stderr and exit 1. One OAuth variable alone used to fall back silently
  to API-key mode or to no authentication.
- **`get_context` keeps its `tokenBudget` ceiling on calls that fill it.** The `WARNING`, `NOTE` and
  `WITHHELD` header lines used to ride on top of the budget, so a budget-bound call came back 120–150 tokens
  over. They now name only as many paths as fit and count the rest, folding into one `// NOTE: … raise
  tokenBudget to see which.` line as a last resort, and such a call is packed again with room for them, so it
  carries up to 116 fewer tokens of code. A call that fits is unchanged. A client that parsed names out of
  those lines should read the count instead.
- **`remember` refuses `text` over 4,000 characters, `category` over 64 and `source` over 2,048.** A fact
  cannot be deleted, so an oversized one inflated every later `recall`, `DECISIONS.md` and composed prompt
  for good. Store the decision, and point `source` at the file.
- **`search_code` refuses `topK` above 100.** Only the lower bound was checked, and a very large value came
  back as an error blaming a locked index. Ask for 100 or fewer; for broader reads use `get_context` or
  `summarize_repo`.

### Changed

- **`get_context` delivers a file that does not fit by its declarations instead of not at all.** When a file
  does not fit what is left of `tokenBudget`, it is cut at its types and methods, the ones the query is about
  first, across every ranked file. Each excerpt is cited `// path:start-end Symbol`. A new `// PARTIAL, …`
  header line names the files that came back in part, and `WITHHELD` now means nothing of the file came back.
  A file that fits whole comes back exactly as before. `compose_task_prompt` uses the same engine.
- **`search_code` re-embeds at most 25 changed files before answering.** After a branch switch one search
  could spend minutes re-embedding. When files are left behind, the header says how many, and `index_repo`
  brings them current.

### Security

- **A link anywhere along a path now counts for containment, not only one at its end.** `get_context`,
  `index_repo` and `summarize_repo` resolve every path to where it really lands, link by link, before reading
  it, and such paths are reported as escaping the served `--repo` root. The index drops a stored key that a
  later checkout has put behind an outbound link instead of re-reading it.
- **The release image and the Helm chart are signed** keylessly with cosign by the release workflow's own
  identity, and the release verifies both signatures before it finishes.
- **A release refuses an image with a fixable HIGH or CRITICAL vulnerability**, and requires green smoke
  results for the tagged commit.
- **A served repository can no longer run a program when the server starts on it.** `git` is now found only
  in `PATH`'s absolute entries, never in the repository or the current directory.
- **`sankshep service install` starts `sc.exe` from the system directory** rather than by bare name.

### Fixed

- **A truncated excerpt is credited with the source it covers, not its whole file**, so compression on a
  budget-bound call reads lower than before and is honest.
- **Locator lines and truncation markers in Python and Ruby excerpts are `#` comments.** They were always
  `//`, which in those languages reads as code.
- **`get_context` names every ranked file it did not deliver**, as "ranked but not delivered"; files ranked
  after the point where the budget filled used to be missing from the list and the count.
- **The budget counts the separators between chunks**, so a budget filled exactly no longer comes back a
  few tokens over.
- **Stripping a comment no longer fuses the tokens around it**, including adjacent comments.
- **`remember` stores a blank `source` as no source.**
- **`search_code` counts only files it really re-indexed** against its 25-file cap.
- **Semantic ranking no longer puts a file the index found below one it never found.**
- **An `index.db` that cannot be opened no longer stops the server**: `index_repo` and `search_code` return an
  error naming the file and what to check, and the other tools work.
- **`summarize_repo` skips a file it cannot read and names it** on a `WARNING:` line instead of failing the
  whole call, and says a file path is a file instead of "path not found".
- **`recall` requires every word of the query**; words past the sixteenth distinct one were ignored.
- **Removing an unused `using` alias at `Aggressive` keeps whatever shares its line.**

### Deployment

- **The Helm chart's readiness probe allows 5 seconds**, like liveness.
- **The observability compose example binds to loopback and Grafana is no longer anonymous**; its `.env` must
  set `GRAFANA_ADMIN_PASSWORD`.
- **The Linux tarballs ship `LICENSE`, `NOTICE` and `THIRD-PARTY-NOTICES.md`**, as the package and image did.

## 3.0.0

*2026-09-20 — three breaking changes, and most installs feel only the first.*
See [Upgrading to 3.0.0](upgrading-3.0.md).

### Removed

- **`osx-x64` is no longer a published platform.** Microsoft.ML.OnnxRuntime ships no native for it, so
  the package installed and then failed the first time anything needed an embedding — `index_repo` and
  `search_code` over stdio, and a server stuck at 503 over HTTP. An Intel Mac on 2.0.0 keeps working and
  cannot update; the container image runs fully on one.

### Changed

- **`compose_task_prompt`'s `tokenBudget` now bounds the code**, with remembered conventions additive on
  their own 600-token budget. It used to be split ~70/30, which ran the underlying engine at 70% of the
  caller's number and cost the composer 0.15 of key-point recall against that engine. The same request
  now returns more code, and the rendered prompt is larger than the number you passed.
- **Every sqlite-vec index rebuilds once**, automatically, on first use. Derived data only: remembered
  facts and savings statistics are untouched.
- **Ranking weights a query term by how rare it is among the files being ranked.** Measured: mean
  compression rose from 56.2% to 59.5% at Balanced and 32.3% to 38.5% at Conservative. **Mean recall did
  not move outside its own run-to-run noise, so no recall gain is claimed** — see the error bar on
  [Benchmarks](benchmarks.md).

### Security

- **The `vec0` native is upstream's own release, verified by SHA-256 and loaded by absolute path.** The
  package previously used carried binaries matching no upstream release asset of any version.
- **Every build restores exactly the dependency graph CI tested.** Each project commits a lock file, and
  CI, the release and the image build all restore in locked mode.

## 2.0.0 — 2026-09-11 · Audit remediation

A production-readiness audit of 1.8.0 found **189 issues across thirteen dimensions and scored it 45/100 —
not ready**, including three critical defects that produced silently wrong output on the default path. This
release is the remediation of that audit: 162 findings closed, 23 refuted on re-examination, and four
deferred with their reasons stated.

**Start here if you are upgrading:** [Upgrading to 4.0.0](upgrading-4.0.md) lists what the current release asks of you. Coming from 2.0.0, read [Upgrading to 3.0.0](upgrading-3.0.md) as well; coming from 1.x, start at [Upgrading to 2.0.0](upgrading-2.0.md) — the 1.x and 2.0.0 index rebuilds both apply, and 4.0.0 adds none.

**The three criticals — all of them produced output that looked correct:**

- **A leading same-line comment deleted the code after it.** `/* note */ DoWork();` lost `DoWork()`, in
  every language and at every minimization level. Reproduced in C#, TypeScript, Go and Java.
- **A Rust doc comment deleted the signature beneath it.** A `///` line took the `fn` or `struct` with it.
- **An index built on a subdirectory could never be read back.** Chunks were keyed relative to that
  subdirectory, so the next `search_code` resolved them against the repo root and deleted every row — and
  `index_repo --force` rewrote exactly the same unusable keys.

**Results you may have to adapt to:**

- **`search_code` returns located code, not JSON.** Hits used to arrive as one escaped JSON line; they now
  use the same shape `get_context` does. **Breaking for a scripted caller.**
- **An empty index is an error.** It used to be `{count:0,results:[]}`, indistinguishable from "this code
  does not exist".
- **`summarize_repo` covers every language Sankshep parses, not just C#,** and takes a `maxTokens` ceiling
  (default 20,000) that it reports when it truncates. It previously had no budget at all.
- **`recall` caps its result set at 50** and reports `matched` and `truncated` so you can tell "all of
  them" from "the first fifty".
- **`index_repo` reports what the walk did**, not the whole index's size, and emits progress per file.
- **Failures arrive as `isError` with an actionable message** rather than a generic string or a clean
  empty success.

**Security and privacy:**

- **`Host` and `Origin` are validated on every non-health request.** The documented "loopback blocks DNS
  rebinding" claim was previously false.
- **Raising the log level can no longer print your code.** The MCP SDK logs whole JSON-RPC payloads at
  `Trace`; every `ModelContextProtocol.*` category is now capped at `Information` against every spelling,
  with no variable to lift it.
- **`appsettings.json` inside a served repository is no longer configuration,** on either transport. It
  could previously re-bind the server to `0.0.0.0`.
- **An absolute path is refused on HTTP,** and by `index_repo` on both transports.
- **`service install` refuses a user-writable binary** — which is where `dotnet tool install -g` puts one.
- **A fail-closed refusal exits 1** with one line on stderr, instead of `0xE0434352` and a stack trace.

**Chart 1.3.0** renders the `Host` allow-list by default, drops an unused API token from the pod, and gives
the liveness probe a workable timeout. **Breaking for Ingress users** of that chart, which is no longer published.

Runtime moves to **.NET 10** and the MCP SDK to **2.2.0**; the server answers protocol revisions
`2024-11-05`, `2025-03-26`, `2025-06-18` and `2025-11-25`.

## 1.8.0 — 2026-07-18 · Security hardening

An adversarial security audit (ten dimensions) found **no critical or high-severity** issues. This release
remediates the medium/low findings it surfaced:

- **Fail-closed HTTP auth.** A non-loopback bind (`ASPNETCORE_URLS=0.0.0.0`) with auth mode `None` now
  **refuses to start** unless authentication is configured or `SANKSHEP_ALLOW_UNAUTHENTICATED=1` is set. The
  Helm chart gains a secure-by-default `auth` block.
- **Untrusted-repo hardening.** ReDoS-safe `.gitignore` matching; relative `../..` paths confined to the
  served `--repo`; `.docx`/`.pdf` extraction size-capped against decompression bombs; directory walks are
  iterative and symlink-cycle-safe.
- **Private disclosure channel.** Added `SECURITY.md` with GitHub private vulnerability reporting.

See [Security & privacy](security.md).

## 1.7.0 — 2026-07-18 · Query-targeted minimization

- **Balanced now keeps the code that answers your query.** At the default `Balanced` level, `get_context`
  keeps the method bodies relevant to your (stemmed) query and collapses the rest — the targeted middle
  between `Conservative` (keep all) and `Aggressive` (collapse all).
- **Published, measured benchmarks** on a real codebase. See [Benchmarks](benchmarks.md).

## 1.6.0 — 2026-07-17 · Seven more languages, and the rest of path anchoring

- **Parse-aware support for seven more languages** — Go, Java, C, C++, Rust, PHP and Ruby, plus hardened
  TypeScript. This was the largest change in the release and was missing from this page entirely.
- **`summarize_repo` and `index_repo` resolve relative paths against the served `--repo` root.**
  `get_context` had already been anchored in 1.2.0; this completed it.
- **Composer conventions are drawn by category**, and memory records UTC timestamps and echoes `"global"`
  for an unscoped branch.

## 1.4.0 — 2026-07-16 · Result shapes

- **Breaking:** tool results changed shape. Callers parsing the previous form need updating. This was not
  recorded at the time and is noted here rather than left out.

## 1.3.0 — 2026-07-16 · Honest accounting

- **Honest savings accounting** — compression is measured against the size of the files actually
  delivered; the amount *searched* is disclosed but never counted as a saving. *(Previously listed under
  1.6.0. The commit is in v1.3.0.)*

## 1.2.0 — 2026-07-15 · `get_context` path anchoring

- **`get_context` resolves relative `paths` against the served `--repo` root**, not the client's working
  directory — previously a relative path could silently target the wrong tree. *(Previously listed under
  1.6.0. The commit is in v1.2.0.)*

## 1.1.0 — 2026-07-15 · Result shapes

- **Breaking:** an earlier result-shape change, likewise unrecorded at the time.

## 1.0.0 – 1.0.2 — 2026-07-15 · Foundations

Initial public releases: the ten-primitive MCP surface (eight tools, the `compose_task_prompt` prompt and
one resource), local-first embeddings (ONNX Runtime) and vector search (sqlite-vec), per-repo
branch-scoped memory, and the HTTP transport / deployment tier.

!!! info "There is no 1.5.0"

    The tags go 1.4.0 → 1.6.0. Nothing was released as 1.5.0; the gap is not a missing entry.
