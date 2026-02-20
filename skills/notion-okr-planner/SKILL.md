---
name: notion-okr-planner
description: 'Query Notion OKRs database to fetch pending subtasks and plan or implement them. Use when asked to work on OKR tasks, fetch subtasks from Notion, plan OKR items, or implement pending subtasks from the OKRs database.'
---

# Notion OKR Planner

A specialized skill for querying the Notion "OKRs" database to fetch pending subtasks and manage their implementation.

## When to Use This Skill

- User wants to work on tasks from their Notion OKRs database
- User asks to fetch subtasks or pending items from Notion
- User mentions OKR planning or implementation
- User wants to select specific subtasks to work on
- User needs to see what's pending under a specific task

## CRITICAL REQUIREMENT

**ALWAYS use API-level filtering to fetch ONLY pending subtasks. NEVER fetch all subtasks and filter client-side.**

This is mandatory for performance and to avoid rate limits. Use `notionApi-API-query-data-source` with status filters.

## Prerequisites

- Access to Notion API (notionApi tools available)
- A Notion database named "OKRs" containing tasks
- Tasks with subtasks that have a status property indicating "pending"

## Workflow

**IMPORTANT**: At every step, fetch ONLY what you need. Do not retrieve all items and filter afterwards.

### Step 1: Identify the Parent Task

When the user mentions a task name:
1. Use `notionApi-API-post-search` to find pages in the OKRs database
2. Filter for pages matching the task name provided
3. If multiple matches, ask user to select the correct one

### Step 2: Fetch ONLY PENDING Subtasks (Use API Filtering)

**CRITICAL: DO NOT fetch all subtasks and filter client-side. Use Notion's API filtering.**

Once the parent task is identified:

1. **First, determine if the parent page has a sub-items database**:
   - Use `notionApi-API-retrieve-a-page` to get the parent page details
   - Look for linked databases or relation properties pointing to a subtasks database

2. **If subtasks are in a database (preferred approach)**:
   - Use `notionApi-API-query-data-source` with the subtasks database ID
   - **REQUIRED**: Include a filter object:
     ```
     filter: {
       property: "Status",
       status: { equals: "pending" }
     }
     ```
   - This returns ONLY pending items from Notion - no client-side filtering needed

3. **If subtasks are child pages** (fallback only):
   - You MUST fetch each page individually and check status before adding to results
   - DO NOT retrieve all pages and then filter
   - Stop fetching once you have sufficient pending items

4. Present ONLY the pending subtasks to the user

### Step 3: Let User Select Subtasks

Display the pending subtasks and:
1. Ask which subtask(s) they want to work on
2. Support single or multiple selection
3. Retrieve full details of selected subtasks

### Step 4: Choose Implementation Approach

Ask the user:
- **Plan first**: Create a detailed plan before implementation
- **Implement directly**: Start working on the subtasks immediately

If planning:
- Use plan mode to create a structured implementation plan
- Load context from the subtask description and requirements
- **REQUIRED**: After implementing the plan, post a comment and update status in Notion (Step 5)

If implementing directly:
- Begin implementation based on subtask details
- **REQUIRED**: After completing implementation, immediately post a comment and update status in Notion (Step 5)

### Step 5: Post Feedback and Update Status (REQUIRED)

**CRITICAL**: After completing work on ANY subtask, you MUST:
1. Generate a summary of what was accomplished
2. Use `notionApi-API-create-a-comment` to post feedback on the subtask page
3. Use `notionApi-API-patch-page` to update the status to "completed"
4. Confirm the update with the user

**This step is mandatory and must not be skipped.** The subtask is not considered complete until both the comment and status update are posted to Notion.

## Querying the OKRs Database

### Finding the Database

```
Use notionApi-API-post-search with:
- query: "OKRs"
- filter: { property: "object", value: "data_source" }
```

### Searching for a Task

```
Use notionApi-API-post-search with:
- query: "<task name>"
- filter: { property: "object", value: "page" }
```

### Getting PENDING Subtasks Only

**⚠️ ANTI-PATTERN - DO NOT DO THIS:**
```
❌ BAD: Fetch all subtasks, then filter client-side
1. Get all 12 subtasks from Notion
2. Check each one's status
3. Show only pending ones to user
This wastes API calls and is inefficient!
```

**✅ CORRECT APPROACH - Use API Filtering:**

