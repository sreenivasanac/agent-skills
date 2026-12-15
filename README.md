# Agent skills

The instructions and skills I give coding agents (Claude Code, Codex, Factory). Each skill is a checklist of traps hit while shipping real projects, written so an agent loads it before starting the same kind of work.

## Skills

| Skill | Load it when |
| --- | --- |
| [`macos-app`](skills/macos-app/SKILL.md) | Building, signing, testing, releasing or launching a native Mac app |
| [`ios-app`](skills/ios-app/SKILL.md) | Building and shipping an iPhone app |
| [`android-app`](skills/android-app/SKILL.md) | Building and shipping an Android app |
| [`vps-deploy`](skills/vps-deploy/SKILL.md) | Connecting to and deploying onto a small shared Linux server |
| [`avoid-slop`](skills/avoid-slop/SKILL.md) | Writing prose a person will read, without AI writing tells |

[`AGENTS.md`](AGENTS.md) is my global instruction file with personal paths, accounts and servers replaced by `<placeholders>`. It holds what every task needs and points to the topic files in [`instructions/`](instructions/):

| File | Covers |
| --- | --- |
| [`design-ui.md`](instructions/design-ui.md) | UI and design work: Impeccable as the process, Mobbin screens as inspiration, shadcn on Base UI with Animate UI, the checks before showing |
| [`code-review.md`](instructions/code-review.md) | CodeRabbit reviews, judging findings, CodeRabbit Verify |
| [`api-keys.md`](instructions/api-keys.md) | Creating, storing and rotating API keys |
| [`readme-rules.md`](instructions/readme-rules.md) | What a project README contains |
| [`agent-setup.md`](instructions/agent-setup.md) | Keeping MCP servers, skills and instructions in step across agents |
| [`this-mac.md`](instructions/this-mac.md) | Blocked macOS paths and the Obsidian vault |

The private server guide that `AGENTS.md` mentions is not published.

[t3-harness](https://github.com/sreenivasanac/t3-harness) is the multi-model coding workflow for T3 Code that runs these instructions step by step: plan, mockups, build, cross-vendor review, tests, PR and deploy.

## Install

Copy or symlink a skill folder into the folder your agent reads skills from:

```bash
git clone https://github.com/sreenivasanac/agent-skills.git
ln -s "$PWD/agent-skills/skills/macos-app" ~/.claude/skills/macos-app
```

Codex reads `~/.codex/skills`, Factory `~/.factory/skills`. For the instructions, copy `AGENTS.md` and the files in `instructions/` into `~/.agents/`, fill in the placeholders, and import `AGENTS.md` from `~/.claude/CLAUDE.md` with `@~/.agents/AGENTS.md`.

## Other skills I use

These belong to their authors; install them from the source:

- `impeccable` (my design process): [pbakaus/impeccable](https://github.com/pbakaus/impeccable)
- `shadcn`: [shadcn-ui/ui](https://github.com/shadcn-ui/ui)
- `animate`, `animate-expo`, `animation-performance`, `break-ui`, `fix-layout-shift`, `gestures`, `learn-taste`, `mobile-native`, `review-animations`, `write-swift`: [emilkowalski/skills](https://github.com/emilkowalski/skills)
- `vercel-react-best-practices`, `vercel-composition-patterns`, `vercel-react-native-skills`, `web-design-guidelines`: [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills)
- `api-design`: [affaan-m/ECC](https://github.com/affaan-m/ECC)
- `coderabbit-review`, `autofix`: [coderabbitai/skills](https://github.com/coderabbitai/skills)
- `anatomy`: [wheresryan22/anatomy](https://github.com/wheresryan22/anatomy)
- `anatomy-asset`: [Teddarific/skills](https://github.com/Teddarific/skills)
- `earshot`, `real-sound`: [Leonxlnx/earshot](https://github.com/Leonxlnx/earshot)
- `extract-taste`, `fixing-metadata`, `device-frames`, `photographing-software`, `filming-software`: [ibelick/skills](https://github.com/ibelick/skills)
- `diagnosing-bugs`, `tdd`, `writing-for-agents`: [mattpocock/skills](https://github.com/mattpocock/skills)
- `prove-it`: [DeadInternetStudios/100x-engineer-skill](https://github.com/DeadInternetStudios/100x-engineer-skill)
- `interrogate`, `blast-radius`, `correct`, `reflect` (adapted to my setup): [mariusflorescu/pstack-t3](https://github.com/mariusflorescu/pstack-t3)

## Credits and licence

`avoid-slop` adapts Hardik Pandya's [Stop Slop](https://github.com/hardikpandya/stop-slop) (MIT). Everything here is MIT licensed; see [LICENSE](LICENSE).
