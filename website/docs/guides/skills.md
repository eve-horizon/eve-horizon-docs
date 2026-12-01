---
title: Skills & Skill Packs
description: Install, create, and manage agent skills and skill packs for portable agent capabilities.
sidebar_position: 5
---

# Skills & Skill Packs

Skills are portable instructions that tell agents how to perform specialized tasks. They follow Anthropic's SKILL.md format — a markdown file with frontmatter metadata and imperative instructions. Skill packs bundle related skills for distribution.

Eve has two kinds of skills. **Runtime skills** are AgentPacks declared under `x-eve.packs` in the manifest: by default they are the skills agents get inside Eve jobs, and Eve puts them in place before any hook runs. **Developer skills** are for the coding agent you work with in a local checkout: `eve skills install` installs the manifest's packs plus the sources listed in a root `skills.txt`.

## What are skills?

A skill is a directory containing a `SKILL.md` file and optional bundled resources. Skills use progressive disclosure — metadata is always available, instructions load when the skill is invoked, and resources load on demand.

```
my-skill/
├── SKILL.md           # Instructions (required)
├── references/        # Detailed documentation (on demand)
├── scripts/           # Executable utilities (via CLI)
└── assets/            # Templates, images (used by scripts)
```

When an agent needs a capability, it reads the skill with `skill read <skill-name>`, which outputs the SKILL.md content and the base directory path for resolving bundled resources.

## Directory structure

Skills are installed into two mirrored locations — one universal, one Claude-specific:

```
your-repo/
├── skillpacks/              # Tracked skill sources (committed)
│   └── my-pack/
│       └── pr-review/
│           ├── SKILL.md
│           └── references/
├── skills.txt               # Legacy manifest of skill sources
├── .agents/
│   └── skills/              # Installed skills (gitignored)
├── .claude/
│   └── skills -> ../.agents/skills  # Symlink (gitignored)
└── .gitignore
```

The key distinction: skill **sources** (under `skillpacks/` or in a remote repo) are tracked in version control. Skill **installations** (under `.agents/skills/`) are gitignored and regenerated on clone.

```gitignore
.agents/skills/
.claude/skills
```

## SKILL.md format

Every skill starts with YAML frontmatter followed by markdown instructions.

```markdown
---
name: my-skill
description: Brief description of what this skill does
---

# My Skill

Instructions in imperative form (not second-person).

## When to Use

Load this skill when the user asks about X or when Y condition applies.

## Instructions

To accomplish X:
1. Check the configuration in `config/`
2. Apply the standard patterns from references/patterns.md
3. Validate the output

## References

- `references/patterns.md` - Standard patterns to apply
```

### Frontmatter fields

| Field | Required | Description |
|-------|----------|-------------|
| `name` | Yes | Hyphen-case identifier (e.g., `my-skill`) |
| `description` | Yes | One to two sentence summary |

### Writing guidelines

- **Imperative form:** Write "To do X, execute Y" rather than "You should execute Y."
- **Size limit:** Keep SKILL.md under 5,000 words. Move detailed documentation to `references/`.
- **Trigger phrases:** Include a "When to Use" section so agents know when to load the skill.
- **Resource references:** Point to files in `references/`, `scripts/`, or `assets/` using relative paths.

## Bundled resources

Skills can include supporting files alongside the SKILL.md:

| Directory | Purpose | Loading behavior |
|-----------|---------|-----------------|
| `references/` | Detailed documentation, guides, examples | Loaded on demand when referenced |
| `scripts/` | Executable utilities and automation | Never loaded into context (executed via CLI) |
| `assets/` | Templates, images, configuration files | Never loaded into context (used by scripts) |

Resources keep the SKILL.md concise. An agent reads the skill instructions first, then loads specific reference files only when needed — minimizing context window usage.

## Installing skills

### Via skills.txt (repo manifest)

The `skills.txt` file lists one skill source per line. Sources can be local paths, Git URLs, or `org/repo` identifiers.

```txt
# Local skills (use explicit path prefixes)
./skillpacks/my-pack/my-skill
./skillpacks/my-pack/*

# Remote sources
https://github.com/eve-horizon/eve-skillpacks
git@github.com:org/private-skills
```

:::note
Always use explicit path prefixes (`./`, `../`, `/`, or `~`) for local paths. Bare paths like `skillpacks/my-pack` are ambiguous and may be interpreted as `org/repo` identifiers.
:::

Install with:

```bash
eve skills install
```

This reads `skills.txt`, installs each source into `.agents/skills/`, and symlinks `.claude/skills` to `.agents/skills/` when possible.
Re-run `eve skills install` periodically to refresh from updated published packs.

### Via AgentPacks (preferred)

AgentPacks are declared in the manifest under `x-eve.packs` and resolved into a lockfile at `.eve/packs.lock.yaml`. This is the preferred path because it provides reproducible resolution and integrates with the broader agent configuration sync.

