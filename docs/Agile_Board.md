# Agile Board Mapping

Project: **Student Activity Management System**

## Board columns

| Column | Meaning | Entry condition |
|---|---|---|
| Backlog | Stories identified but not yet selected for a sprint. | Story is recorded and prioritised when possible. |
| To Do | Stories selected and ready to begin. | Story satisfies the Definition of Ready. |
| In Progress | Stories actively being worked on. | A team member has started implementation. |
| Review | Work is awaiting code review, testing, or stakeholder validation. | Implementation is complete and ready for review/testing. |
| Done | Fully completed stories. | All Definition of Done checks are satisfied. |

## Initial board mapping (recommended for a new assignment)

Because this practical creates requirements and documentation rather than implementing the full software, the honest initial state is to keep all ten software stories in **Backlog**. Move them to other columns only when the team actually starts and completes the corresponding work.

```mermaid
flowchart LR
    subgraph B["Backlog"]
      B1["US-01 Student registration"]
      B2["US-02 Secure login"]
      B3["US-03 View events"]
      B4["US-04 Search and filter events"]
      B5["US-05 Register for event"]
      B6["US-06 Cancel registration"]
      B7["US-07 Create event"]
      B8["US-08 Update or cancel event"]
      B9["US-09 Participation reports"]
      B10["US-10 Export reports"]
    end
    subgraph T["To Do"]
      T1["No story selected yet"]
    end
    subgraph IP["In Progress"]
      IP1["No story started yet"]
    end
    subgraph R["Review"]
      R1["No story awaiting review"]
    end
    subgraph D["Done"]
      D1["No software story completed yet"]
    end
```

## Optional example after sprint planning

This is only an example to show how cards move across a board. Use these statuses only if they match the team's real progress.

| Backlog | To Do | In Progress | Review | Done |
|---|---|---|---|---|
| US-10 | US-01, US-02, US-03, US-04, US-07, US-08, US-09 | US-05 | US-06 | Keep empty until DoD is met |

## How to create the board in GitHub Projects

1. Open GitHub and sign in.
2. Open your profile and select **Projects**.
3. Select **New project**, choose the **Board** layout, enter `Student Activity Management Board`, and create the project.
4. Configure the Status field so that the board has these five values: `Backlog`, `To Do`, `In Progress`, `Review`, and `Done`.
5. Add the ten repository issues (US-01 to US-10) to the project.
6. Set the initial status of each story to Backlog. Later, move each card as its work progresses.
7. Take a screenshot of the actual board and add it to your assignment submission.

> The Mermaid diagram above is the required documentation diagram. GitHub may render Mermaid diagrams in Markdown files. The screenshot of your actual GitHub Projects board is stronger evidence that you completed the hands-on board task.
