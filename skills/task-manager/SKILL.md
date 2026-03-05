---
name: task-manager
description: Manage tasks and to-do lists using file-based storage. Use when the user wants to add, list, complete, or remove tasks. Supports priority levels, due dates, and categories. All tasks are stored in the workspace for persistence.
---

# Task Manager Skill

A simple file-based task management system for tracking to-dos, priorities, and progress.

## Task File Location

Tasks are stored in: `{workspace}/tasks.json`

## Task Structure

```json
{
  "tasks": [
    {
      "id": "task-001",
      "title": "Task title",
      "description": "Optional description",
      "priority": "high|medium|low",
      "status": "pending|in-progress|completed",
      "category": "work|personal|other",
      "dueDate": "YYYY-MM-DD",
      "createdAt": "ISO timestamp",
      "completedAt": "ISO timestamp or null"
    }
  ]
}
```

## Operations

### Add a Task

Read the existing tasks.json, add a new task object, and write back.

### List Tasks

Read tasks.json and display tasks filtered by:
- Status (pending, in-progress, completed)
- Priority (high, medium, low)
- Category (work, personal, other)
- Due date range

### Complete a Task

Find the task by ID, set status to "completed", and set completedAt to current timestamp.

### Remove a Task

Find the task by ID and remove it from the array.

## Priority Levels

- **high** — Urgent, needs immediate attention
- **medium** — Important but not urgent
- **low** — Nice to have, can wait

## Example Usage

User: "Add a task to review the report by Friday"
→ Create task with title "Review the report", priority "medium", due date = next Friday

User: "Show my pending tasks"
→ List all tasks with status "pending"

User: "Mark task-001 as complete"
→ Update task-001 status to "completed"
