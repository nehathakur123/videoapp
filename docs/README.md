# Documentation Index

Teaching documentation for the **Student Placement Management System**.

Read these documents in order. Each builds on the previous one, matching how industry teams move from business need to production.

| Order | Document | What you learn |
|------:|----------|----------------|
| 1 | [BRD.md](BRD.md) | Problem, scope, actors, functional/non-functional requirements, business rules |
| 2 | [architecture.md](architecture.md) | Modular monolith, BFF, auth flows, Docker, CI/CD, production layout |
| 3 | [user-stories.md](user-stories.md) | Epics, user stories, acceptance criteria, tasks, Definition of Done |
| 4 | [database-design.md](database-design.md) | ER diagram, seven core tables, constraints, indexes, migrations |
| 5 | [project-layout.md](project-layout.md) | Repository structure and layer responsibilities |
| 6 | [hardware-software.md](hardware-software.md) | Laptop, tools, accounts, and teaching production sizing |
| 7 | [execution-deployment-flow.md](execution-deployment-flow.md) | End-to-end industry workflow and 10 course phases |

## Guiding principle

Keep the **business domain simple**. Make the **engineering workflow complete**.

One feature — *Student applies for a placement drive* — can teach BRD → story → task → migration → API → service → UI → tests → PR → CI → Docker → deploy → smoke test.
