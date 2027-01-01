# Repository guidance

This is a content-only repository for Codex CLI and GitHub Copilot CLI user instructions and skills. It has no build or test suite.

## Layout

- `codex/AGENTS.md`: Codex user instructions.
- `codex/skills/`: Codex skills and shared skill content.
- `copilot/copilot-instructions.md`: Copilot CLI user instructions.
- `copilot/skills/`: Copilot-specific skills plus symlinks to reusable Codex skills.

## Editing

- Keep shared content in one source file and symlink it from the client that needs it. Do not copy a skill when a symlink is sufficient.
- Preserve each client’s product terminology, model IDs, reasoning levels, and pricing.
- Make direct, minimal changes to the instructions. Keep skills in `SKILL.md` frontmatter plus Markdown format.
- Preserve relative symlink targets so links continue to work when the repository is moved.
- Update `README.md` when the layout or installation steps change.

## Validation

- Run `git diff --check`.
- Verify links under `copilot/skills/` with `test -e` or `readlink`.
- Compare each Copilot adaptation with its Codex source when maintaining client-specific variants.

Follow the repository's commit conventions in the client instruction files.
