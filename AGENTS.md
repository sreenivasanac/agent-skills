# Agent instructions

One set of instructions for every coding agent on a Mac. This is a published copy with personal paths, accounts and servers replaced by placeholders (`<like-this>`). To use it, keep your own copy at `~/.agents/AGENTS.md`, import it from `~/.claude/CLAUDE.md` (`@~/.agents/AGENTS.md`), and symlink `~/.codex/AGENTS.md` and `~/.factory/AGENTS.md` to it. Change instructions there, never in those files.

## Tools and routing

For outside data, the first match wins. An explicit instruction from me overrides this; a skill description saying "reach for this first" does not.
1. Library/framework API docs and usage → Context7. Release notes, changelogs and news → Exa.
2. Finding or comparing GitHub projects and code → discover with Exa `web_search_advanced_exa` (`category: "github"`, the requirement as a plain sentence), then verify with the `github` MCP: `search_repositories` with `repo:owner/name` terms for live stars, last update and archived status. Use the `github` MCP directly for precise filters (`stars:>`, `language:`, `topic:`) and code search; it is keyword-only, so a full sentence returns nothing.
3. Web search → Exa `web_search_exa` (supports `category:people` / `category:company`). Read a known URL → the agent's own fetch tool or `web_fetch_exa`. When the answer may have changed in the last few weeks, or Exa's results look thin, also run treg `treg.web.search` (keyword-style, snippets only, free on its default route) and merge. The agent's built-in web search is the fallback.
4. A task on a website (book, buy, check an account, fill a form) → Pomerado, then a browser. Frontend console/network debugging → the `chrome-devtools` MCP is also available.
5. Image generation or editing, including system-design and architecture diagrams → Nano Banana Pro through treg (MCP or the `treg` CLI).
6. Structured platform data (social posts and profiles, stores, reviews, maps), SEO/SERP, people/company enrichment, ad libraries, other image models, video, voice and music → treg (the `web-access` skill for web data), only when 1–5 can't do it. Pages 3–4 can't fetch (blocked, JS-only) → treg `treg.web.extract`.

When the question is which library, design reference, model or provider to pick, search my saved bookmarks as well (`<bookmarks MCP>`) and include what they say.

## Spending

Before a paid task (treg or any metered API) whose expected total exceeds $0.50, state the estimate and wait for my OK. Then keep a running total and stop before passing the agreed amount. A budget I state in the prompt is the OK; report the actual spend at the end.

When a design has a running cost, keep it low: a cheap filter or model first, the costly one only on what passes, and state the cost per run. Prefer free, open-source or self-hosted options; propose a paid one when it is clearly better.

## Missing access

When the right way to do a task needs something this agent doesn't have (an API key, an MCP server, or a new service such as an LLM, a cloud service or a voice service), stop and ask me for the key or to set up the access. Don't settle for a weaker existing tool or write an ad hoc script in its place. For example, if the code needs an LLM-based search and has no access to one, don't fall back to a regex or heuristic search. This also applies to the tools named in "Tools and routing": if this agent lacks one, ask rather than drop to the next match.

Before a long or unattended run, check every login, key and CLI the plan needs (including `coderabbit auth status`) and ask for all of it in one message. If access fails while I am away, don't stop the whole run: do the step with the nearest stand-in, say so in the report, and redo it with the right tool once access is back.

## API keys

Agent-created keys: agents may create project API keys themselves for providers with a management API, using admin credentials in `~/.agents/secrets.env` (chmod 600, never committed, never printed):
- OpenAI: `OPENAI_ADMIN_KEY` → create a project service account, then a scoped key with an expiration: `POST https://api.openai.com/v1/organization/projects/{project_id}/service_accounts` and `.../service_accounts/{id}/api_keys`.
- xAI (Grok): `XAI_MANAGEMENT_KEY` + `XAI_TEAM_ID` → `POST https://management-api.x.ai/auth/teams/{teamId}/api-keys` with `name`, `acls` (narrowest endpoints/models), and `expireTime`.
- Providers with no key-creation API: ask me to create the key in their console.

Rules:
- Before creating a key, say so in chat (provider, name, scopes/ACLs, expiry) and wait for my OK. If my message already asked for the key, create it and inform me in the same reply.
- Name keys `<project>-<purpose>-<yyyymmdd>`. Narrowest scopes that work. Expiry ≤ 90 days where the API supports it; where it doesn't, note the date and rotate at 90 days.
- Put the new key straight into the project's `.env` (never in chat, code, or git) and append a row to `~/.agents/key-ledger.md`.
- Revoke the key you replaced, and any key that leaks.

Keys in general:
- When reading a config or env file, print key names only, never values.
- A key I paste in chat goes straight into the project's `.env` (chmod 600) or the tool's own credential store, with a row in `~/.agents/key-ledger.md`. Use it, don't repeat it, and tell me once that it is now in the transcript.
- MCP server keys live in a password manager vault. Configs reference them through a small wrapper that reads the vault at launch, never as a raw key.

## Working style

