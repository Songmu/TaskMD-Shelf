# TaskMD Shelf

> 📖 [日本語版 (Japanese)](./README.ja.md)

**TaskMD Shelf** is a task management methodology based on the simple principle of **1 Task = 1 Markdown** (called a **TaskMD**).

The fundamental idea is: "**Put everything on the shelf, and only take out what you need onto the desk.**" Capture all your concerns and register them on the "shelf," and place only the things you need to work on now on the desk (`in-progress`). It is equally important to shelve things from the desk that you are not working on now. This *lazy* task management approach, built on the core tactic of "**proactive shelving**," keeps your mind clear while steadily moving tasks forward.

Specifically, each TaskMD is managed uniformly by assigning **semantic properties** based on minimal conventions. Properties are expressed through **frontmatter**, Notion database properties, or similar mechanisms. When using plain text files, they can be used with any editor or tool such as Obsidian. Furthermore, combining with Git version control allows natural tracking of task change history.

## 📋 TaskMD
A **TaskMD** is a task note written in Markdown format. One file or page corresponds to one task. Each TaskMD has semantic properties (described below) that express the task's state and content. It is designed to be kept open during task execution, with work notes and progress added as needed.

Below is a template example showing how to write a TaskMD. This is just an example — everything beyond the semantic properties is free-form.

```markdown
---
status: icebox # or planned, in-progress, on-hold, done, cancelled
review_date:   # Review date (required for `planned`, `on-hold`)
due_date: 2099-12-31 # Deadline
contexts: []   # GTD contexts (place, tool, situation)
tags: []
# waiting_for: # Condition or reason for resuming from on-hold (recommended)
# estimate: 2h # Initial time estimate (optional)
# priority: 0  # Priority (not recommended for use)
# task_id: {{uuid()}} # Unique identifier (optional)
---

> [!INFO] About this template
> This template is a reference example. Feel free to **add, remove, or reorder** sections as needed.

# 🗺️ Overview / 💡 Idea
> [!TIP] Write the background or idea behind this task
> e.g., context of the problem, overview of what you want to do, motivation, etc.
> **Use `Overview` if the task is fairly defined, or `Idea` if it's still in the conceptual stage.**

# 🎯 Goal
> [!TIP] Clearly state what you ultimately want to achieve, the deliverable or desired state
> e.g., article published, prototype completed, configuration done, a state where XX is usable

# ✅ Definition of Done
> [!TIP] Document "what constitutes completion"
> Preferably more checklist-like and verifiable than the Goal.
> e.g., "Users can do XX," "Review passed," "URL is published"

# 📋 TODO
> [!TIP] List specific work items
> Using checkboxes (`- [ ]`) makes it easier to track progress.

# 🔗 Links / Resources
> [!TIP] List external resources, reference URLs, related note links, etc.
> e.g., specifications, meeting notes, code repositories, links to other tasks

# 📝 Notes / Journals
> [!TIP] A place to jot down progress, things tried, decision history, etc. as you go
```

## 🚦 Status Management
As with many task management methodologies, statuses are defined to classify tasks. TaskMD Shelf defines the following six statuses. Their concepts and transition policies are as follows:

| Status        |    | Meaning    | Description                                                                                        |
| ------------- | -- | ---------- | -------------------------------------------------------------------------------------------------- |
| `icebox`      | 📦 | Under consideration | Idea stage. Execution undecided. Subject to periodic review, but no deadline or review date required |
| `planned`     | 🚩 | Awaiting start | Confirmed for execution but not yet started. `review_date` must be set                            |
| `in-progress` | 🚴 | In progress | It is advisable to set a WIP limit guideline, such as no more than 5 per context                  |
| `on-hold`     |  ⏸| On hold    | Waiting or shelved task. Must set `review_date` for resumption judgment timing, with `waiting_for` as needed |
| `done`        | ✅ | Done       |                                                                                                    |
| `cancelled`   | ❌ | Cancelled  | Kept for records                                                                                   |

### 🔄 Status Transition Diagram

