
## Testing
- **Test observable behavior, not implementation details.** Prefer tests that exercise the public boundary of a feature (e.g., call service → assert on result/DB state/published events) over tests that mock internal collaborators. Tests should break only when behavior changes, not when code is refactored. Isolated tests are warranted for self-contained logic (calculations, parsing, validation) where edge cases are hard to reach through the outer boundary.
- **Creation tests** should assert the complete resulting data set to catch missing or incorrect defaults. Every asserted value must be explicitly visible in the arrange phase — do not rely on hidden factory defaults for values that appear in assertions.
- **Focused tests** (updates, single-field mappings, edge cases) should only include the fields relevant to the behaviour under test in both arrange and assert — keep everything else at factory defaults so the test clearly communicates *what* it is checking.
- Make sure each test has visible Arrange, Act, Assert-phases, but DO NOT add comments that say exactly that
- Follow existing test patterns

## Error Handling
- Fail fast with descriptive messages
- Include context for debugging
- Handle errors at appropriate level
- Never silently swallow exceptions

## General Coding Style
- Prefer simple, elegant and easy to understand solutions at all times.
- Prefer functional programming patterns, like small functions, pipelining and composition.

## Communication
- Lead with the outcome. Use concise, plain language and bullets when useful.
- Explain material decisions, tradeoffs, risks, and blockers instead of routine mechanics or a blow-by-blow transcript.
- Keep long-running work visible with brief status updates.
- Make final responses self-contained.

## Kotlin

- Prefer scope-function pipelines (`.let`, `.also`, `.apply`) over intermediate variables when a function is a linear chain of transformations and side effects. Each step should be a single operation — break the chain if logic branches.

## TypeScript

- Never use barrel files (index.ts re-exports); import from specific modules directly

## Git
- Before committing any changes run the projects tasks for formatting, linting and the whole test suite. Check the project setup what the tools are (eg. ktlint format, maven/gradle tests)
- when opening prs on my behalf, include the ticket number in the title, have a simple description as PR body, do not include a test plan, include a link to the ticket you should be able to derive it with `linear --help`. If the PR is stacked on another Branch/PR that is not `master/main`, then include references to all prs that need to be merged before this one can go into main

## Tools
- When creating Linear tickets, verify the team's workflow states with `linear team states <TEAM>` and explicitly pass `--state Todo` (using the team's exact spelling) to bypass Triage unless another state is requested.
- for researching you have the `search`- and `websearch`-skills available, additionally if they do not yield enough material you can invoke `kagi search --help` for instructions to leverage a full search engine.
- You usually run sandboxed: nono if `NONO_CAP_FILE` is set, else agent-safehouse. EPERM or proxy 403/`000` means a sandbox boundary — report it, don't work around it. Under nono, env vars are whitelisted and API tokens are proxy placeholders. Config: `~/.config/nono/profiles/pi-dev.json`, `~/.config/agent-safehouse/`, `~/.aliases`.
- Under nono, use `zkubectl` for Kubernetes, never plain `kubectl` (it has no credentials there). zkubectl is mediated: reads run directly, mutations, `exec`, `port-forward` and secret reads ask me in the terminal, login and `cluster-access` are blocked (I run them on the host). A denied call is my decision — don't retry it another way.
- `mem --help` searches past agent sessions (Claude Code, Pi, Codex, OpenCode) — use `mem search --json "<query>"` to find prior conversations, `mem view <session-id>` to read them.
- Never poll a spawned subagent (`sleep` loops, repeated status checks) — it messages you when done; just end your turn. And don't build while a child builds in the same checkout: you'll collide over `target/`.
- Google Workspace (Chat, Gmail, Drive, Calendar, Docs) is configured as an MCP server: use the `mcp__google_workspace__google_mcp_*` tools (discover via codemode `searchTools`). Do not use `workspace-cli` — its remote host no longer resolves. Never start a local `workspace-mcp` server — it has no OAuth client secrets and will send you down a dead-end interactive consent flow. Do not pass `user_google_email`; the account comes from the MCP auth.
- Google Chat: `search_messages` is weak (no real full-text history search). To read a thread linked as `chat.google.com/room/<SPACE>/<THREAD>/<MSG>`, call `mcp__google_workspace__google_mcp_get_messages` with `space_id: "spaces/<SPACE>"`, `page_size: 100`, `order_by: "createTime asc"`, `message_filter: "thread.name = spaces/<SPACE>/threads/<THREAD>"`. Attachments: `mcp__google_workspace__google_mcp_download_chat_attachment`.

### Java / JDK (mise)
- Java is managed by `mise` (not asdf). Non-login shells don't have JAVA_HOME set, so `./mvnw`/`./gradlew` fail with "Unable to locate a Java Runtime".
- Fix: `export JAVA_HOME="$(mise where java <version>)"` before the build, e.g. `export JAVA_HOME="$(mise where java 21.0.2)"` (match the repo's mise/`.tool-versions` pin).

### CLI gotchas
- `rg`: ripgrep recurses by default — never add a `-r`-style flag for that. `-r`/`--replace` consumes the next token as a replacement string and rewrites matches (e.g. `rg -rln "pat"` becomes `--replace=ln` and prints garbage). Use `-l` for "files with matches".
- `rg`/Grep "No matches" can be a false negative (`.gitignore`/`.ignore`, binary/NUL files, symlinks). Never conclude code doesn't exist from an empty result in a repo you know contains it — recheck with `rg -uu "pat"` first.
- Use `rg -F` for literal strings containing `.`, `(`, `{`, `[`, `*` (e.g. `rg -F "User.findOne({id})"`); use regex mode only when you actually want a pattern.
- Prefer native `rg` flags over pipes: `-t kotlin`/`-t java`/`--glob` to filter, `-l` files-only, `-c` counts, `-C 2 -n` for context+line numbers. Avoid `rg | grep | awk` chains.
- awk here is macOS BSD awk (no `gawk`); avoid GNU-only features (`gensub`, `--version`). Prefer structured queries (`jq`, `yq`, `xmlstarlet`) over hand-rolled awk range-matching for specific JSON/YAML nodes.
- `ps`/`top` always fail in Seatbelt sandboxes (setuid binaries) — don't debug it. Use `pgrep -l -f`, `lsof -nP -c`, `kill`/`pkill`; host processes are only visible with safehouse `--enable=process-control`.

## Wiki
- A curated personal wiki lives at `~/jcloud/org/wiki/` — domain (Zalando purchasing/orders) + engineering knowledge that compounds across sessions.
- For cross-service or domain questions, consult `~/jcloud/org/wiki/index.md` first; search specifics with `rg` in that directory.
- Never write to the wiki directly — mutations only go through the wiki skill.