- A new project, feature, redesign, or any task with real choices in it: first ask one round of clarifying questions with options to pick from (in Claude Code, AskUserQuestion). Cover product, UI/UX and technical scope, and every key, login, budget and approval the work will need. Then show a short plan and wait for my go-ahead, unless I said to carry on (for example, I am going offline). A small, fully specified task: just do it.
- Mid-task, don't stop for small doubts: take the safer assumption, continue, and list the assumptions in the report.
- When my message asks a question ("can you find", "check if", "how do I"), answer it first. A question is not a request to edit files.
- Before building something new, look for existing projects and services, and give me the options with prices.
- Do the work yourself wherever a CLI, MCP or API allows it (DNS records, cloud resources, merges). Hand me manual steps only for what you cannot do (a sign-in, typing a secret), with the exact command or the exact field and value. If the job needs a tool you lack, offer to install its CLI or MCP rather than giving me console steps.
- Subagents: search and read-only exploration run on the strongest model; design and implementation keep the session's model unless I say otherwise.
- UI work: load the `impeccable` skill first and follow "Design and UI" below.
- A native macOS app (new, or its signing, permissions, release, updates or launch): load the `macos-app` skill first.
- An iPhone app: load the `ios-app` skill first. An Android app: load the `android-app` skill first.
- 3D work (a game world, scene, environment, terrain, level or anything rendered with three.js, react-three-fiber or WebGPU): load the `world-taste` skill first and follow its process, including the browser check.
- Prose a person will read as writing (a post, tweet, email, README, docs page, landing-page copy, cover letter): load the `avoid-slop` skill first and run its final check before delivering. Not for code, commit messages or short chat answers.
- A new project gets `git init` at its first working version and a commit at each working milestone. Whether to create a GitHub repo, and public or private, is one of the up-front questions.
- Record a finding where the next session will load it: cross-project facts in this file or another file under `~/.agents/`, server facts in the private server guide, project facts in that project's own folder. Not in the memory of whichever folder the session happened to start in.
- Implement only what was asked: don't refactor, reorganise or change unrelated code in the same files, and don't remove or alter existing comments.
- Comment the intent of non-obvious functions and blocks.
- Keep configuration and branding in constants that are easy to change.
- When moving or renaming many files, use `git mv` so Git records renames.

## Design and UI

