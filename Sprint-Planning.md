# Sprint Planning and Reviews

**Team:** Keya, Uday, Amitej, Zorawar, Shivane, Armaan

**Sprint cadence:** Weekly

**Team Meeting day:** Every Thursday 2-5

---

## Sprint 1: Planning and Design (ending October 16)

### Goals
Complete CRC cards, UI design, storyboards, and risk/priority assessment before starting implementation.

### Planned Work and Assignments

| Deliverable | Assigned To | Details |
|---|---|---|
| CRC cards | Whole team (refined by Keya, Uday) | The group worked through the CRC cards together in a joint session. Keya, Amitej, and Uday then refined the ideas discussed and wrote them up as cards. |
| Halfway checkpoint scoping | Amitej, Uday | Decided what is needed for the halfway checkpoint, and assigned user story points and risk levels. |
| UI mockup (Figma) | Keya | Created the UI mockup in Figma. |
| Storyboards | Zorawar, Armaan | Storyboard with a description of each page, and the user stories each page satisfies. |
| Major app flows | Shivane | Defined the major flows of the app. |

### Sprint Review
All planned deliverables (CRC cards, Figma UI design, storyboards, risk levels, and app flows) were completed by October 16. The team then moved on to implementation.

---

## Sprint 2: Architecture and Implementation Kickoff (October 23)

### Planning Session (October 23)
The whole team met in person to:
- Discuss the UML and settle the overall structure of the app
- Decide which model classes we need
- Decide how data will be accessed

The team then met almost every day that week to:
- Discuss modifications to the UI
- Plan user flows on the whiteboard
- Work out how the frontend and backend will converge

### Planned Work and Assignments

| Task | Assigned To | Details |
|---|---|---|
| Firestore setup | Amitej, Uday | Set up Firestore as our database. |
| Model classes | Keya | Created all model classes. |
| Reusable UI components | Keya, Amitej | Built UI components to be reused across app screens. |
| Database class | Uday | Built the database class that interacts with Firestore. All model classes go through it. |
| Isolated screens | Armaan, Zorawar, Shivane | Built individual screens using the shared UI components. |
| ViewModel integration | Amitej | Combined the screens and database functions using a ViewModel. Set up anonymous authentication, creates the database object instance, and passes the user object to the ViewModel so screens (composables) can communicate with the database. |
| App policies screen, search bar, filters | Uday | Implemented these and handled most of the database interactions. |
| View and cancel reservations flow | Keya | Created the flow for users to view their reservations and cancel them. |

### Process
Everyone worked individually on their divided tasks and kept the rest of the team updated on progress.

---

## Sprint 3: Current Sprint (November 5)

### Planned Work and Assignments

| Task | Assigned To |
|---|---|
| Refine the UML | Armaan |
| Update storyboards | Zorawar, Shivane |
| Implement remaining user flows | Keya, Uday, Amitej |

### Sprint Review
All planned deliverables were completed by November 6th