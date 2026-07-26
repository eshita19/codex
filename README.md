# Codex

## Agents.md
 - ⁠AGENTS.md is a simple markdown file placed in a project's root folder to guide AI coding assistants. While a README.md is written for humans, an AGENTS.md file acts as a manual for machine agents, telling them how to build, test, and style code within that specific repository


## skills.md   
- Skills extends Codex capabilities by giving it access to specialized knowledge and workflows.
- Codex loads skills dynamically to improve performance on specialized tasks.
- Each skill md at the top has a metadata which describes what that skill does. This includes name and description.
- Skills help in reducing the Codex's context window(Memory) overload. Stable guides, templates, and domain logic live inside modular skill bundles rather than permanent system files like AGENTS.md, preventing repetitive token waste.

