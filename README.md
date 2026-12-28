<img src="assets/brand/tavi.svg" width="76" alt="Tavi" />

# Tavi Skills

[Aperfold](https://aperfold.vercel.app) maintains **102 agent skills** across 10 categories for [Tavi Desktop](https://github.com/mibuchik/tavi-desktop) and [Tavi Code](https://github.com/mibuchik/tavi-code).

Browse the [skills directory](skills/) or start with [Skill Router](skills/skill-router/SKILL.md). It helps Tavi choose relevant skills for a request, plan changes, and verify the result.

## Using the registry

Refresh the skills marketplace in Tavi Desktop to see the latest catalog. Each skill has a `skills/<id>/SKILL.md` file and may include scripts or reference material. Review those files before installing a skill.

Clients can fetch [marketplace.json](https://raw.githubusercontent.com/mibuchik/tavi-skills/main/marketplace.json) and use each entry’s `path` and `files` to download just that skill. Check the byte count and SHA-256 of every file against the [manifest](marketplace.json) before installation.

## Categories

| Category | ID | Skills |
| --- | --- | ---: |
| Engineering & Architecture | `engineering` | 10 |
| Debugging, QA & Testing | `debugging-qa` | 10 |
| Frontend & UI/UX | `frontend-ui` | 11 |
| Backend, APIs & Databases | `backend-db` | 10 |
| AI, LLMs & Agents | `ai-agents` | 10 |
| Linux, DevOps & Infra | `devops-linux` | 11 |
| Security & Auditing | `security` | 10 |
| Data, Python & Systems | `data-systems` | 10 |
| GameDev, Minecraft & Media | `gamedev-media` | 10 |
| Product, Docs & Bots | `product-docs-bots` | 10 |

## Contributing a skill

1. Create `skills/<id>/SKILL.md`. Use the directory name as the skill name. Begin with YAML front matter and follow it with instructions.

   ```yaml
   ---
   name: my-skill
   description: Explain the task this skill handles and when to use it.
   category: engineering
   tags: [code, review]
   version: 1.0.0
   ---
   ```

2. Run `python3 scripts/build_manifest.py` from the repository root to validate the registry and regenerate the index.
3. Review the diff and include the updated `marketplace.json` with your changes.