```mermaid
stateDiagram-v2
    icebox:      📦 icebox
    planned:     🚩 planned
    in_progress: 🚴 in-progress
    on_hold:     ⏸ on-hold
    done:        ✅ done

    direction LR
    [*] --> icebox
    [*] --> planned

    icebox  --> planned: Confirmed

    planned --> in_progress: Start

    in_progress --> on_hold: Wait / Shelve
    on_hold     --> in_progress: Resume

    in_progress --> done: Complete
```

Transitions to `cancelled` are not shown in the diagram, but are possible from any status. Deciding not to do a task and changing it to `cancelled` is an important action.

## 🗄️ Semantic Property Definitions
Semantic properties are "meaningful properties" that are intended to be used based on specific intent or rules. This makes information organization and automation easier.

### Task Name
When using files, the Markdown filename without the `.md` extension becomes the task name. The naming format is free — you can rename later and use multibyte characters such as Japanese.

### Core Properties

The following six are defined as core properties:

| Property       | Type       | Required | Description                                                                        | Details                                                                                                                          |
| -------------- | ---------- | -------- | ---------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `status`       | string     | ✅       | Task state                                                                         | Only the 6 values: `icebox`, `planned`, `in-progress`, `on-hold`, `cancelled`, `done`                                            |
| `review_date`  | date       | ✅ (depends on status) | Review date                                                                        | Date for next check, review, or re-evaluation. See details below                                                                 |
| `due_date`     | date       | Recommended | Deadline                                                                           | Implementation deadline                                                                                                          |
| `contexts`     | string \| string\[\] | Optional | GTD contexts                                                                       | Place, tool, or situation where the task can be executed. String or string array. See details below                               |
| `waiting_for`  | string     | Optional | Waiting reason                                                                     | Condition or reason for resuming from `on-hold` state. Briefly record pending responses, external dependencies, etc. Can also serve as material for automated resumption |
| `tags`         | string \| string\[\] | Optional | Tags                                                                               | Labels for classification, domains, etc. String or string array                                                                  |

#### `review_date`: The Backbone of Proactive Shelving
**`review_date`** is the most important property alongside `status`, supporting the "**proactive shelving**" tactic. It is the review date for preventing task oblivion or abandonment, handled as follows by status:

- **`planned`, `on-hold`**: **(Required)** Date to judge starting or resuming
- `icebox`: (Optional) Guideline for periodic review
- `in-progress`, `done`, `cancelled`: (Not needed)

**Operational tips:**
- When the review date arrives, always judge whether a status change is warranted
    - Until it arrives, there is no need to think about the task
- Either "change the status" or "postpone the review date"

### Extended Properties

While not strictly necessary, the following extended properties are defined as it is beneficial to establish conventions in advance:

| Property       | Type      | Required | Description                    | Details                                                                                                  |
| -------------- | --------- | -------- | ------------------------------ | -------------------------------------------------------------------------------------------------------- |
| `estimate`     | string    | Optional | Estimated time                 | Initial time estimate. Formats like `"2h"`, `"30m"`, `"1.5h"`, `"2h45m"`. Actual effort is ideally aggregated from work logs |
| `priority`     | number    | Optional | Priority                       | Subjective importance as a number. 0 is default, higher means more priority. Generally not recommended for use |

## 📖 Operational Guidelines

TaskMD Shelf operations are structured around the following actions, each explained below:

- ➕ New Task Registration
- 🍃 Daily Cycle
    - 🚴 Task Execution
    - 👀 Task Inspection
- 🔍 Task Review (Inventory)

### ➕ New Task Registration
To avoid accumulating things in your head, **task registration must be quick and easy**. It's fine to register with just a tentative title in `icebox`.

The initial status should basically be either `icebox` or `planned`. It may also be set to `in-progress` for urgent incoming tasks. Set the status and `review_date` (for `planned`) appropriately according to the rules, even if tentatively.

- Tasks you'd like to do someday but haven't decided on: `icebox` (`review_date`, `due_date` optional)
- Tasks you've decided to execute: `planned` (`review_date` required, `due_date` optional)
- Tasks to start immediately: `in-progress` (`due_date` recommended)

### 🍃 Daily Cycle
Basically just these two activities:

- 🚴 **Task Execution**: Carrying out `in-progress` tasks
- 👀 **Task Inspection**: Checking tasks whose `review_date` has arrived

