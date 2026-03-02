---
name: save-to-obsidian
description: >
  Save conversation summaries and notes to the user's local Obsidian vault as
  well-formatted Obsidian Flavored Markdown. Use this skill whenever the user says
  "save to obsidian", "summarize for obsidian", "save this for later in obsidian",
  "capture this in obsidian", "note this in obsidian", or any variation that
  involves persisting conversation content to their Obsidian vault. Also trigger
  when the user mentions saving ideas, decisions, or findings from the current
  session to their notes, even if they just say "save this to my notes" or
  "save this for later".
---

# Save to Obsidian

Save conversation summaries and captured ideas to the user's Obsidian vault
under the `AI-GEN/` folder, keeping AI-generated content separate from
human-authored notes.

## Vault Configuration

The vault path is read from the `OBSIDIAN_VAULT_PATH` environment variable,
which should be set in `~/.claude/settings.json` under the `env` key:

```json
{
  "env": {
    "OBSIDIAN_VAULT_PATH": "/path/to/your/obsidian/vault/"
  }
}
```

- **Vault path**: Value of `$OBSIDIAN_VAULT_PATH`
- **Output folder**: `AI-GEN/` (create with `mkdir -p` if it doesn't exist)
- **Full output path**: `$OBSIDIAN_VAULT_PATH/AI-GEN/`

> **Important**: If `OBSIDIAN_VAULT_PATH` is not set or the path doesn't exist,
> ask the user to configure it in `~/.claude/settings.json` before writing anything.

## Filename Convention

Use short, descriptive plain English names in kebab-case: `<short-slug>.md`

- The slug should be 2-4 lowercase words separated by hyphens, derived from the
  main topic (e.g., `guardduty-multi-account.md`, `labrador-vs-shepherd.md`)
- The goal is to know at a glance what the note is about — no date prefix
- The date is already captured in the frontmatter `date` field, so it doesn't
  need to be in the filename
- If a file with the same name already exists, append a numeric suffix:
  `guardduty-multi-account-2.md`

## Note Structure

Every note must include YAML frontmatter and a well-structured body.
Use valid Obsidian Flavored Markdown syntax throughout (wikilinks, callouts,
tags in frontmatter, etc.). If the `obsidian-markdown` skill is available,
follow its syntax rules.

### Frontmatter Template

```yaml
---
date: YYYY-MM-DD
source: claude-code
tags:
  - ai-generated
  - <topic-tag-1>
  - <topic-tag-2>
description: "One-line summary of what this note captures"
---
```

- Always include the `ai-generated` tag so the user can filter these notes
- Add 1-3 topic-specific tags derived from the conversation content
- Keep the description under ~100 characters

### Body Template

```markdown
# <Title>

> [!info] AI-Generated Summary
> This note was automatically generated from a Claude Code session on YYYY-MM-DD.

## Context

Brief 2-3 sentence explanation of what was being discussed or worked on.

## Key Ideas

The main ideas, decisions, or findings from the conversation. Use paragraphs
for narrative content. Use bullet points only when listing discrete items.

## Code Snippets

Include relevant code blocks with language identifiers if code was discussed.
Only include this section if there was meaningful code in the conversation.

## Action Items

- [ ] Any follow-up tasks identified during the discussion

## Related

Links to related concepts using wikilinks where appropriate, e.g.:
- [[Related Topic]]
- [[Another Note]]
```

### Adapting the Template

Not every section is required. Adapt based on content:

- **Pure ideation session**: Skip "Code Snippets", focus on "Key Ideas"
- **Debugging session**: Emphasize code snippets, root cause, and the fix
- **Architecture discussion**: Include diagrams (Mermaid blocks) if helpful
- **Tool evaluation**: Add a comparison or pros/cons section
- **Quick capture**: If the user just wants to save a small idea, a short note
  with just frontmatter + a paragraph or two is fine — don't over-structure it

## Workflow

1. Read the current date: `date +%Y-%m-%d`
2. Verify `$OBSIDIAN_VAULT_PATH` is set; if not, ask the user to configure it
3. Ensure the output directory exists: `mkdir -p "$OBSIDIAN_VAULT_PATH/AI-GEN/"`
4. Summarize the conversation — focus on decisions, insights, and actionable
   items rather than recapping every message
5. Generate the filename from the date and topic slug
6. Write the note to the AI-GEN folder
7. Confirm to the user: show the filename and a brief summary of what was captured

## Quality Checklist

Before writing the file, verify:

- [ ] Frontmatter is valid YAML with no tabs (spaces only)
- [ ] The `ai-generated` tag is present
- [ ] Date in frontmatter matches the current date
- [ ] Code blocks have language identifiers (```python, ```bash, etc.)
- [ ] No broken wikilinks syntax (use `[[double brackets]]`)
- [ ] Callout syntax is correct (`> [!type]` on its own line)
- [ ] The note is useful on its own — someone reading it months later should
      understand the context without access to the original conversation
