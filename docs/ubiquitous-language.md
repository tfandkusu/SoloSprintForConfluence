# Ubiquitous Language

This document lists the domain terms used in SoloSprintForTeamDocs.

## Core Domain

| Term | Meaning |
| --- | --- |
| SoloSprintForTeamDocs | A personal task management tool that uses normal Team Docs documents for relative estimation, cycles, and velocity tracking. |
| Team Docs document | The normal document used as the task management surface. In the current implementation, this is backed by a Confluence page. |
| Confluence page | The external page read and updated by the application. It is identified by the configured page identifier. |
| Document manager | An abstraction that reads sprint information from a document and overwrites the document with updated sprint information. |
| Confluence document manager | A document manager implementation backed by the Confluence API. |

## Sprint

| Term | Meaning |
| --- | --- |
| Sprint | A domain model that contains the sprint start day, task list, and point totals. |
| Start day | The date when the sprint starts. |
| Done point | The total points of tasks whose status is `DONE`. |
| Remaining point | The total points of tasks whose status is not `DONE`. |
| All point | The total points of all tasks in the sprint. |
| Sprint information block | A leading Confluence code macro containing sprint metadata such as start day and point totals. |

## Task

| Term | Meaning |
| --- | --- |
| Task | A unit of work represented independently of the document format. |
| Task number | The task identifier shown as `#7` in a heading or list output. New tasks use the next configured task number. |
| Title | The human-readable task name. |
| Point | The relative estimate for a task. It is shown as `[3]` in a heading or list output and must be 1 or greater. |
| Due date | The date by which a task is due. It is stored in a Confluence `time` element and shown as an ISO date in list output. |
| Deadline | The user-provided date expression used to update a task due date. It is parsed into an ISO date. |
| Status | The workflow state of a task. |
| Body | The free-form HTML content under a task heading. |
| Task heading | The Confluence `h1` heading that represents a task, including its task number, point, title, due date, and status macro. |
| Task section | A task heading and the body content that follows it until the next task heading. |

## Task Status

| Term | Meaning |
| --- | --- |
| `TODO` | A task that has not started. Unsupported document status names are treated as `TODO` when read. |
| `PROGRESS` | A task that is in progress. |
| `REVIEW` | A task that is under review. |
| `DONE` | A completed task. Sorting places `DONE` tasks after non-done tasks. |
| Status macro | The Confluence status macro used to render a task status in the document. |

## Processes

| Term | Meaning |
| --- | --- |
| Create task | Adds a new task to the top of the configured document and increments the configured task number after a successful write. |
| List tasks | Returns tasks for display. By default, it returns only non-done tasks; with the all scope, it returns every task. |
| Sort tasks | Sorts task sections by completion state and due date, placing non-done tasks first and missing due dates last. |
| Update task status | Changes the status of the matching task while preserving all other task fields. |
| Update task due date | Changes the due date of the matching task while preserving all other task fields. |
| Update task point | Changes the point of the matching task while preserving all other task fields and recalculating sprint point totals. |
| End sprint | A reserved process for closing out a sprint. It is currently a placeholder. |

## Configuration

| Term | Meaning |
| --- | --- |
| Runtime configuration file | The local file that stores the settings needed to run the command-line tool. |
| Confluence URL | The Confluence or Atlassian URL. |
| Authentication token | The token used for Confluence authentication. |
| Atlassian account email | The email address used with the Atlassian account. |
| Page identifier | The Confluence page identifier used as the document backing store. |
| Next task number | The next task number to assign when creating a task. |