Be careful not to let these grow too numerous. Keep the tasks you need to focus on to a minimum, and keep tasks you don't need to worry about out of sight — this prevents noise and keeps your work clear.

#### 🚴 Task Execution: Carrying Out `in-progress` Tasks
It is advisable to maintain a WIP limit guideline to prevent too many tasks. For example:

- Keep `in-progress` tasks to 5 or fewer
- When you want to add more, either complete (`done`) something or shelve it to `on-hold` to maintain the WIP limit
    - Be mindful that `on-hold` tasks don't accumulate too much either
    - If they grow excessively, some constraint may need to be imposed here as well

As you get comfortable, you can set WIP limits per context. For example, 5 each for `work` and `home`.

#### 👀 Task Inspection: Checking Tasks with Arrived `review_date`
Tasks whose `review_date` has arrived should be checked promptly. All other tasks don't need review and should be hidden from the task list.

Judge whether pending or on-hold tasks can be started or resumed — that is, whether their status should be changed to `in-progress`.

- If changing: Clear `review_date`. If there's no `due_date` (deadline), setting one is recommended
- If not changing: Set `review_date` to an appropriate future date to defer the decision

When there are conditions for resumption, such as waiting for an email reply or external action, record the details in the **`waiting_for`** (waiting reason) property. Check it during task inspection and follow up as needed. If you learn that the waiting reason has been resolved, there's nothing wrong with changing to `in-progress` without waiting for `review_date` to arrive.

This mechanism is designed to proactively set re-check timings rather than increasing passive waiting, even for externally dependent tasks. This reduces interruptions and makes it easier to progress tasks at your own pace. It also prevents waiting tasks from stagnating or being abandoned.

### 🔍 Task Review (Inventory)
"Task Review" is the periodic review process for reorganizing and re-evaluating tasks that have been kept out of conscious attention. It corresponds to GTD's "Weekly Review," and this mechanism enables the state of "recording everything and being able to forget with confidence."

In the daily cycle, it's important to focus only on what needs to be worked on right now. In contrast, this task review also directs attention to tasks that aren't regularly reviewed.

**Key focus points**:

- Re-evaluate ideas and tasks dormant in `icebox`
- Review tasks that haven't changed for a long time
- Re-evaluate tasks whose `review_date` hasn't been updated for a long time
- Move tasks deemed unnecessary to `cancelled`, making clear what won't be done

Weekly execution is recommended, but tidying up bit by bit whenever you feel like it is also fine.

## 💎 Core Philosophy

Based on the explanations so far, here is a summary of the core philosophy of TaskMD Shelf:

"Record all your concerns while continuously clarifying what you should be doing now."

- **🪨 Essential (Simplicity)**: Simple and straightforward operation with minimal core properties
    - 6 statuses: `icebox`, `planned`, `in-progress`, `on-hold`, `cancelled`, `done`
    - 6 core properties: the required `status` and `review_date`, plus `due_date`, `contexts`, `waiting_for`, and `tags`
- **🏛️ Capture (Entrust)**: Register all concerns and safely let them leave your mind
    - Register everything quickly and easily
    - Change history automatically tracked with Git (recommended)
- **🔥 Focus (Concentration)**: Clarify what to do now
    - Focus on `in-progress` tasks, keeping everything else out of mind
    - Natural **WIP limits** through the "**proactive shelving**" tactic
- **🛡️ Resilience (Elasticity)**: Prevent task oblivion and abandonment
    - Planned reviews based on `review_date` (review date) settings
- **🗺️ Discovery**: See the big picture and find what you truly want to do
    - Register everything including ideas in `icebox` (under consideration), and periodically review

Using text files also provides these characteristics:

- **🧠 AI-Friendly (Automation)**: Receive support from AI and tools, letting tasks drive themselves forward
    - Semantic properties, clear operational policies, and Git history make it easy to receive AI and tool support
- **🌈 Free (Freedom)**: Data, tools, and operations — all in your own hands
    - Highly portable, flexible, and fast local file-based task management
    - Operational policies are freely extensible

Based on these principles and practices, achieve a state of **Mind Like Water**.

## 💡 Individual Operational Policies, Guidelines, and Hints

