# Day 1: What is an application?

An **application** (or **app**) is software that helps people do a task. You use one when you send a message, book a train ticket, check your bank balance or order food.

By the end of this page, you will know:

- what the main parts of an application are
- what each part does
- how the parts work together when you press a button
- where to look first when something goes wrong

## Contents

1. [Types of applications](#1-types-of-applications)
2. [The four main parts](#2-the-four-main-parts)
3. [Frontend](#3-frontend)
4. [Backend](#4-backend)
5. [API](#5-api)
6. [Database](#6-database)
7. [What happens when you press "Order"](#7-what-happens-when-you-press-order)
8. [Where each part runs](#8-where-each-part-runs)
9. [What an application is made of](#9-what-an-application-is-made-of)
10. [When an application does not work](#10-when-an-application-does-not-work)
11. [Common misunderstandings](#11-common-misunderstandings)
12. [Summary](#12-summary)

---

## 1. Types of applications

| Type | Where you use it | Examples |
|---|---|---|
| Web application | In a browser. Nothing to install | Gmail, online banking, a ticket booking site |
| Mobile application | Installed on a phone | WhatsApp, a food delivery app |
| Desktop application | Installed on a computer | Microsoft Word, VLC, a code editor |

Some applications are all three. You can open the same email account in a browser, on your phone and in a desktop program.

Some applications work completely on your device, like a calculator. Most applications you use every day also need the internet, because part of the work happens on another computer called a **server**. These notes are about that second kind.

> **Server:** a computer (or a program on it) that waits for requests and answers them.
>
> **Client:** the side that sends the request, such as your browser or your phone app.

## 2. The four main parts

We will use one example on this whole page: **an app to order food online**.

```mermaid
flowchart LR
    U([User]) --> F[Frontend<br/>what you see]
    F -- request --> A[API<br/>the agreed way to ask]
    A --> B[Backend<br/>does the work]
    B --> D[(Database<br/>keeps the data)]
    D --> B
    B --> A
    A -- response --> F
```

| Part | In one line | In the food app |
|---|---|---|
| **Frontend** | The part you see and touch | The list of dishes, the cart, the **Order** button |
| **Backend** | The part that does the work | Checks the order and calculates the price |
| **API** | The agreed way for two programs to talk | "Give me the menu", "Create a new order" |
| **Database** | The part that keeps the data | Dishes, prices, customers, orders |

A simple way to remember it: think of a restaurant. The **menu** is the frontend, the **waiter** is the API, the **kitchen** is the backend and the **store room** is the database.

## 3. Frontend

The **frontend** is everything the user can see and use: pages, pictures, text, forms and buttons.

**What it does**

- shows information in a clear way
- takes input from the user, such as a click or some text
- does simple checks, for example "the phone number must have 10 digits"
- sends requests to the backend and shows the answer

**What it is built with**

| For | Common tools |
|---|---|
| Web pages | HTML (content), CSS (look), JavaScript (behaviour) |
| Bigger web apps | React, Angular, Vue |
| Android apps | Kotlin, Java |
| iPhone apps | Swift |

**Important:** the user can read and change anything in the frontend, because it runs on their own device. So passwords and secret keys never belong there, and the final price must never be decided there.

## 4. Backend

The **backend** is the program that does the real work. It runs on a server, so the user never sees it.

**What it does**

- checks who the user is (**authentication**) and what they may do (**authorization**)
- follows the business rules, for example "free delivery above 500 rupees"
- reads from the database and writes to it
- talks to other systems, such as payment, SMS or maps
- sends an answer back to the frontend

**What it is built with:** Java, Python, JavaScript (Node.js), Go, C#, PHP and many more.

**Why check things again in the backend?** The frontend already checked the phone number, but somebody could send a request without using the frontend at all. The backend must never trust what it receives. It checks everything itself.

## 5. API

**API** means **Application Programming Interface**. It is a set of rules that says what one program can ask another program, how to ask, and what the answer looks like.

The API is not a separate machine. In most applications, the backend **offers** the API and the frontend **uses** it.

Most web APIs use **HTTP**, the same protocol your browser uses to open websites.

### A real request and response

The frontend asks for a new order:

```http
POST /orders HTTP/1.1
Host: api.example.com
Content-Type: application/json

{
  "dish": "Masala dosa",
  "quantity": 2
}
```

The backend answers:

```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "orderId": 1042,
  "total": 120,
  "status": "confirmed"
}
```

The text between `{` and `}` is **JSON**, a simple format for sending data. People can read it, and programs can too.

### Methods: what do you want to do?

| Method | Meaning | Example |
|---|---|---|
| `GET` | Read something | `GET /menu` |
| `POST` | Create something new | `POST /orders` |
| `PUT` | Replace something | `PUT /orders/1042` |
| `PATCH` | Change a part of something | `PATCH /orders/1042` |
| `DELETE` | Remove something | `DELETE /orders/1042` |

### Status codes: how did it go?

| Code | Meaning | Example |
|---|---|---|
| `200` | OK | Here is the menu |
| `201` | Created | Your order is saved |
| `400` | The request is wrong | The quantity is missing |
| `401` | Not logged in | Please log in first |
| `403` | Not allowed | You can't see another person's order |
| `404` | Not found | There is no order with this number |
| `500` | Something failed in the backend | An error in the code |
| `503` | The service is not available now | The backend is overloaded or down |

An easy rule: codes that start with **2** are good, codes that start with **4** usually mean the request has a problem, and codes that start with **5** mean the server has a problem.

## 6. Database

The **database** stores the data and keeps it safe, even when the app is closed or the server restarts.

For example, the orders can be stored in a table:

| order_id | customer | dish | quantity | status |
|---|---|---|---|---|
| 1041 | Asha | Idli | 3 | delivered |
| 1042 | Ravi | Masala dosa | 2 | confirmed |

The backend can ask for the orders of one customer, in a language called **SQL**:

```sql
SELECT dish, quantity, status
FROM orders
WHERE customer = 'Ravi';
```

### Two big families

| | Relational (SQL) | Non-relational (NoSQL) |
|---|---|---|
| Data is stored as | Tables with fixed columns | Documents, key and value pairs, graphs and more |
| Good for | Data with clear structure and links, such as orders and payments | Data that changes shape often, or very large and simple data |
| Examples | PostgreSQL, MySQL, Oracle | MongoDB, Redis, Cassandra |

One type is not better than the other, and many applications use both.

**Important:** the frontend should not talk to the database directly. Every request goes through the backend, which checks it first.

## 7. What happens when you press "Order"

```mermaid
sequenceDiagram
    actor User
    participant F as Frontend
    participant B as Backend (API)
    participant D as Database
    User->>F: Presses "Order"
    F->>B: POST /orders
    B->>B: Is the user logged in? Is the order correct?
    B->>D: How many are left? What is the price?
    D-->>B: 40 left, 60 rupees each
    B->>D: Save order 1042
    D-->>B: Saved
    B-->>F: 201 Created
    F-->>User: "Your order is confirmed"
```

1. You press **Order** in the frontend.
2. The frontend sends a request to the API of the backend.
3. The backend checks that you are logged in and that the order is correct.
4. It asks the database for the stock and the price.
5. It saves the new order in the database.
6. It sends an answer back.
7. The frontend shows "Your order is confirmed".

All of this usually takes less than one second.

## 8. Where each part runs

| Part | Where it runs |
|---|---|
| Frontend | On the user's device, in the browser or in the phone app |
| Backend | On a server |
| Database | On a server, often a different one from the backend |

The files of a web frontend are also **stored** on a server. The browser downloads them first, then runs them on your device.

When an application is split into frontend, backend and database like this, it is called a **three-tier architecture**. The parts are separate, so a team can change, fix or grow one of them with less effect on the others.

## 9. What an application is made of

An application is more than its code. It needs all of these to run:

| Piece | What it is | Example |
|---|---|---|
| **Code** | The instructions written by developers | The rule that calculates the total |
| **Dependencies** | Ready-made code that the app uses | A library that creates PDF bills |
| **Runtime** | The program that runs the code | Node.js, Python, Java |
| **Configuration** | Settings that can change without changing the code | The address of the database |
| **Secrets** | Settings that must stay private | The database password |
| **Data** | What users create and save | Customers and orders |

If one piece is missing or has the wrong version, the app may work on one computer and fail on another.

## 10. When an application does not work

Follow the path of the request. This table is a good first guess, not a final answer.

| What you see | Look here first |
|---|---|
| The page is blank, or a button does nothing | Frontend |
| "No internet" or the page can't be reached | The network, or the server is down |
| Error `401` or `403` | Login or permissions |
| Error `404` | The address is wrong, or the item does not exist |
| Error `500` | Backend: read its logs |
| Everything is slow | Often the database or the backend |
| The page works, but the data is wrong | Backend rules, or the data itself |

## 11. Common misunderstandings

| People say | What is true |
|---|---|
| "The API is the database." | The API is the way to ask. The database keeps the data. |
| "The API is the backend." | The backend is the program. The API is the set of rules it offers to others. |
| "Frontend means website." | A phone app has a frontend too. |
| "The app is on my phone, so my data is there." | Often the data is on a server. That is why you still have it after you change your phone. |
| "The frontend checked it, so it is safe." | The backend must check everything again. |

## 12. Summary

- An **application** is software that helps people do a task.
- The **frontend** is what you see.
- The **backend** does the work and follows the rules.
- The **API** is the agreed way for programs to talk to each other.
- The **database** keeps the data.
- A request goes from the frontend to the backend, then to the database, and the answer comes back the same way.
- An application is not only code. It also needs dependencies, a runtime, configuration, secrets and data.

### Words to remember

| Word | Meaning |
|---|---|
| Client | The side that asks |
| Server | The side that answers |
| Request | The question |
| Response | The answer |
| HTTP | The protocol that most web applications use to talk |
| JSON | A simple text format for sending data |
| Authentication | Checking who you are |
| Authorization | Checking what you are allowed to do |
| Three-tier architecture | An application split into frontend, backend and database |
