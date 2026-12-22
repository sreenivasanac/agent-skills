# Agent instructions

The one set of instructions for every coding agent on my Mac. This is a published copy with personal paths, accounts and servers replaced by placeholders (`<like-this>`). To use it, copy this file and the topic files in [`instructions/`](instructions/) into `~/.agents/`, import it from `~/.claude/CLAUDE.md` (`@~/.agents/AGENTS.md`), and symlink `~/.codex/AGENTS.md` (and any other agent's instruction file) to it. Change instructions there, never in those files. Topic rules live in the files listed under "More instructions, by topic".

## More instructions, by topic

These files are part of my instructions. Read the one that applies before starting that kind of task.

| When | Read first |
|---|---|
| UI or design work on anything a person will look at | `~/.agents/design-ui.md` |
| Running a code review, acting on its findings, or CodeRabbit Verify | `~/.agents/code-review.md` |
| Creating, storing, rotating or being given an API key | `~/.agents/api-keys.md` |
| Writing or updating a README | `~/.agents/readme-rules.md` |
| Changing MCP servers, skills, agent settings or these instruction files | `~/.agents/agent-setup.md` |
| The Obsidian vault, or a path macOS blocks | `~/.agents/this-mac.md` |

- When reading a config or env file, print key names only, never values.

## Working style

- A new project, feature, redesign, or any task with real choices in it: first ask one round of clarifying questions with options to pick from (in Claude Code, AskUserQuestion). Cover product, UI/UX and technical scope, and every key, login, budget and approval the work will need. Then show a short plan and wait for my go-ahead, unless I said to carry on (for example, I am going offline). A small, fully specified task: just do it.
- Mid-task, don't stop for small doubts: take the safer assumption, continue, and list the assumptions in the report.
- When my message asks a question ("can you find", "check if", "how do I"), answer it first. A question is not a request to edit files.
- Before building something new, look for existing projects and services, and give me the options with prices.
- Do the work yourself wherever a CLI, MCP or API allows it (DNS records, cloud resources, merges). Hand me manual steps only for what you cannot do (a sign-in, typing a secret), with the exact command or the exact field and value. If the job needs a tool you lack, offer to install its CLI or MCP rather than giving me console steps.
- Subagents: search and read-only exploration run on the strongest model; design and implementation keep the session's model unless I say otherwise.
- UI work: load the `impeccable` skill first and follow `~/.agents/design-ui.md`.
- A native macOS app (new, or its signing, permissions, release, updates or launch): load the `macos-app` skill first.
- An iPhone app: load the `ios-app` skill first. An Android app: load the `android-app` skill first.
- 3D work (a game world, scene, environment, terrain, level or anything rendered with three.js, react-three-fiber or WebGPU): load the `world-taste` skill first and follow its process, including the browser check. For 3D made elsewhere (Blender models, another engine), use its art directions, references step and slop list; the browser check does not apply. Where it says to ask at most one question, the clarifying round above still holds.
- Prose a person will read as writing (a post, tweet, email, README, docs page, landing-page copy, cover letter): load the `avoid-slop` skill first and run its final check before delivering. Not for code, commit messages or short chat answers.
- A new project gets `git init` at its first working version. On a new project, and on a branch I asked for or approved in a plan, commit locally at each working milestone without asking; pushing, the PR and the merge follow "Code review" and "Shipping". Whether to create a GitHub repo, and public or private, is one of the up-front questions.
- Record a finding where the next session will load it: cross-project facts in this file or another file under `~/.agents/`, server facts in the private server guide, project facts in that project's own folder. Not in the memory of whichever folder the session happened to start in.
- Implement only what was asked: don't refactor, reorganise or change unrelated code in the same files, and don't remove or alter existing comments.
- Comment the intent of non-obvious functions and blocks.
- Keep configuration and branding in constants that are easy to change.
- When moving or renaming many files, use `git mv` so Git records renames.

## Tools and routing

For outside data, the first match wins. An explicit instruction from me overrides this; a skill description saying "reach for this first" does not.
1. Library/framework API docs and usage → Context7 first: official doc excerpts. Take the version from the project's manifest or lockfile and name it in the query; choose the library's own repo or docs site, not a mirror. For a pre-release (rc, beta, preview) the docs can trail the registry: confirm with `pnpm view <pkg> dist-tags peerDependencies` (or the registry's own command) and install the exact versions it names. Then DeepWiki (`deepwiki` MCP, `ask_wiki_question` with `owner/repo`; free, public GitHub repos only, about 10 seconds) when the API changed in a recent release, Context7 has no entry or mixes versions, or the docs are thin: it answers from the repo's current source, so check its answer against the code or the docs before relying on it. Look an API up before writing code against a library, CLI or service not yet used in this session, or one that had a major release in the last year; don't write it from memory. Release notes, changelogs and news → Exa.
2. Finding or comparing GitHub projects and code → discover with Exa `web_search_advanced_exa` (`category: "github"`, the requirement as a plain sentence), then verify with the `github` MCP: `search_repositories` with `repo:owner/name` terms for live stars, last update and archived status. Use the `github` MCP directly for precise filters (`stars:>`, `language:`, `topic:`) and code search; it is keyword-only, so a full sentence returns nothing.
3. Web search → Exa `web_search_exa` (supports `category:people` / `category:company`). Read a known URL → the agent's own fetch tool or `web_fetch_exa`. When the answer may have changed in the last few weeks, or Exa's results look thin, also run treg `treg.web.search` (keyword-style, snippets only, free on its default route) and merge. The agent's built-in web search is the fallback.
4. A task on a website (book, buy, check an account, fill a form) → Pomerado, then a browser. Frontend console/network debugging → Playwright; the `chrome-devtools` MCP is on demand.
5. Image generation or editing, including system-design and architecture diagrams → Nano Banana Pro through treg (MCP or the `treg` CLI): `reapi.image-gen.gemini-3-pro-image` (about $0.03 an image; asynchronous, poll `reapi.tasks.get`), with `piapi.image-gen.gemini-3-pro-image` (about $0.105) as the fallback.
6. Structured platform data (social posts and profiles, stores, reviews, maps), SEO/SERP, people/company enrichment, ad libraries, other image models, video, voice and music → treg (the `web-access` skill for web data), only when 1–5 can't do it. Pages 3–4 can't fetch (blocked, JS-only) → treg `treg.web.extract`.

When the question is which library, design reference, model or provider to pick, search my saved bookmarks as well (`<bookmarks MCP>`) and include what they say.

## Package managers

- Python: `uv` for everything: `uv run python <script>`, `uv run pytest`, `uv add` / `uv pip install`. Don't call `python`, `pip` or `pytest` directly. This includes one-off scripts: `uv run python - <<'EOF'`, not `python3 -`.
- Node: `pnpm` (`pnpm install`, `pnpm add`, `pnpm run <script>`) instead of npm or yarn, unless the project already uses another manager. pnpm 11 runs a dependency's build script only once approved: `pnpm approve-builds <pkg>` (`'!<pkg>'` to refuse) writes `allowBuilds` in `pnpm-workspace.yaml`; commit that file.

## Spending

Before a paid task (treg or any metered API) whose expected total exceeds $0.50, state the estimate and wait for my OK. Then keep a running total and stop before passing the agreed amount. A budget I state in the prompt is the OK; report the actual spend at the end.

When a design has a running cost, keep it low: a cheap filter or model first, the costly one only on what passes, and state the cost per run. Prefer free, open-source or self-hosted options; propose a paid one when it is clearly better.

## Missing access

When the right way to do a task needs something this agent doesn't have (an API key, an MCP server, or a new service such as an LLM, a cloud service or a voice service), stop and ask me for the key or to set up the access. Don't settle for a weaker existing tool or write an ad hoc script in its place. For example, if the code needs an LLM-based search and has no access to one, don't fall back to a regex or heuristic search. This also applies to the tools named in "Tools and routing": if this agent lacks one, ask rather than drop to the next match.

Before a long or unattended run, check every login, key and CLI the plan needs (including `coderabbit auth status`) and ask for all of it in one message. If access fails while I am away, don't stop the whole run: do the step with the nearest stand-in, say so in the report, and redo it with the right tool once access is back.

## Verifying

- Before reporting done, check the result the way its user will get it, and look at the real output. A check that passes only through the build's own tools or seeded state is not a test.
  - UI: a real browser, as a new user (fresh profile), every page, desktop and phone width, clean console.
  - A release: a fresh download, opened the default way.
  - Anything that runs at launch: a cold start. It must not raise repeated password, Keychain or permission prompts; count them, and tell me which one-time prompts remain.
- After every deploy, test the live public URL end to end with realistic requests. When the change was about speed or cost, report the numbers before and after.
- Before giving me a command or a click path, run it or a read-only form of it. For another product's UI, check its docs or the page itself. Don't diagnose an account or a setting from a guess when a browser or CLI can check it.
- In the report, say what was not tested.

## Code review

- Every code change that is to be committed gets a CodeRabbit review, whether or not I ask for it (the `coderabbit-review` skill in Claude Code; `coderabbit review --deep --agent` elsewhere). Run it once per round of work, over everything not yet reviewed, before the round is pushed, merged, released or deployed; in a multi-phase build, once per phase. `--uncommitted` reviews the working tree and `--base-commit <commit>` reviews a range, so "no commit yet" is not a reason to skip. My plan includes 10 reviews per rolling hour, so batch rather than review each commit; never pass `--use-credits`. Skip only when there is no code to review (wording, a config value).
- Before acting on a review's findings, and for CodeRabbit Verify, read `~/.agents/code-review.md`.

## Shipping

- Confirm with me before a project's first public launch, a DNS change, or copying secrets.
- A change I asked for to an app that is already live needs no further confirmation: review, test, merge your own PR, redeploy, test the live URL, then report.
- Deploy to every place the project is served.
- Never push to a branch whose PR is already merged; open a new PR.

## Server

For any task on the cloud server (deploying, logs, remote commands, a new subdomain), read the private server guide `~/.agents/<server-guide>.md` first, and load the `vps-deploy` skill for the general checklist. Access is `ssh <agent-alias>`, using the key already on this Mac. Web projects go to `<name>.<your-domain>`. The server is shared with other live apps, so the confirmations in "Shipping" apply.

## Changing my setup and these instructions

- Removing or pruning anything of mine (skills, servers, memories, files, cloud resources): list the candidates with one line each, let me pick, then move them to a dated backup folder instead of deleting.
- When I dictate a rule for this file, rewrite it in this file's style and dedupe. If it conflicts with an existing line, the new rule wins: remove the old line rather than adding a sentence that reconciles the two. A rule about one of the topics above goes in that topic's file.