### 📜 Task History Tracking with Git
By **version-controlling TaskMD with Git**, you can track task registration and status change history. Since the goal is simply to track file change history, manual commits are unnecessary — periodic automatic commits (e.g., every 5 minutes) are sufficient.

> [!TIPS]
> Adding the following additional properties for history tracking is beneficial. These are expected to be automatically assigned and updated by tools.

| Property       | Type                  | Required | Description          | Details                                                                                            |
| -------------- | --------------------- | -------- | -------------------- | -------------------------------------------------------------------------------------------------- |
| `task_id`      | string \| number      | Recommended | Task ID              | Unique identifier. String or positive integer. UUID or timestamp are fine, but sequential numbers have a familiar feel like GitHub issues (though numbering requires some ingenuity) |
| `created`      | date-time             | Optional | Creation date-time   | Task creation date-time. Obtainable from Git history, but explicit recording makes it clearer      |
| `modified`     | date-time             | Optional | Modified date-time   | Content modification date-time. Basically auto-updated by editing tools                            |

- `task_id` is recommended because it allows unique identification of a task even when a TaskMD is renamed
- `created` and `modified` can be tracked from Git history, but explicit documentation makes it easier for humans to understand
    - Especially when renaming occurs, tracking with Git alone becomes difficult (though not impossible), so it helps machines too

#### 🖨️ Task History Aggregation and Reports
With Git management, the following kinds of aggregation and reports become possible:

- Aggregation of changes over a period
    - Completed tasks and their count
    - Added tasks and their count
    - Tasks with status changes and their count
    - Other tasks with any updates and their count
- Extraction of state at a point in time
    - Number of tasks per status
- Lead time of completed tasks
    - Period from when a task first became `in-progress` after creation to when it became `done`
- Extraction of `icebox` tasks that haven't been updated for a long time
    - Sorting by oldest or newest

### 📍 Leveraging GTD Contexts
GTD recommends grouping tasks by "context" — the places, tools, and situations where tasks can be executed. TaskMD Shelf manages contexts through the dedicated `contexts` property.

Traditional GTD uses the convention of writing contexts with the `@` symbol, like `@office`, but since `contexts` is a dedicated property, the `@` prefix is unnecessary.

**Types and examples of contexts**:

Contexts are not limited to places and tools — you can freely define them according to your actual constraints.

- **Place / Environment**: `home`, `work`, `errands`
- **Tools / Means**: `computer`, `phone`, `online`
- **Focus / Energy level**: `deep-work`, `low-energy`, `quick`
- **People**: `boss`, `team` (tasks that can be handled when a specific person is present)

**Usage examples**:
```yaml
contexts: ["work", "computer"]
```

```yaml
contexts: "errands"
```

By filtering by context according to your current situation, you can extract only the tasks executable right now. The practical key is to keep contexts few and define only those that actually function as filters.

### ⏰ Fuzzy Operation of `due_date` (Deadline)
`due_date` represents the task's deadline, but the operational policy is flexible, allowing the following fuzzy operation:

- When a task has multiple deadlines, set the earliest one as the representative value
- Resetting `due_date` is OK. For example:
    - Extending the deadline
    - Setting the next deadline after completing an internal task or intermediate deadline
    - For recurring tasks, setting the next deadline

The "ideal" from a data perspective is for one task to have exactly one deadline, and for that `due_date` to be immutable. For example:

- Don't have multiple tasks within one task — split into subtasks and set `due_date` for each
- When a subsequent task arises after completing a task (e.g., recurring), register a new task and set `due_date`

However, since these approaches may not always be practical or splitting into multiple files may become cumbersome, having multiple deadlines within a single task or reusing a task to set the next `due_date` for recurring tasks is also acceptable.

That said, this operation may introduce the following challenges:

- It becomes difficult to grasp the true final deadline of a large task from `due_date` alone
- Tracking unavoidable deadline extensions becomes difficult
    - Because there are multiple reasons for deadline changes

These issues can be resolved with the current data structure through appropriate task splitting or use of `tags` as needed.

### 🔁 Recurring Tasks
As mentioned in the previous section, for recurring tasks, we propose operating with one of these two methods:

