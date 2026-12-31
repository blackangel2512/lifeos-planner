# SmartTask Planner – An Intelligent Task Scheduling Application

SmartTask Planner is a command-line productivity application that combines a traditional to-do list with automatic task scheduling.

Users can create and manage tasks with deadlines, priorities, and estimated durations. The application automatically distributes unfinished tasks across available time slots, detects scheduling conflicts, and suggests alternative schedules.

The goal is to help users organize their workload efficiently while exploring algebraic effects and handlers in Effekt.

## Must-have

- Create, edit, delete, and complete tasks.
- Assign priorities, deadlines, and estimated durations to tasks.
- Define available working hours for each day.
- Automatically schedule tasks into available time slots.
- Prioritize urgent tasks while respecting deadlines and available time.
- Detect scheduling conflicts and report tasks that cannot be scheduled.
- Display a daily and weekly overview of scheduled tasks.
- Save and load tasks and schedules from a local file.
- Handle invalid user input and provide meaningful error messages.

## Can-have

- Graphical user interface (GUI) with an interactive task list and calendar view.
- Recurring tasks and subtasks.
- Task categories and project grouping.
- Different scheduling strategies (deadline-first, priority-first).
- Undo and redo functionality.
- Automatic rescheduling when tasks are delayed.
- Productivity statistics and workload analysis.
- Export schedules to a calendar-compatible format.

## Will-not-have

- Multi-user support or collaboration.
- Google Calendar or Outlook integration.
- Cloud synchronization.
- AI-based scheduling using external APIs.
- Mobile application.

## Effects and Handlers

The application will use custom effects and handlers to separate task management, scheduling decisions, and error handling.

**Task Management Effect**

- Provides operations for accessing and updating tasks.
- A stateful handler manages the current task collection.
- A separate test handler can provide predefined task data.

**Scheduling Decision Effect**

- Represents decisions between alternative available time slots.
- Different handlers can implement scheduling strategies such as earliest-available scheduling or priority-based selection.
- A search-based handler may explore multiple scheduling alternatives.

**Scheduling Conflict Effect**

- Signals situations where a task cannot be scheduled within its deadline.
- A handler collects conflicts and presents them to the user without terminating the application.

**Persistence Effect**

- Abstracts reading and writing task data.
- One handler uses the local filesystem.
- Another handler uses in-memory data for testing.

## FFI and Libraries

The project aims to minimize FFI usage and implement the scheduling algorithm directly in Effekt.

Planned standard library functionality:

- `list` for storing and processing tasks.
- `map` for organizing task data where appropriate.
- `io` for command-line interaction.
- `io/filesystem` for saving and loading data.

The current plan is to use existing standard library functionality without additional FFI bindings.

Any required date and time calculations will initially use a simplified representation based on days and minutes.

If a graphical interface is implemented, additional UI libraries or minimal FFI bindings may be required. These will be evaluated separately.

## Implementation Scope

The application will initially use a terminal interface and a deterministic scheduling algorithm. A graphical interface and more advanced optimization techniques will only be considered after the core functionality is complete.