```yaml
x-eve:
  packs:
    # Local pack: skills at packs/my-pack/skills/<name>/SKILL.md
    - source: ./packs/my-pack

    # Remote pack (ref required)
    - source: eve-horizon/eve-software-factory
      ref: 0123456789abcdef0123456789abcdef01234567
```

Remote sources require a 40-character SHA in the `ref` field. A pack keeps its skills under a `skills/` directory (`skills/<name>/SKILL.md`); Eve does not look for skills anywhere else in the pack.

Packs are resolved during `eve project sync`, which reads the manifest, resolves all pack sources, and writes `.eve/packs.lock.yaml`. Commit the lockfile with the manifest: jobs need it to use remote packs.

### In Eve jobs: fast starts

Skills should cost a job almost nothing. Before any hook runs, Eve links (or copies) the job's runtime skills into `.agents/skills/` from files already in the checkout. To keep it that way:

1. **Declare what jobs need as AgentPacks** in `.eve/manifest.yaml` (`x-eve.packs`) and commit `.eve/packs.lock.yaml` (`eve project sync` writes it). In the default `skill_mode: runtime`, a fresh workspace gets exactly these packs (a reused one also keeps skills from earlier runs). A pack keeps each skill at `skills/<name>/SKILL.md`; the simplest is a local pack in the repo (`- source: ./packs/my-pack`).
2. **Vendor remote packs.** Run `eve skills materialize manifest` and commit `.eve/materialized-skills/`. Jobs read that copy and never fetch; a remote pack that is not vendored fails the job with a message saying to vendor it. Re-run after changing a pack's `ref`.
3. **Never install skills in `.eve/hooks/on-clone.sh` or in a job.** `eve skills install` is the developer command: it re-resolves every source, fetches remote ones and installs each through the `skills` CLI. In a sandboxed runner that adds 15 seconds or more to every job before the agent starts.
4. **Keep `skills.txt` for developers.** Remote `skills.txt` sources (such as `eve-horizon/eve-skillpacks`) never reach jobs; local ones reach jobs only in `skill_mode: software-engineering`. eve-skillpacks keeps its skills outside a `skills/` directory, so it cannot be used as a pack: to give jobs one of its skills, copy it into a local pack (`packs/<pack>/skills/<name>/`).
5. **Tell agents.** If `AGENTS.md` says "run `eve skills install` first", add "in an Eve job (`EVE_JOB_ID` is set) skip it: the job's skills are already in `.agents/skills/`, and `skills.txt` skills are not there".

The on-clone hook can then do other setup, or just report:

```bash
#!/usr/bin/env bash
set -euo pipefail

echo "[on-clone] Skills already materialized by runtime"
```

Each job logs a `skills_materialized` event (shown by `eve job follow`) with how many runtime skills it got and how long that took.

## Creating a custom skill

### Step 1 — Create the skill directory

```bash
mkdir -p skillpacks/my-pack/my-skill
```

### Step 2 — Write the SKILL.md

```bash
cat > skillpacks/my-pack/my-skill/SKILL.md << 'EOF'
---
name: my-skill
description: Handles code review with project-specific conventions
---

# My Skill

To perform a code review:
1. Check the diff against patterns in references/conventions.md
2. Verify test coverage for changed functions
3. Flag any security concerns using the checklist in references/security.md

## When to Use

Load this skill when reviewing pull requests or code changes.

## References

- `references/conventions.md` - Project coding conventions
- `references/security.md` - Security review checklist
EOF
```

### Step 3 — Add reference files (optional)

```bash
mkdir -p skillpacks/my-pack/my-skill/references
# Add your reference documentation
```

### Step 4 — Register and install

For `skills.txt`:

```bash
echo './skillpacks/my-pack/*' >> skills.txt
eve skills install
```

For AgentPacks, the skill must sit under the pack's `skills/` directory (for example `packs/my-pack/skills/my-skill/SKILL.md`). Add the pack to your manifest, then run `eve project sync` and commit `.eve/packs.lock.yaml`:

```yaml
x-eve:
  packs:
    - source: ./packs/my-pack
```

### Step 5 — Commit the source

```bash
git add skillpacks/my-pack skills.txt
git commit -m "Add my-skill for code review"
```

## Skill packs

Skill packs are directories containing multiple related skills grouped by domain. Think of them as packages — a way to bundle and distribute coherent sets of capabilities.

### Pack structure

```
my-pack/
├── README.md            # Pack description and audience
├── skill-one/
│   ├── SKILL.md
│   └── references/
├── skill-two/
│   ├── SKILL.md
│   └── scripts/
└── skill-three/
    └── SKILL.md
```

Each subdirectory containing a `SKILL.md` is an individual skill. The skill name comes from the directory name — `skill-one/` becomes the skill `skill-one`.

This layout works with `skills.txt` globs. A pack used in `x-eve.packs` keeps its skills under a `skills/` directory instead (`my-pack/skills/skill-one/SKILL.md`).

### Creating your own pack