- **Create a new TaskMD**: Register a new task as `planned` upon completing the previous task
    - Include next task registration as part of the completion criteria
- **Reuse the TaskMD**: Change the task's status to `on-hold` upon completing the previous task

For fine-grained tasks like daily routines, it's fine to use separate tools rather than forcing them into this task management system.

### 📂 Projects
Long-term efforts or large tasks containing multiple subtasks are suggested to be managed as "projects" as follows:

- Assign the "project" tag to the project's TaskMD. e.g., `tags: ["project"]`
- Register subtasks as individual TaskMDs
    - No specific method is prescribed for expressing parent-child relationships

Assigning the project tag also provides the benefit of easily extracting a project list.

#### Balancing with WIP Limits

When both a long-term project task and its subtasks become `in-progress`, they can strain the WIP limit. To resolve this, distinguish them as follows:

- **Active tasks**: `status: in-progress` without the `project` tag
- **Active projects**: `status: in-progress` with the `project` tag

This allows WIP limits to apply only to regular tasks, while active projects are managed separately.

### 🏷️ Using `tags` and Other Custom Properties
TaskMD Shelf is intended to present a basic framework and way of thinking for task management, and is consciously kept to a minimum of items, rules, and guidelines (even as it stands). Beyond that, free and flexible extension according to individual needs is encouraged.

Feel free to add `tags` and other custom properties to manage tasks your way. The project tag method described earlier is merely a suggestion. And since overloading tags with too many responsibilities or implicit meanings often leads to complex management, don't overdo it with `tags` — adding custom properties should also be done freely.

### ⏱️ Estimation with `estimate` and Effort Recording

Use the `estimate` property for estimates.

Estimation is not necessarily required, but estimating tasks and recording actual work time is beneficial for improving task execution accuracy. In fact, recording actual work time may be more important than estimating. The order is: "By recording, you learn to estimate."

Also, rather than recording work time in frontmatter, it's easier to record it effortlessly in the TaskMD body when writing work records and notes. For example, we propose recording in the following **Effort Log Format**:

`LOG: [date] time-range or actual-duration [work-content]`

```markdown
<!-- Examples -->
LOG: 2025-01-15 9:00-12:15 3h15m Requirements analysis → Implementation
LOG: 14:30-16:00 Review response
LOG: 45m Bug fix
LOG: 1.5h
```

At minimum, recording either a time range or actual duration is sufficient. This makes it easier to aggregate mechanically later. The data definition of Effort Log Format is described in the appendix of this document.

### 📊 Handling `priority`
Many task management systems allow setting priority as if it were the most important item, but we recommend avoiding its use as much as possible.

First, priority labels like "High," "Medium," "Low" are meaningless. "Low" tasks are never executed and continue to stagnate in the task list, wastefully consuming mental bandwidth. Eventually the list is filled with "High" tasks, and then "Critical" priorities emerge, leading to collapse. This is the same structure as hyperinflation.

Priorities need to be relatively ordered across tasks, but when almost everything is equally "High," it's meaningless. Also, as the number of tasks grows, prioritizing itself becomes difficult, increasing wasted time and burden for task management.

What matters is narrowing down the tasks you focus on, then arranging them in relative priority order and executing in that order. Therefore, TaskMD Shelf recommends the following approach:

- Narrow down the tasks in focus at any time by appropriately setting status, deadlines, and review timing
- Arrange them in relative priority order within that set
    - If sufficiently narrowed down, there may not even be a need to order by priority

That said, TaskMD Shelf does provide a `priority` property for prioritization. It is simply a number — higher means higher priority. This follows the same concept as CSS's `z-index`, which is more flexible, explicit, and durable than using arbitrary labels like "High," "Medium," "Low."

However, as stated above, we generally recommend not using it much. It might be used like a "fast lane" in kanban — to temporarily highlight urgent tasks. Using `priority: 1` at that point is about the right measure. Even in this case, simply setting `due_date` appropriately and displaying tasks with approaching deadlines at the top might suffice, making `priority` almost unnecessary.

While making it numeric adds flexibility and clarity, the ease of increasing values can also fuel inflation. The wild ranges of `z-index` values are a classic example. It should be handled with restraint and not abused. However, being numeric also means conversion is easy. A "redenomination" approach — uniformly dividing all `priority` values of incomplete tasks by 10 — is also possible. Relative priority order is still preserved.