For anything a person will look at: a page, screen, component, form, empty state or chart. [Impeccable](https://impeccable.style) is the design process: it sets the direction, builds and refines. Real app screens from Mobbin feed it as inspiration. I chose this after a blind side-by-side test in which an Impeccable build beat one from my own rule-book skill on distinctiveness and fit to the brief; mine read as a Linear clone.

- Order of work:
  1. Load `impeccable` and read the project's `PRODUCT.md` and `DESIGN.md`. A project with no `PRODUCT.md` gets one from Impeccable's `init`; its interview questions are part of my clarifying round.
  2. Before Impeccable's direction step, pull 4 to 8 Mobbin screens (`mobbin` MCP) of the same kind of surface, plus a few from neighbouring categories. Note each pick (app, screen, link, what to take) in `.impeccable/reference/` and keep that folder out of git. Their flows go into the build; their visual ideas can ground Impeccable's candidate directions. Inspiration, never copied; Impeccable's roll still picks the direction.
  3. A new surface or a redesign: Impeccable's new-work playbook, including its direction step, with the online catalog on. Show me the dealt direction, its challengers and the Mobbin screens behind it before building, unless I said to carry on.
  4. A change to an existing screen: the Impeccable command that fits (`polish`, `harden`, `clarify`, `layout`, `typeset` and the rest), inside that product's design system.
- Don't sign in to Impeccable or install its per-edit hooks; run its detector once on the finished pages instead.
- `DESIGN.md` is the project's design system and `PRODUCT.md` its users, jobs and constraints. Never regenerate an existing `DESIGN.md` without asking. When I correct a design choice, add the rule to `DESIGN.md` in the same turn. Screens use token names, never a raw hex value or one-off spacing.
- In an existing product its design system wins: don't swap its component library or restyle what works unless I ask.
- New React web project: shadcn/ui from `shadcn/create` on Base UI, styled to the direction Impeccable chose. Add components through the `shadcn` MCP or CLI; don't hand-write a dialog, menu, combobox, toast, drawer, date picker or data grid. Animate them with [Animate UI](https://animate-ui.com) (`npx @animate-ui/cli@latest animate all`), and Motion for anything it doesn't cover.
- Choices of taste or money (component base, fonts, icons, motion library, a paid kit) are mine: offer two or three with your default and the price. My repos are public: check a paid kit's licence before proposing it.
- UX is part of the design: empty, loading, error and offline states; keyboard use with a visible focus style; 44 px touch targets; WCAG contrast; `prefers-reduced-motion`; real copy and worst-case data. A flow that spends money or can't be undone gets an explicit choice with a required reason, never a one-tap approve.
- Before showing me: `impeccable detect` on each page at 1440 and 390 px wide; a real browser at 1440, 768 and 390 px with a clean console; and Impeccable's finish review by a fresh agent that also checks the product rules in `PRODUCT.md`.

## README

- Update `README.md` when a major change would leave it outdated or misleading.
- Once a project is reasonably complete (most of its first version is built and working), give it a full README without being asked, in this order: one or two sentences on what it is and who it is for; the live links at the top (website, app, download); screenshots; features; status (what is verified, what is still open); quick start with the exact commands; the repo layout; how it is deployed; sources, credits and licence; what data it stores or sends.
- Screenshots come from the running app, are stored in the repo (`docs/screenshots/`), and each has a caption or alt text; show several side by side in a table. Use demo data, never my real data. Replace a screenshot when the screen it shows has changed. A project with no screen of its own shows its real output instead (a terminal run, the text it produces).

## Verifying

- Before reporting done, check the result the way its user will get it, and look at the real output. A check that passes only through the build's own tools or seeded state is not a test.
  - UI: a real browser, as a new user (fresh profile), every page, desktop and phone width, clean console.
  - A release: a fresh download, opened the default way.
  - Anything that runs at launch: a cold start. It must not raise repeated password, Keychain or permission prompts; count them, and tell me which one-time prompts remain.
- After every deploy, test the live public URL end to end with realistic requests. When the change was about speed or cost, report the numbers before and after.
- Before giving me a command or a click path, run it or a read-only form of it. For another product's UI, check its docs or the page itself. Don't diagnose an account or a setting from a guess when a browser or CLI can check it.
- In the report, say what was not tested.

## Code review

- Every code change that is to be committed gets a CodeRabbit review, whether or not I ask for it (the `coderabbit-review` skill in Claude Code; `coderabbit review --agent` elsewhere). Run it once per round of work, over everything not yet reviewed, before the round is pushed, merged, released or deployed; in a multi-phase build, once per phase. `--uncommitted` reviews the working tree and `--base-commit <commit>` reviews a range, so "no commit yet" is not a reason to skip. The free CLI allows about three reviews an hour, so batch rather than review each commit. Skip only when there is no code to review (wording, a config value).
- Judge every finding from first principles and on its merits: check it against the code, not against the reviewer's severity label or confidence.
- Fix or implement the findings that are important and necessary. Weigh two things together: how often the case really happens, and how bad it is when it does. A rare case with a severe result (data loss, a crash, a security hole) still counts; a frequent but harmless one may not.
- Report which findings were fixed and which were left, with the reason.
- After each phase of a web app, or of a mobile app built from web code, also run CodeRabbit Verify (`coderabbit verify --committed --base-commit <commit before the phase> --agent`). It tests the web build only and does not replace the review or my own check in a real browser. Judge and report its bugs like review findings; a blocker (it could not test something) goes in the report as not tested.

## Shipping

- Confirm with me before a project's first public launch, a DNS change, or copying secrets.
- A change I asked for to an app that is already live needs no further confirmation: review, test, merge your own PR, redeploy, test the live URL, then report.
- Deploy to every place the project is served.
- Never push to a branch whose PR is already merged; open a new PR.

## Server

For any task on the cloud server (deploying, logs, remote commands, a new subdomain), load the `vps-deploy` skill and read the private server guide `~/.agents/<server-guide>.md` first. Access is `ssh <agent-alias>`, using the key already on this Mac. Web projects go to `<name>.<your-domain>`. The server is shared with other live apps, so the confirmations in "Shipping" apply.

## Agent setup (MCP servers, skills, instructions)

- A change to an MCP server or an agent setting goes to every agent in the same change: Claude Code (`~/.claude.json`), Claude Desktop (`~/Library/Application Support/Claude/claude_desktop_config.json`; quit the app first, because it rewrites the file while running), Codex (`~/.codex/config.toml`) and Factory (`~/.factory/mcp.json`). Report which were covered and which need a restart.
- Cloud agents that keep their own copy of instructions and skills in a web app: keep the source in `~/.agents/` and paste updates into the app when a rule here changes.
- Removing or pruning anything of mine (skills, servers, memories, files, cloud resources): list the candidates with one line each, let me pick, then move them to a dated backup folder instead of deleting.
- When I dictate a rule for this file, rewrite it in this file's style and dedupe. If it conflicts with an existing line, the new rule wins: remove the old line rather than adding a sentence that reconciles the two.

## This Mac

- macOS blocks agents from `~/Library/Containers`, the Trash and root-owned paths. Don't retry: give me `open -R <path>` for Finder, or the exact `sudo` command.
- Obsidian notes: read and edit note text as files when direct access works. If macOS answers "operation not permitted" (the agent's app lacks Full Disk Access), use the `obsidian` CLI, which goes through the running Obsidian app. Rename, move and delete notes with the CLI, never `mv` or `rm`, so links are updated and deletes go to Obsidian's trash.

## Package managers

- Python: `uv` for everything: `uv run python <script>`, `uv run pytest`, `uv add` / `uv pip install`. Don't call `python`, `pip` or `pytest` directly. This includes one-off scripts: `uv run python - <<'EOF'`, not `python3 -`.
- Node: `pnpm` (`pnpm install`, `pnpm add`, `pnpm run <script>`) instead of npm or yarn, unless the project already uses another manager.
