# Day 2: How is software made? (SDLC)

**SDLC** means **Software Development Life Cycle**. It is the path that software follows, from the first idea to daily use, and then to the next improvement.

By the end of this page, you will know:

- why teams follow steps instead of starting with code
- what happens in each step, who does it and what comes out of it
- what goes wrong when a step is skipped
- why it is called a cycle

## Contents

1. [Why we need a process](#1-why-we-need-a-process)
2. [The six steps](#2-the-six-steps)
3. [Plan](#3-plan)
4. [Design](#4-design)
5. [Build](#5-build)
6. [Test](#6-test)
7. [Release](#7-release)
8. [Maintain](#8-maintain)
9. [One feature, from idea to users](#9-one-feature-from-idea-to-users)
10. [Who does what](#10-who-does-what)
11. [What happens when a step is skipped](#11-what-happens-when-a-step-is-skipped)
12. [Common misunderstandings](#12-common-misunderstandings)
13. [Summary](#13-summary)

---

## 1. Why we need a process

Writing code is only one part of making software. A team also has to answer questions like these:

- What do people really need?
- What should we build first?
- How will the parts fit together?
- How do we know that it works?
- How do we give it to users safely?
- Who fixes it when it breaks at night?

Without a process, each person answers these questions differently. The team may build the wrong thing, find problems too late, or not know who is responsible.

There is also a cost reason. A mistake is usually cheap to fix early and expensive to fix late:

| When the mistake is found | What has to be changed |
|---|---|
| While planning | A few sentences |
| While designing | A drawing |
| While building | Some code |
| While testing | Code, and the tests are run again |
| After the release | Code, tests, a new release, maybe wrong data, and the trust of the users |

## 2. The six steps

```mermaid
flowchart LR
    P[1. Plan] --> D[2. Design]
    D --> B[3. Build]
    B --> T[4. Test]
    T --> R[5. Release]
    R --> M[6. Maintain]
    M -. new needs and problems .-> P
```

| Step | The question it answers | What comes out of it |
|---|---|---|
| **Plan** | What do we need, and why? | Requirements |
| **Design** | How will it look and work? | Diagrams and decisions |
| **Build** | How do we make it? | Working code |
| **Test** | Does it work as expected? | Test results and fixed bugs |
| **Release** | How do users get it? | A new version in use |
| **Maintain** | Does it keep working? | Fixes, updates and new ideas |

Different books and companies use different names, and some show five or seven steps. For example, "Plan" is sometimes split into planning and requirements analysis, and "Release" is often called deployment. The idea stays the same.

On this page, we will use one example: **a food ordering app wants to let customers cancel an order**.

## 3. Plan

**Goal:** understand the problem before thinking about the solution.

**What happens**

- talk to users and to the business
- write down what is needed
- decide what is most important
- check if it is possible with the time, people and money available
- agree on what is included and what is not (the **scope**)

**What comes out: requirements.** There are two kinds:

| Kind | What it describes | Example |
|---|---|---|
| **Functional** | What the software must do | A customer can cancel an order within 5 minutes |
| **Non-functional** | How well it must do it | The answer must come in less than 2 seconds |

A good requirement can be checked. Compare these two:

- "Cancelling should be easy and fast." Nobody can prove that this is done.
- "A customer can cancel in two clicks, up to 5 minutes after ordering." Everybody can check this.

## 4. Design

**Goal:** decide how it will look and how it will work, before writing code.

| Part of the design | What is decided | Example |
|---|---|---|
| User interface | What the user sees | A **Cancel order** button on the order page |
| Architecture | Which parts are needed and how they talk | The frontend asks the backend, and the backend asks the payment system |
| API | The requests and the answers | `POST /orders/1042/cancel` |
| Data | What is stored | A new order status: `cancelled` |
| Security | Who may do what | Customers can cancel only their own orders |

**What comes out:** diagrams, screen drawings and written decisions.

The design should also cover what happens when things go wrong. For example, what if the kitchen has already started cooking? What if the payment system does not answer?

## 5. Build

**Goal:** turn the design into working software.

**What happens**

- developers split the work into small tasks
- they write the code, and small tests for it
- they save every change in **version control**, such as Git, so the team can see who changed what and go back if needed
- another developer reads the change before it is accepted (a **code review**)
- the code is turned into something that can run (a **build**)

**What comes out:** working code, and a build that is ready to be tested.

Small changes are easier to review, test and fix than one very big change.

## 6. Test

**Goal:** find problems before the users do.

| Type of test | What it checks | Example |
|---|---|---|
| **Unit test** | One small piece of code | The 5-minute rule is calculated correctly |
| **Integration test** | Several parts together | Backend and database save the status `cancelled` |
| **End-to-end test** | The whole path, like a real user | Order food, cancel it, see "Cancelled" |
| **Performance test** | Speed and many users | 1,000 people cancel at the same time |
| **Security test** | Protection from misuse | Nobody can cancel another person's order |
| **User acceptance test (UAT)** | The business or the users agree | The support team confirms that it does what they asked for |

A problem in the software is called a **bug**. When a bug is found, it is fixed, and the test is run again. Older features are tested again too, because a new change can break something that worked before. This is called **regression testing**.

Testing can show that there are bugs. It can't prove that there are none.

## 7. Release

**Goal:** give the new version to the users, safely.

Two words are often mixed up:

| Word | Meaning |
|---|---|
| **Deployment** | The new version is installed on a server |
| **Release** | The users can use it |

They often happen together, but not always. A team can deploy a feature, keep it switched off, and release it a week later.

**Good practice for a release**

- release small changes, more often
- know how to go back to the old version (a **rollback**)
- give it to a few users first, then to everybody
- tell people what has changed (the **release notes**)

## 8. Maintain

**Goal:** keep the software working and useful.

This is usually the longest step. Software can be built in a few months and used for many years.

| Type of work | Example |
|---|---|
| Fix a problem | Some customers get the refund twice |
| Update | Install a security fix for a library |
| Adapt | The payment company changes its API |
| Improve | Customers want 10 minutes instead of 5 |

The team also watches the running system: is it available, is it fast, are there errors? This is called **monitoring**.

New needs and problems found here go back to **Plan**. That is why it is a **cycle**.

## 9. One feature, from idea to users

| Step | "Cancel an order" |
|---|---|
| **Plan** | Many customers call support because they ordered by mistake. Rule: they can cancel within 5 minutes. |
| **Design** | A button on the order page, a new request in the API, a new order status, and an automatic refund. |
| **Build** | The frontend and the backend are changed. The changes are reviewed and saved in Git. |
| **Test** | Cancel after 1 minute works. Cancel after 6 minutes is refused. Another person's order can't be cancelled. |
| **Release** | First for 5% of the customers, then for everybody. |
| **Maintain** | Fewer calls to support. But some customers ask for a reason list. This goes back to Plan. |

## 10. Who does what

| Role | Main work |
|---|---|
| **Product owner** or **business analyst** | Understands the needs and decides what is most important |
| **Designer** | Plans the screens and how people use them |
| **Architect** | Plans the big technical picture |
| **Developer** | Writes, reviews and fixes code |
| **Tester** or **QA engineer** | Plans and runs tests, and reports bugs |
| **DevOps**, **platform** or **operations engineer** | Builds, releases and runs the software, often with automation |
| **Support** | Helps users and reports their problems |

In a small company, one person may do several of these jobs. In every company, the steps work best when these people talk to each other from the beginning.

## 11. What happens when a step is skipped

| Skipped step | What usually goes wrong |
|---|---|
| Plan | The team builds something that nobody asked for |
| Design | The parts do not fit together, and work is done twice |
| Build in small steps | Changes are too big to review, and problems are hard to find |
| Test | Users find the bugs |
| A careful release | One mistake reaches everybody at once |
| Maintain | The software gets slower, older and less safe |

## 12. Common misunderstandings

| People say | What is true |
|---|---|
| "Making software means writing code." | Code is one of six steps. |
| "Planning is finished when we start to code." | Plans are updated when the team learns something new. |
| "Testing is the job of the testers." | Developers test too, and quality is the job of the whole team. |
| "After the release, the project is finished." | Most of the life of the software comes after the first release. |
| "SDLC is the same as Waterfall." | SDLC describes the steps. Waterfall and Agile are different ways to organise them. |

## 13. Summary

- **SDLC** is the path from an idea to software in daily use.
- **Plan** what is needed, **design** how it will work, **build** it, **test** it, **release** it and **maintain** it.
- Mistakes are usually cheaper to fix when they are found early.
- After a release, new needs come up, and the cycle starts again.

### Words to remember

| Word | Meaning |
|---|---|
| Requirement | Something the software must do, or how well it must do it |
| Scope | What is included, and what is not |
| Version control | A system that saves every change to the code |
| Code review | Another person checks the change |
| Build | Code turned into something that can run |
| Bug | A problem in the software |
| Regression testing | Checking that old features still work |
| Deployment | Installing a new version |
| Release | Giving a new version to users |
| Rollback | Going back to the old version |
| Monitoring | Watching the running system |
