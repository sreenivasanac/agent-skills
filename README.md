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

[`AGENTS.md`](AGENTS.md) is my global instruction file with personal paths, accounts and servers replaced by `<placeholders>`.

## Install

Copy or symlink a skill folder into the folder your agent reads skills from:

```bash
git clone https://github.com/sreenivasanac/agent-skills.git
ln -s "$PWD/agent-skills/skills/macos-app" ~/.claude/skills/macos-app
```

Codex reads `~/.codex/skills`, Factory `~/.factory/skills`. For `AGENTS.md`, copy it to `~/.agents/AGENTS.md`, fill in the placeholders, and import it from `~/.claude/CLAUDE.md` with `@~/.agents/AGENTS.md`.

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

## Credits and licence

`avoid-slop` adapts Hardik Pandya's [Stop Slop](https://github.com/hardikpandya/stop-slop) (MIT). Everything here is MIT licensed; see [LICENSE](LICENSE).
