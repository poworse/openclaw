---
name: notes
description: Create, organize, and manage notes using markdown files. Use when the user wants to take notes, save information, organize thoughts, or retrieve previously saved notes. Supports categories, tags, and full-text search.
---

# Notes Skill

A markdown-based note-taking system for capturing and organizing information.

## Notes Location

Notes are stored in: `{workspace}/notes/`

## Note Structure

Each note is a markdown file with YAML frontmatter:

```markdown
---
title: Note Title
created: 2026-03-03T10:00:00Z
updated: 2026-03-03T10:30:00Z
tags: [tag1, tag2]
category: work|personal|learning|other
---

# Note Content

Your note content here...
```

## Operations

### Create a Note

1. Generate a filename from the title (slugified)
2. Create the file with frontmatter and content
3. Save to `{workspace}/notes/{category}/{filename}.md`

### List Notes

List all notes or filter by:
- Category
- Tags
- Date range
- Search in content

### Read a Note

Display the full content of a specific note.

### Update a Note

Append content or modify existing content, update the `updated` timestamp.

### Delete a Note

Move to trash or permanently delete.

## Categories

- **work** — Work-related notes
- **personal** — Personal notes
- **learning** — Learning and study notes
- **other** — Miscellaneous notes

## Example Usage

User: "Create a note about the meeting today"
→ Create a new note with title "Meeting Notes - [Date]"

User: "Show all my work notes"
→ List notes in the work category

User: "Search notes containing 'project'"
→ Search all notes for the keyword "project"

## Tips

- Use meaningful titles for easy retrieval
- Add relevant tags for better organization
- Update notes regularly to keep them current
- Use markdown formatting for better readability
