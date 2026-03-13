# Databricks Claude Code Skills

A curated collection of Claude Code skills for Databricks workflows. Each skill provides specialized guidance, design patterns, and reference materials that Claude Code can invoke to deliver higher-quality results for Databricks-related tasks.

## Skills

| Skill | Description | Invoke |
|-------|-------------|--------|
| [databricks-apps-frontend-design](skills/databricks-apps-frontend-design/) | Production-grade frontend design for Databricks Apps (APX/FastAPI+React). Premium dark themes, cinematic animations, D3.js visualizations, glass-morphism, and Korean-optimized typography. | `/databricks-apps-frontend-design` |

## Repository Structure

```
databricks_skills/
  README.md                          # This file
  skills/
    <skill-name>/
      SKILL.md                       # Skill definition (frontmatter + instructions)
      references/                    # Supporting reference materials
        *.md
```

## Usage

### Install a skill as a Claude Code plugin

```bash
claude plugin add <skill-name>@experimental
```

### Or copy into your own plugin

1. Copy the desired `skills/<skill-name>/` directory into your plugin's `skills/` folder.
2. Register the skill in your `plugin.json` if needed.
3. The skill and its references will be available to Claude Code.

## Contributing

To add a new skill:

1. Create a new directory under `skills/` matching your skill name.
2. Add a `SKILL.md` with YAML frontmatter (`name`, `description`) and the full skill body.
3. Place any supporting references in a `references/` subdirectory.
4. Update the skills table in this README.