**Option 1: Query database with filter (ALWAYS prefer this)**
```
Use notionApi-API-query-data-source:
{
  data_source_id: "<subtasks_database_id>",
  filter: {
    and: [
      {
        property: "Parent",
        relation: { contains: "<parent_task_id>" }
      },
      {
        property: "Status", 
        status: { equals: "pending" }
      }
    ]
  }
}

This returns ONLY pending subtasks from the API.
No need to fetch or check the other 8 completed tasks!
```

**Option 2: Child pages (only if database query not available)**
```
If you must use get-block-children:
1. Fetch children list (returns IDs only, minimal data)
2. For each child, retrieve-a-page with filter_properties for Status only
3. Include in results ONLY if status = "pending"
4. This is less efficient but avoids fetching full details of completed items
```

**CRITICAL**: The goal is to minimize Notion API calls by using server-side filtering, not client-side filtering after fetching everything.

## User Interaction Pattern

1. **Receive task name** from user
2. **Query Notion** for the parent task
3. **Fetch subtasks** and filter for pending ones
4. **Present options** for user selection
5. **Ask approach**: Plan or implement?
6. **Execute** based on user's choice

## Example Flow

```
User: "Work on the Q1 Marketing Campaign task"

Agent:
1. Search for "Q1 Marketing Campaign" in OKRs database
2. Find task ID: abc123
3. Fetch subtasks of abc123 with filter: status = "pending"
4. Display ONLY pending items: "Found 3 pending subtasks:
   - Create landing page [Status: Pending]
   - Write email copy [Status: Pending]
   - Design graphics [Status: Pending]
   
   (Hidden: 2 completed, 1 in-progress)
   
   Which would you like to work on?"
5. User selects "Create landing page" and "Design graphics"
6. Ask: "Would you like to plan first or implement directly?"
7. User chooses "Plan first"
8. Create detailed implementation plan
9. [After implementation]
10. Generate completion summary
11. Post comment to each subtask with summary of work done
12. Update status to "completed" for each subtask
13. Confirm: "✅ Updated 2 subtasks with completion summaries"
```

## Posting Feedback and Updating Status

After completing work on a subtask:

### 1. Create a Summary Comment

Use `notionApi-API-create-a-comment` to post feedback:
```
{
  parent: { page_id: "<subtask_page_id>" },
  rich_text: [
    {
      text: {
        content: "✅ Completed: <summary of work done>\n\nDetails:\n- <key changes>\n- <files modified>\n- <outcomes>"
      }
    }
  ]
}
```

### 2. Update Status to Completed

Use `notionApi-API-patch-page` to update the status:
```
{
  page_id: "<subtask_page_id>",
  properties: {
    "Status": {
      "status": { "name": "completed" }
    }
  }
}
```

**Note**: The property name and status value may vary based on your Notion database schema. Common variations:
- Property: "Status", "State", "Progress"
- Value: "completed", "done", "finished", "Complete"

### 3. Confirm with User

Notify the user that:
- The summary has been posted as a comment
- The status has been updated to completed
- Include a link to view the page in Notion (if available)

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Database not found | Verify database is named "OKRs" and API has access |
| No pending subtasks | All subtasks may be completed or in-progress. Verify filter is set to "pending" only |
| Task not found | Try broader search terms or list all tasks |
| Permission denied | Ensure Notion integration has read/write access |
| Getting all subtasks instead of just pending | Use query-data-source with status filter, not get-block-children |

## Best Practices

### Feedback Comments

When posting completion feedback:
- **Be specific**: Include what was done, files changed, key outcomes
- **Be concise**: Keep it scannable with bullet points
- **Add context**: Link to commits, PRs, or relevant documentation
- **Note blockers**: If anything was incomplete or needs follow-up

Example format:
```
✅ Completed: Create landing page

Changes:
- Created src/pages/landing.tsx with hero section
- Added responsive design for mobile/tablet
- Integrated contact form with validation
- Set up A/B testing framework

Files modified:
- src/pages/landing.tsx
- src/components/HeroSection.tsx
- src/styles/landing.css

Next steps:
- Run user testing before launch
```

### Status Updates

- Always update status **after** posting the comment
- Verify the correct property name in the database schema
- Handle errors gracefully if update fails
- Keep a local record of what was updated in case of sync issues

### Workflow Tips

- Always confirm the correct parent task before fetching subtasks
- Handle cases where no pending subtasks exist gracefully
- Respect user's choice between planning and direct implementation
- Keep track of which subtasks are being worked on to avoid duplication
- **CRITICAL**: Post feedback comment AND update status for EVERY subtask immediately after completion - this is non-negotiable
- Never mark a subtask as "done" in your tracking without posting to Notion first
