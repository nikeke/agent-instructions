# Agent instructions

Personal instructions and reusable skills for Codex CLI and GitHub Copilot CLI.

## Layout

- `codex/AGENTS.md` contains the Codex user instructions.
- `codex/skills/` contains Codex skills.
- `copilot/copilot-instructions.md` contains the adapted Copilot CLI instructions.
- `copilot/skills/` contains Copilot-specific skills and symlinks to reusable Codex skills.

Keep shared skill content in one location and use symlinks rather than duplicate it. Copilot's `tails-network` skill currently links to the Codex version.

## Install

Run these commands from the repository root after confirming that the destination files and skill directories do not already exist:

```bash
repo="$PWD"
mkdir -p ~/.codex/skills ~/.copilot/skills

ln -s "$repo/codex/AGENTS.md" ~/.codex/AGENTS.md
ln -s "$repo/codex/skills/coordinate-agents" ~/.codex/skills/coordinate-agents
ln -s "$repo/codex/skills/tails-network" ~/.codex/skills/tails-network

ln -s "$repo/copilot/copilot-instructions.md" ~/.copilot/copilot-instructions.md
ln -s "$repo/copilot/skills/coordinate-agents" ~/.copilot/skills/coordinate-agents
ln -s "$repo/copilot/skills/tails-network" ~/.copilot/skills/tails-network
```

## Maintenance

Adapt product-specific differences in the relevant client directory. Preserve relative symlinks inside `copilot/skills/`, and run `git diff --check` before committing. The repository has no build or test suite; confirm skill symlink targets and frontmatter directly.

## License

[MIT](LICENSE)
