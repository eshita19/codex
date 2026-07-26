# Codex

## Agents.md
 - ⁠AGENTS.md is a simple markdown file placed in a project's root folder to guide AI coding assistants. While a README.md is written for humans, an AGENTS.md file acts as a manual for machine agents, telling them how to build, test, and style code within that specific repository

### Template

#### Project Overview
- **Name:** [Project Name]
- **Description:** [1-2 sentences on what this project does]
- **Tech Stack:** [Languages, frameworks, core libraries]

#### Build & Development Commands
- **Install:** `[e.g., npm install]`
- **Run/Dev:** `[e.g., npm run dev]`
- **Test:** `[e.g., npm test]`
- **Build:** `[e.g., npm run build]`

#### Code Style & Guidelines
- Follow existing patterns and file layouts.
- Use explicit types and error handling.
- Keep components small and modular.

#### Available Skills
- Refer to local task-specific skills inside `.github/skills/` or `.claude/skills/` when performing specialized workflows.

## skills.md   
- Skills extends Codex capabilities by giving it access to specialized knowledge and workflows.
- Codex loads skills dynamically to improve performance on specialized tasks.
- Each skill md at the top has a metadata which describes what that skill does. This includes name and description.
- Skills help in reducing the Codex's context window(Memory) overload. Stable guides, templates, and domain logic live inside modular skill bundles rather than permanent system files like AGENTS.md, preventing repetitive token waste.

  #### SKills template
  ---
name: your-skill-name
description: Clear trigger explanation telling Codex when to activate this skill.
---

# Role
Define the persona or operational mode Codex should adopt.

# Task
Provide the concrete, measurable objective and step-by-step instructions.

# Constraints
List strict boundaries, rules, or things the agent must avoid doing.

# Output Format
Specify exact expected outputs, templates, or file structures.