## 📝 Glossary
- Markdown: A lightweight markup language
- Frontmatter: An extension of Markdown syntax, primarily a section for describing metadata in YAML format
- Capture: The act of recording tasks and ideas. An important step in GTD
- Context: A concept in GTD referring to conditions such as places, tools, and situations where tasks can be executed. Used to filter by task feasibility
- GTD: Getting Things Done. A task management methodology proposed by David Allen
- Laziness: One of the three great virtues of a programmer
- WIP limit: Work In Progress limit. A technique that promotes focus and task completion by limiting the number of tasks in progress

## Appendix: Data Definitions

### JSON Schema for Semantic Properties

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Task Metadata Schema",
  "type": "object",
  "required": ["status"],
  "properties": {
    "status": {
      "type": "string",
      "enum": ["icebox", "planned", "in-progress", "on-hold", "done", "cancelled"],
      "description": "Task state. Required for all tasks."
    },
    "review_date": {
      "type": "string",
      "format": "date",
      "description": "Review date. Required when status is planned or on-hold."
    },
    "due_date": {
      "type": "string",
      "format": "date",
      "description": "Deadline. When a task has multiple deadlines, set the earliest as the representative value."
    },
    "waiting_for": {
      "type": "string",
      "description": "Waiting reason. Condition or reason for resuming from on-hold state."
    },
    "tags": {
      "oneOf": [
        {"type": "string"},
        {
          "type": "array",
          "items": {"type": "string"}
        }
      ],
      "description": "Tags. Labels for classification, domains, etc. String or string array."
    },
    "contexts": {
      "oneOf": [
        {"type": "string"},
        {
          "type": "array",
          "items": {"type": "string"}
        }
      ],
      "description": "GTD contexts. Place, tool, or situation where the task can be executed. String or string array."
    },
    "task_id": {
      "oneOf": [
        {"type": "string", "minLength": 1},
        {"type": "integer", "minimum": 1}
      ],
      "description": "Task ID. Unique identifier. String or positive integer."
    },
    "estimate": {
      "type": "string",
      "pattern": "^(?=.*[\\d.])((\\d+(\\.\\d+)?h)?(\\d+m)?)$",
      "minLength": 1,
      "description": "Estimated time. Formats: '2h', '30m', '1.5h', '2h45m', etc."
    },
    "priority": {
      "type": "number",
      "description": "Priority. Specified as a number. Generally not recommended for use."
    }
  },
  "allOf": [
    {
      "if": {
        "properties": { "status": { "const": "planned" } }
      },
      "then": {
        "required": ["review_date"]
      }
    },
    {
      "if": {
        "properties": { "status": { "const": "on-hold" } }
      },
      "then": {
        "required": ["review_date"]
      }
    }
  ]
}
```

### Effort Log Format: Regex and ABNF Definitions

```regex
/
  \bLOG:\s*
    (?:(?P<date>\d{4}-\d{2}-\d{2}))?
    (?:\s+(?P<timerange>\d{1,2}:\d{2}\s*-\s*\d{1,2}:\d{2}))?
    (?:\s+(?P<duration>\d+(?:\.\d+)?[hm](?:\d+[hm])?))?
    (?:\s+(?P<content>.*))?
  $
/x
```

```abnf
log-entry    = "LOG:" *WSP [date] [WSP timerange] [WSP duration] [WSP content] EOL

; Date: YYYY-MM-DD
date         = 4DIGIT "-" 2DIGIT "-" 2DIGIT

; Time range: HH:MM-HH:MM
timerange    = time *WSP "-" *WSP time
time         = 1*2DIGIT ":" 2DIGIT

; Duration: e.g., 1.5h, 90m, 1h30m
duration     = number unit [number unit]
number       = 1*DIGIT ["." 1*DIGIT]
unit         = "h" / "m"

; Arbitrary text (until end of line)
content      = *(%x20-7E / HTAB)

; End of line
EOL          = CRLF / LF

; Helper definitions
DIGIT        = %x30-39
WSP          = SP / HTAB
```
