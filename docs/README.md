<div align="center">

# 📐 WanderGuides: Design Documentation

**Software engineering documentation for WanderGuides, a tourist guide hiring platform focused on Bangladesh.**

Every diagram on these pages was written from the actual source code: the SQL schema and migrations, the views, procedures and triggers, and the Express routes, middleware and controllers.

</div>

## Contents

| # | Document | Contains |
| --- | --- | --- |
| 1 | [**Software Requirements Specification**](01-requirements.md) | Problem statement, scope, actors, 30 functional and 10 non-functional requirements, 16 business rules |
| 2 | [**Use Case Model**](02-use-cases.md) | Use case diagram, actor matrix, detailed use case specifications, user stories |
| 3 | [**Database Design**](03-database-design.md) | **ERD** of 18 tables, relationship cardinalities, data dictionary, normalization (3NF), indexes, constraints, views, procedures and triggers |
| 4 | [**UML Diagrams**](04-uml-diagrams.md) | **Class diagrams**, 5 **sequence diagrams**, 2 **activity diagrams**, 5 **state machine diagrams** |
| 5 | [**Data Flow Diagrams**](05-data-flow-diagrams.md) | DFD Level 0 (context), Level 1, Level 2 (booking) |
| 6 | [**System Architecture**](06-architecture.md) | Layered architecture, **component diagram**, **deployment diagram**, CI/CD pipeline, security design, RBAC matrix |
| 7 | [**REST API Reference**](07-api-reference.md) | All 79 endpoints and 10 Socket.IO events with auth, roles, parameters and error codes |
| 8 | [**Testing and Project Plan**](08-testing-and-project-plan.md) | Automated and manual test cases, requirements traceability matrix, **Gantt chart**, future work |
| 9 | [**Database Concepts in Practice**](09-database-concepts.md) | Transactions and ACID, isolation levels and locks, optimistic concurrency, procedures, triggers, views, joins, aggregation, constraints, indexes, with the real SQL |

## Diagram index

| Diagram | Type | Location |
| --- | --- | --- |
| Entity Relationship Diagram | Database | [3.1](03-database-design.md#31-entity-relationship-diagram-erd) |
| Use case diagram | UML behavioural | [2.1](02-use-cases.md#21-use-case-diagram) |
| Domain class diagram | UML structural | [4.1](04-uml-diagrams.md#41-class-diagram-domain-model) |
| API-layer class diagram | UML structural | [4.2](04-uml-diagrams.md#42-class-diagram-api-layer) |
| Sequence: login and role check | UML interaction | [4.3](04-uml-diagrams.md#43-sequence-diagram-login-and-role-check) |
| Sequence: book a tour package | UML interaction | [4.4](04-uml-diagrams.md#44-sequence-diagram-book-a-tour-package) |
| Sequence: custom tour and bid acceptance | UML interaction | [4.5](04-uml-diagrams.md#45-sequence-diagram-custom-tour-and-bid-acceptance) |
| Sequence: real-time chat message | UML interaction | [4.6](04-uml-diagrams.md#46-sequence-diagram-real-time-chat-message) |
| Sequence: review and rating update | UML interaction | [4.7](04-uml-diagrams.md#47-sequence-diagram-review-and-rating-update) |
| Activity: tourist plans a trip | UML behavioural | [4.8](04-uml-diagrams.md#48-activity-diagram-tourist-plans-a-trip) |
| Activity: guide handles a booking | UML behavioural | [4.9](04-uml-diagrams.md#49-activity-diagram-guide-handles-a-booking) |
| State machines (booking, payment, request, bid, verification) | UML behavioural | [4.10 – 4.14](04-uml-diagrams.md#410-state-machine-booking-status) |
| DFD Level 0, 1, 2 | Structured analysis | [5](05-data-flow-diagrams.md) |
| Layered architecture | Architecture | [6.1](06-architecture.md#61-architectural-style) |
| Component diagram | UML structural | [6.2](06-architecture.md#62-component-diagram) |
| Deployment diagram | UML structural | [6.3](06-architecture.md#63-deployment-diagram) |
| CI/CD pipeline | DevOps | [6.4](06-architecture.md#64-cicd-pipeline) |
| Gantt chart | Project management | [8.4](08-testing-and-project-plan.md#84-project-timeline) |
| Transaction flow, locking sequence, trigger flow | Database | [9.1, 9.2, 9.5](09-database-concepts.md) |

> All diagrams are written in [Mermaid](https://mermaid.js.org/), so GitHub renders them directly and they can be edited as text next to the code.