1. Create the pack directory with a README documenting its purpose and included skills.
2. Add skill subdirectories, each with a SKILL.md and optional resources.
3. Reference the pack in `skills.txt` (with a glob) or in `x-eve.packs`.

```bash
# Create the pack
mkdir -p skillpacks/team-standards

# Add skills
mkdir -p skillpacks/team-standards/api-design
mkdir -p skillpacks/team-standards/testing-conventions

# Write SKILL.md files for each skill
# ...

# Install all skills in the pack
echo './skillpacks/team-standards/*' >> skills.txt
eve skills install
```

### Glob patterns in skills.txt

| Pattern | Behavior |
|---------|----------|
| `./path/*` | All direct child directories with SKILL.md |
| `./path/**` | Recursive — all nested directories with SKILL.md |
| `./path/skill` | Single specific skill |

## Official packs

Eve publishes three public skill packs in the [eve-skillpacks](https://github.com/eve-horizon/eve-skillpacks) repository:

### eve-work

Skills for productive work using Eve Horizon patterns. Includes orchestration, job lifecycle management, job debugging, skill distillation, agent memory, and platform documentation.

**Who should use it:** Anyone using Eve Horizon for knowledge work — software engineering, research, writing, or other domains.

### eve-se

Skills for working with the Eve Horizon platform. Includes project bootstrap, CLI primitives, manifest authoring, auth and secrets, local dev loop, deploy debugging, pipelines and workflows, troubleshooting, and repo upkeep.

**Who should use it:** Teams building applications on Eve Horizon.

### eve-design

Skills for architectural thinking on Eve Horizon. Includes agent-native design principles, full-stack app design, and agentic app design.

**Who should use it:** Anyone designing applications, APIs, or agent systems on Eve Horizon. The three skills form a progression — principles, then PaaS architecture, then agentic architecture.

Install all official packs at once by adding this line to `skills.txt`:

```txt
https://github.com/eve-horizon/eve-skillpacks
```

Or install selectively by cloning the repo and referencing specific packs or skills.

These are developer skills: Eve jobs do not get them. See [In Eve jobs: fast starts](#in-eve-jobs-fast-starts) to give a job one of these skills.

## AgentPacks via manifest

AgentPacks are the preferred way to manage skills in production. They integrate skill resolution with agent configuration, provide lockfile-based reproducibility, and support per-pack agent targeting.

```yaml
x-eve:
  # Which agents should receive installed skills
  install_agents: [claude-code, codex, gemini-cli]

  packs:
    # Local pack
    - source: ./packs/my-pack

    # Remote pack (pinned to commit)
    - source: eve-horizon/eve-software-factory
      ref: 0123456789abcdef0123456789abcdef01234567

    # Per-pack agent targeting
    - source: ./packs/claude-only
      install_agents: [claude-code]
```

### Source formats

| Format | Example |
|--------|---------|
| Local path | `./packs/my-pack` |
| GitHub shorthand | `eve-horizon/eve-software-factory` |
| GitHub prefixed | `github:eve-horizon/eve-software-factory` |
| HTTPS URL | `https://github.com/org/private-pack` |
| Git URL | `git@github.com:org/private-pack` |

Write GitHub sources as `org/repo` or a full URL. Do not write `github.com/org/repo` without `https://`: Eve reads it as `org/repo` shorthand and resolves the wrong address.

Remote sources require a `ref` field with a 40-character SHA. This ensures every team member and every CI run resolves the exact same skill versions.

### Lockfile

When you run `eve project sync`, the resolver reads `x-eve.packs`, fetches each source, and writes `.eve/packs.lock.yaml`. The lockfile records each pack's id, source and resolved commit SHA. Subsequent installs use the lockfile for deterministic resolution. Commit it with the manifest.

Check lockfile state and drift:

```bash
eve packs status
eve packs resolve --dry-run
```

## Migrating from skills.txt to AgentPacks

To move skills that jobs need into AgentPacks, `eve migrate skills-to-packs` prints a starting `x-eve.packs` fragment from your `skills.txt`:

```bash
eve migrate skills-to-packs
```

Keep only entries that are real packs: sources that keep each skill at `skills/<name>/SKILL.md`, with a 40-character `ref` for remote ones. Repositories that keep skills elsewhere, such as `eve-horizon/eve-skillpacks`, cannot be packs; leave them in `skills.txt` for developers and copy any skill jobs need into a local pack. Then run `eve project sync`, vendor remote packs (`eve skills materialize manifest`), and keep `skills.txt` for developer skills.

## Search priority and shadowing

When an agent reads a skill, the skills CLI searches these locations in order (first match wins):

1. `./.agents/skills/` — project universal
2. `~/.agents/skills/` — global universal
3. `./.claude/skills/` — project Claude-specific
4. `~/.claude/skills/` — global Claude-specific

Project skills shadow global skills with the same name. This means you can install a global skill pack for general use and override specific skills at the project level when you need project-specific behavior.

## What's next?

Configure agents and teams to use your skills: [Agents & Teams](./agents-and-teams.md)
