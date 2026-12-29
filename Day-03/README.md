# Day 3: Waterfall and Agile

All software needs planning, design, building, testing and releasing. **Waterfall** and **Agile** are two different ways to organise this work.

By the end of this page, you will know:

- how Waterfall works, and when it is a good choice
- how Agile works, and what makes it different
- what Scrum and Kanban are
- how to choose the right way for a project

## Contents

1. [The main difference](#1-the-main-difference)
2. [Waterfall](#2-waterfall)
3. [Agile](#3-agile)
4. [Side by side](#4-side-by-side)
5. [Scrum](#5-scrum)
6. [One two-week sprint](#6-one-two-week-sprint)
7. [User stories and priorities](#7-user-stories-and-priorities)
8. [Kanban](#8-kanban)
9. [How to choose](#9-how-to-choose)
10. [Common misunderstandings](#10-common-misunderstandings)
11. [Summary](#11-summary)

---

## 1. The main difference

Imagine that a company wants an app to order food online.

- **Waterfall:** the team plans the whole app, designs the whole app, builds it, tests it and delivers it. The customer usually sees the working app near the end.
- **Agile:** the team first builds a small version, for example only the menu and one way to order. The customer tries it and gives feedback. Then the team builds the next part.

Both teams do the same kinds of work. The difference is **how much they do at once** and **how early they get feedback**.

## 2. Waterfall

In Waterfall, the work moves through phases, one after the other. Each phase is normally finished and approved before the next one starts.

```mermaid
flowchart TD
    A[Requirements] --> B[Design]
    B --> C[Build]
    C --> D[Test]
    D --> E[Deliver]
    E --> F[Maintain]
```

**What is good about it**

- the plan, the cost and the dates are discussed at the beginning
- the work is usually well documented
- it is easy to see which phase the project is in
- it works well when approvals and contracts are important

**What is difficult**

- people often do not know exactly what they need at the beginning
- the customer usually sees the working product near the end
- going back to change earlier decisions can be costly
- a delay in one phase can delay the phases that depend on it
- some problems are found late, because testing comes late

**Where it fits**

- the requirements are clear and stable
- formal approvals and documentation are important
- major changes later would be very expensive

Examples: a system that must follow fixed rules or laws, a project with a fixed contract, or software for a machine that can't be changed easily after it is delivered.

## 3. Agile

Agile is **a set of values and principles**, not one fixed process. It was described in 2001 in a short text called the **Agile Manifesto**. Its main idea is to deliver in small parts, get feedback often and adapt.

```mermaid
flowchart LR
    A[Plan a small part] --> B[Build and test it]
    B --> C[Show it]
    C --> D[Get feedback]
    D --> A
```

Each round is called an **iteration**. At the end of a round there should be something that works, not only documents. This working part is called an **increment**.

**What the Agile Manifesto values, in simple words**

| More important | Still important |
|---|---|
| People, and how they work together | Processes and tools |
| Software that works | Long documentation |
| Working together with the customer | Negotiating the contract |
| Reacting to change | Following a plan |

The things on the right still have value. The things on the left matter more.

**What is good about it**

- users can see and use something early
- feedback can reveal problems early, when they are usually cheaper to fix
- the plan can change when the team learns something new
- the most important work is done first

**What is difficult**

- the customer must take part often
- the final cost and date are harder to promise at the beginning
- without clear priorities, the work never seems to end
- the team needs discipline: small steps, good tests, honest feedback

**Where it fits**

- the requirements are still changing
- early feedback is possible and useful
- the product can be delivered in small parts

Examples: a new mobile app, an online shop, or an internal tool that people use every day.

## 4. Side by side

| | Waterfall | Agile |
|---|---|---|
| **Planning** | Most planning happens upfront | Planning continues throughout |
| **Customer feedback** | Often at major milestones | Frequent |
| **Changes** | Can be costly later | Easier to accommodate between iterations |
| **Problems** | Some may be discovered late | Feedback can reveal problems earlier |
| **Testing** | Mostly after the build phase | In every iteration |
| **Delivery** | Often one major delivery | Frequent, smaller increments |
| **Documentation** | Detailed, before the work starts | As much as is useful |
| **Best when** | Requirements are stable | Requirements are evolving |

## 5. Scrum

**Scrum** is a popular Agile framework. It gives a team clear roles, regular meetings and a fixed rhythm.

The work is done in **sprints**. A sprint has a fixed length of one month or less, and many teams use two weeks.

### The Scrum team

| Role | Responsible for |
|---|---|
| **Product Owner** | Deciding what is most valuable, and ordering the product backlog |
| **Scrum Master** | Helping the team use Scrum well and removing obstacles |
| **Developers** | Building a working increment in every sprint. This includes everybody who does the work, such as programmers and testers |

### The lists and the result

| Name | What it is |
|---|---|
| **Product backlog** | The ordered list of everything that may be needed in the product |
| **Sprint backlog** | The sprint goal, the work selected for this sprint, and the plan to complete it |
| **Increment** | The working result, ready to use |
| **Definition of Done** | The checks that say when work is really finished, for example "tested, reviewed and documented" |

### The events

| Event | When | Purpose |
|---|---|---|
| **Sprint Planning** | At the start of the sprint | Agree on the sprint goal and choose the work |
| **Daily Scrum** (stand-up) | Every day, 15 minutes | Check the progress towards the goal, adapt the plan and find blockers |
| **Sprint Review** | Near the end of the sprint | Show the result and gather feedback |
| **Sprint Retrospective** (retro) | At the very end of the sprint | Discuss how the team can work better |

## 6. One two-week sprint

Two weeks have **10 working days**.

| Day | What happens |
|---|---|
| Day 1 | **Sprint Planning.** The team agrees on a goal: "Customers can cancel an order." |
| Days 1 to 10 | **Build and test.** There is a short Daily Scrum every day. |
| Day 10 | **Sprint Review.** The team shows the cancel button to the people who asked for it. They like it, but they also want to give a reason. This idea goes into the product backlog. |
| Day 10 | **Sprint Retrospective.** The team saw that testing started too late. Next time, they will test each part as soon as it is ready. |

Then the next sprint begins.

## 7. User stories and priorities

Agile teams often describe work as a **user story**. It says who needs something, what they need and why:

> As a **customer**, I want to **cancel my order within 5 minutes**, so that **I don't pay for a mistake**.

A story also needs **acceptance criteria**, so everybody knows when it is done:

- the **Cancel** button is visible for 5 minutes after ordering
- after 5 minutes, cancelling is refused with a clear message
- the money is returned automatically

There is always more work than time, so the team must **prioritise**. One simple method is called **MoSCoW**:

| Group | Meaning | Example |
|---|---|---|
| **Must have** | The product does not work without it | Customers can place an order |
| **Should have** | Important, but there is another way for now | Customers can cancel an order |
| **Could have** | Nice to have | Customers can choose a dark theme |
| **Won't have this time** | Not now | Orders in ten languages |

## 8. Kanban

**Kanban** is a method for visualising work and managing its flow. It has no fixed sprints. Work moves across a board, and new work starts when there is free space.

| To do | In progress (max. 2) | In review (max. 2) | Done |
|---|---|---|---|
| Dark theme | Cancel an order | New menu page | Login |
| Reason list | Refund by payment API | | Search |

The numbers are limits for **work in progress (WIP)**. In this example, "In progress" is full, so nobody starts a new task there. The team first helps to finish what is already open.

**Scrum or Kanban?**

| | Scrum | Kanban |
|---|---|---|
| Rhythm | Fixed sprints | Continuous flow |
| New work | Planned for the next sprint. Changes during a sprint must not put the sprint goal at risk | Can start when there is free space |
| Roles | Product Owner, Scrum Master, Developers | No new roles required |
| Often used for | Building a product step by step | Support, operations and work that arrives at any time |

Some teams mix both.

## 9. How to choose

Ask these questions about the project:

| Question | If yes, think about |
|---|---|
| Are the requirements clear, and will they stay the same? | Waterfall |
| Do laws, contracts or approvals need a full plan first? | Waterfall, or a mix |
| Will late changes be very expensive or impossible? | Waterfall, or a mix |
| Are people still finding out what they need? | Agile |
| Can we show something useful after a few weeks? | Agile |
| Can users give feedback often? | Agile |

Many companies use a mix. For example, the budget and the main dates are fixed at the beginning, and the software is built in sprints.

No way is always better. The right choice depends on the requirements, the risks and how much change is expected.

## 10. Common misunderstandings

| People say | What is true |
|---|---|
| "Agile means no planning." | Agile teams plan often, in smaller steps. |
| "Agile means no documentation." | They write what is useful. |
| "Agile is always faster." | It helps the team learn and deliver value earlier. The whole project is not always shorter. |
| "Agile and Scrum are the same." | Agile is a set of values and principles. Scrum is one way to work with them. |
| "Waterfall is old and wrong." | It can still be a good choice when the requirements are stable. |
| "The stand-up is a report for the manager." | It is for the team, to plan the next 24 hours. |
| "We have daily meetings, so we are Agile." | Without working increments and real feedback, it is only a meeting. |

## 11. Summary

- **Waterfall:** plan upfront and deliver in phases.
- **Agile:** build in iterations and learn from feedback.
- **Scrum** organises Agile work in sprints, with clear roles and events.
- **Kanban** shows the work on a board and limits how much is open at once.
- The right choice depends on the project.

### Words to remember

| Word | Meaning |
|---|---|
| Iteration | One round of planning, building and getting feedback |
| Sprint | A fixed-length iteration in Scrum |
| Increment | A working result that adds to the earlier ones |
| Product backlog | The ordered list of work for the product |
| Sprint backlog | The goal, the selected work and the plan for one sprint |
| User story | A short description of a need, from the view of the user |
| Acceptance criteria | The conditions that must be true before a story is done |
| Definition of Done | The quality checks for all finished work |
| WIP limit | The maximum number of open tasks |
| Blocker | Something that stops the work |
