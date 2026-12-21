# Design

> **Status**: APPROVED
> **Requires**: `specs/requirements.md` APPROVED
> **Last updated**: 2026-12-21

______________________________________________________________________

## Architecture Overview

The project is structured as a mono-repo of individual skill packages. Each skill is self-contained under `plugins/` and contains its own logic, templates, and installation scripts.

## Components

### Component 1: sdd-project-init

- **Responsibility**: Scaffolds new projects with Spec-Driven Development files.
- **Interface**: Bash script (`create-project.sh`) called by AI agent.
- **Dependencies**: Bash, Git.

### Component 2: python-lint-fix

- **Responsibility**: Runs Ruff, mdformat, and markdownlint to fix and verify code.
- **Interface**: Bash script (`lint-fix.sh`).
- **Dependencies**: `uv`, `node`, `npm`.

## Key Decisions (ADRs)

### Decision 1: Use SDD Gates

- **Context**: AI agents often start coding too early without understanding the full requirement.
- **Decision**: We enforce `AGENTS.md` gates where agents must check requirements and design status before writing code.
- **Rationale**: Reduces rework and ensures alignment with user intent.

### Decision 2: Dynamic Path Support

- **Context**: Different AI runners use different base directories for skills (e.g., `~/.claude` vs. `~/.agents`). Internal path references in markdown and JSON files must be valid for the skill to work.
- **Decision**: Installation scripts (`install.sh`) perform automated base directory detection and path patching using `perl` upon installation.
- **Rationale**: Decouples the source files from a specific runner's directory structure, allowing the same plugin code to work in multiple environments without manual configuration.

### Decision 3: Full Modern (Skills-Only) Pattern

- **Context**: AI CLI runners are moving toward autonomous "Skills" that the model activates based on intent, rather than manual slash commands. Claude Code has deprecated the global `commands/` folder.
- **Decision**: All plugins must follow the **Full Modern (Skills-Only)** pattern defined in `docs/unified-plugin-model.md`. This installs all components (expertise, commands, tools) into a self-contained package under `skills/<name>/` and eliminates global `commands/` shims.
- **Rationale**: Future-proofs the architecture, provides a cleaner UX by relying on natural language intent, and ensures atomic management of skills across all major runners (Claude, Gemini, Copilot).

### Decision 4: `~/.agents/skills` Is the Canonical Install Location

- **Context**: Decision 2 picked the base directory by detection (`~/.claude` or `~/.agents`), so the install location differed per machine. Skills were also installed by hand, so `~/.agents/skills`, `~/.claude/skills` and `~/.gemini/skills` drifted apart. The `ck` marketplace plugin can install the same skills into Claude a second time.
- **Decision**: A correct install puts each skill in `~/.agents/skills/<name>/`. This amends Decision 2: the base is no longer detected.
  - Each tool skills directory gets a per-skill symlink `<tool>/skills/<name> -> ~/.agents/skills/<name>`, unless the tool reads `~/.agents/skills/` natively. The installer never replaces a tool's whole skills directory.
  - For Claude Code, `~/.agents/skills` is the canonical channel. The marketplace stays available for other users, but one machine never uses both, because that loads each skill twice.
  - The installer copies by default. `--link` symlinks to the repo checkout for skill development.
  - A skill directory is self-contained. Scripts and templates resolve from the skill's own directory, never from a repo-relative path.
- **Alternatives rejected**: a whole-directory symlink `~/.claude/skills -> ~/.agents/skills` (breaks when `~/.claude/skills` already holds other skills); marketplace as the Claude channel (keeps two install paths per tool); dropping the marketplace (breaks existing users); always symlink (installed skills break when the checkout moves or is on a broken branch).
- **Confirmed by**: the user, 2026-11-03. Nothing is reinstalled until the task is done.

### Decision 5: Maintain skills at their source

- **Context**: Installed copies can be overwritten. A Git checkout alone does not establish who owns a skill.
- **Decision**: Use `ck-skills` for owned skills, approved third-party customizations and sanitized cross-project corrections. Keep project skills and bindings in their project. Keep `skill-correction` as an issue label and log workflow, not a separate skill.
- **Third-party skills**: Prefer upstream contributions. Only vendor a selected skill when a reusable change warrants ongoing maintenance and its license permits redistribution. Keep the pinned source, license, notices and local changes together under `plugins/upstream/skills/<name>/`. Follow the [skill review procedure](../plugins/ck/skills/skill-review/SKILL.md) for imports and updates.
- **Alternatives rejected**: Patching installs loses fixes on upgrade. Nested clones and bulk imports obscure ownership or add maintenance without a specific need. Decision 4 still governs installation, including per-skill development links.
- **Confirmed by**: the user, 2026-12-21. No third-party import or change to installed links is authorized by this decision alone.

## Testing Strategy

- Unit tests using `BATS` for bash scripts.
- Verification runs of skills on sample projects.
- What is explicitly NOT tested: The AI models themselves.

______________________________________________________________________

_Approval required before editing `specs/tasks.md`_
