# Primary User Flow

## Goal
A student adds a study task and confirms that it appears in the task list.

```mermaid
flowchart TD
    A[Open app] --> B[Welcome / Sign in]
    B --> C[Home dashboard]
    C --> D{What does the student need?}
    D -->|View tasks| E[Task list]
    D -->|Add a task| F[Add task form]
    D -->|Plan week| G[Weekly schedule]
    D -->|Check progress| H[Progress summary]
    F --> I[Enter title and due date]
    I --> J[Save task]
    J --> E
    E --> K[Select task]
    K --> L[View task details]
    L --> C
```

## Main navigation
- **Home:** today's focus and summary
- **Tasks:** upcoming and completed tasks
- **Add:** create a task
- **Schedule:** weekly study plan
- **Progress:** completed work summary

## Key interaction decisions
- The primary action, “Add task”, is visible from the dashboard.
- Required fields are limited to task title and due date.
- Save returns the student to the task list so the result is visible.
