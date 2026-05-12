# Using Academic Research Guidelines with Cursor

This repository includes a committed Cursor project rule (`.cursor/rules/academic-research-guidelines.mdc`) so the same guidelines apply when you open the project in Cursor.

## How It Works

Cursor's [Project Rules](https://docs.cursor.com/context/rules-for-ai) let you define custom instructions that apply to specific projects. The rule file in this repository:

1. **Activates automatically** when you open this project in Cursor
2. **Applies to all AI interactions** in the project context
3. **Enforces the six principles**: Verify Before Stating, Precision Over Fluency, Surgical Assistance, Evidence-Driven Synthesis, Respect Scholarly Process, and Citation Integrity

## Using in Other Projects

To use these guidelines in your own research projects:

**Option 1: Copy the rule file**

```bash
# From your project root
curl -o .cursor/rules/academic-research-guidelines.mdc https://raw.githubusercontent.com/DansYU/academic-research-guidelines/main/.cursor/rules/academic-research-guidelines.mdc
```

**Option 2: Use as global Cursor rule**

1. Open Cursor Settings → Rules
2. Add the guidelines to your global user rules
3. They'll apply to all projects

**Option 3: Per-project setup**

1. Create `.cursor/rules/` in your project root
2. Copy `academic-research-guidelines.mdc` into it
3. The rule activates when you open that project

## Cursor vs Claude Code

| Feature | Cursor Rules | Claude Code Plugin |
|---------|--------------|-------------------|
| **Scope** | Project-specific | Cross-project skill |
| **Format** | `.mdc` files with YAML frontmatter | Plugin + SKILL.md |
| **Activation** | Automatic on project open | `/plugin install` |
| **Sharing** | Commit to repo | Plugin marketplace |
| **Best for** | Team consistency, version control | Personal workflow, reusable skills |

## Recommendation

**For research teams**: Commit the `.cursor/rules/academic-research-guidelines.mdc` file to your project repository. This ensures all team members use consistent guidelines.

**For individual researchers**: Install as a Claude Code plugin for cross-project availability, and optionally add the Cursor rule to frequently used research projects.

## Verification

The guidelines are working in Cursor if you see:

- AI asks for clarification before making assumptions about sources
- Citations include verifiable information (DOI, URL, or full reference)
- Language is precise: "suggests" rather than "proves" when appropriate
- The AI preserves your research framing and voice
- Uncertainty is explicitly surfaced rather than hidden

## Customization

Add project-specific research rules by editing the `.mdc` file or creating additional rule files:

```markdown
---
description: Project-specific research guidelines for [Your Project]
alwaysApply: true
---

# Additional Guidelines

- Use APA citation style
- Prioritize papers from the last 5 years
- Flag any claims requiring empirical verification
```