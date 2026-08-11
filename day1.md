Day 1 — Software Engineering & Architecture Foundations

Time: 3 hours

Today's outcome

By the end of Day 1, you should be able to explain:

Browser
   ↓
Frontend
   ↓
API
   ↓
Backend
   ↓
Database
   ↓
Cache
   ↓
Message Broker
   ↓
Background Workers
   ↓
AI Services
   ↓
Infrastructure

And, more importantly, explain why each piece exists.

Part 1 — Understand the application you are going to build
Time: 20 minutes

Before touching code, understand MarketMind.

MarketMind is going to be an AI-powered financial research and market-analysis platform.

A user should eventually be able to:

Login
 ↓
Search stock
 ↓
View live price
 ↓
View charts
 ↓
Create watchlist
 ↓
Run screener
 ↓
Run strategy/backtest
 ↓
Upload research documents
 ↓
Ask questions about documents
 ↓
Ask AI to research a stock
 ↓
AI uses tools
 ↓
AI produces research report

The important part:

This application is intentionally complex because every part teaches you a different engineering concept.

Part 2 — Understand the architecture
Time: 30 minutes

Start with this architecture:

                         USER
                          │
                          ▼
                    ┌──────────┐
                    │ Browser  │
                    └────┬─────┘
                         │
                         ▼
                 ┌──────────────┐
                 │ Next.js      │
                 │ React        │
                 └──────┬───────┘
                        │
                HTTP / WebSocket
                        │
                        ▼
                 ┌──────────────┐
                 │ NestJS API   │
                 └──────┬───────┘
                        │
          ┌─────────────┼──────────────┐
          ▼             ▼              ▼
     PostgreSQL       Redis         Kafka
          │             │              │
          │             │              ▼
          │             │          Workers
          │             │              │
          │             │              ▼
          │             │           Python
          │             │              │
          │             │              ▼
          │             │         Analytics
          │             │
          │             ▼
          │          Cache
          │
          ▼
       Database

                        ┌───────────────┐
                        │ AI Service     │
                        │ Python         │
                        └───────┬───────┘
                                │
                         ┌──────┴──────┐
                         ▼             ▼
                        RAG          LLM
                         │
                    Vector Search

Don't memorize this.

Understand why each component exists.

Part 3 — The most important concept: separation of responsibilities
Time: 25 minutes

Imagine you put everything inside one React application:

React
 ├── UI
 ├── Database
 ├── Authentication
 ├── AI
 ├── Kafka
 ├── Trading logic
 ├── Backtesting
 └── Everything else

This becomes a disaster.

Instead:

Frontend
    ↓
Presentation

Backend
    ↓
Business logic

Database
    ↓
Persistence

Redis
    ↓
Fast temporary data

Kafka
    ↓
Event communication

Python
    ↓
Analytics / AI

Infrastructure
    ↓
Deployment / scaling

This is called separation of concerns.

Interview question

Why shouldn't the frontend directly access PostgreSQL?

Your answer should be something like:

Because the frontend is an untrusted client. Database credentials must not be exposed, business rules need a controlled boundary, authorization must be enforced server-side, and the backend provides a stable API between the client and persistence layer.

That's already senior-level thinking.

Part 4 — Learn the request lifecycle
Time: 25 minutes

Imagine:

User searches for RELIANCE.

What happens?

User
 ↓
React
 ↓
HTTP Request
 ↓
Next.js
 ↓
Backend API
 ↓
Authentication
 ↓
Authorization
 ↓
Validation
 ↓
Business Logic
 ↓
Redis?
 ↓
PostgreSQL?
 ↓
Response
 ↓
React
 ↓
UI

You need to understand every step.

For example:

Browser

Sends:

GET /api/stocks/RELIANCE
Backend

Receives request.

Then:

Controller
 ↓
Validation
 ↓
Service
 ↓
Repository
 ↓
Database

Eventually:

{
  "symbol": "RELIANCE",
  "price": 1450
}

comes back.

Part 5 — Learn the difference between these terms
Time: 20 minutes

You will repeatedly encounter:

Client

Something making a request.

Example:

Browser
Mobile app
Server

Something processing requests.

NestJS
FastAPI
API

The communication interface.

GET /stocks/RELIANCE
Database

Persistent storage.

PostgreSQL
MongoDB
Cache

Fast temporary storage.

Redis
Message broker

Asynchronous communication.

Kafka
Worker

Background processing.

Kafka Consumer
Python Worker
Service

A logical application component responsible for a particular capability.

Part 6 — Monolith vs Microservices
Time: 20 minutes

This is extremely important for interviews.

Monolith
                Application
       ┌─────────────────────────┐
       │ Auth                    │
       │ Users                   │
       │ Stocks                  │
       │ Watchlists              │
       │ Portfolio               │
       │ AI                      │
       └─────────────────────────┘

One deployable application.

Microservices
Auth Service

Stock Service

Portfolio Service

Notification Service

AI Service

Analytics Service

Each can be deployed independently.

Your initial MarketMind architecture

Do NOT start with microservices.

Start with a modular monolith + separate AI/worker services where technically justified.

Something like:

marketmind/
│
├── web
│
├── api
│   ├── auth
│   ├── users
│   ├── stocks
│   ├── watchlists
│   ├── portfolio
│   ├── screener
│   └── backtest
│
├── ai
│
└── worker

Why?

Because you're learning.

And in an interview, this is a much better answer than:

"I used microservices because it's scalable."

Instead:

"I started with a modular monolith to reduce operational complexity and establish clear domain boundaries. I would extract services when scaling, deployment independence, team ownership, or failure isolation justified the additional complexity."

That's the level we're targeting.

Part 7 — Understand synchronous vs asynchronous
Time: 15 minutes

This concept will become extremely important when you learn Kafka.

Synchronous
User
 ↓
API
 ↓
Database
 ↓
Response

The caller waits.

Example:

Get my watchlist.

Asynchronous
User
 ↓
API
 ↓
Event
 ↓
Kafka
 ↓
Worker
 ↓
Processing

The caller doesn't need to wait for the entire operation.

Example:

Generate a 100-page AI research report.

You don't want the HTTP request sitting there for five minutes.

Instead:

POST /research
        ↓
Create Job
        ↓
Kafka
        ↓
Worker
        ↓
AI
        ↓
Save Result
        ↓
Notify User

Remember this.

You'll return to it on the Kafka days.

Part 8 — First architecture exercise
Time: 15 minutes

Take a blank sheet.

Draw this yourself without looking above:

User
 ↓
Frontend
 ↓
Backend
 ↓
Database

Then add:

Redis
Kafka
Worker
Python
AI

Now explain why every box exists.

Do not worry about making it pretty.

Part 9 — Create your repository
Time: 10 minutes

Now we finally touch the computer.

Create:

marketmind-os

Inside:

marketmind-os/
├── apps/
├── packages/
├── docs/
├── infrastructure/
└── README.md

Don't install 30 technologies today.

Just initialize Git.

Create the first commit:

chore: initialize MarketMind OS
Part 10 — Create your architecture document

Create:

docs/architecture.md

Write these sections:

# MarketMind OS Architecture

## 1. Problem

## 2. Goals

## 3. Non-Goals

## 4. Users

## 5. Core Features

## 6. High-Level Architecture

## 7. Frontend

## 8. Backend

## 9. Database

## 10. Cache

## 11. Messaging

## 12. AI

## 13. Infrastructure

## 14. Security

## 15. Scalability

## 16. Future Evolution

Don't copy architecture text from me.

Write your own understanding.

It can be wrong.

That's okay.

We'll improve it as you learn.

Part 11 — Your Day 1 interview exam

Don't look at notes when answering.

Answer these verbally.

Basic
What is an application architecture?
What is a client?
What is a server?
What is an API?
What is a database?
Intermediate
Why shouldn't React directly access PostgreSQL?
Why do we need a backend?
What is separation of concerns?
What is a monolith?
What is a microservice?
Senior
When would you choose a modular monolith over microservices?
What makes a system scalable?
What is synchronous vs asynchronous processing?
When would you introduce Kafka?
When would you introduce Redis?
Architect
Design a stock-market platform for 1 million users.
Where would caching happen?
Which operations should be asynchronous?
How would you isolate failures?
How would you evolve the architecture as traffic grows?
Part 12 — The "teach it back" test

At the end of Day 1, close everything.

Imagine I'm interviewing you.

I ask:

"Ashul, explain the architecture of MarketMind."

You should be able to speak for 5–10 minutes.

Start:

"MarketMind is an AI-powered financial research platform. At a high level..."

Then explain:

Frontend
 ↓
API
 ↓
Database
 ↓
Cache
 ↓
Messaging
 ↓
Workers
 ↓
AI

Don't memorize a script.

Explain it naturally.

Day 1 deliverables

You should finish the day with exactly these:

✓ Git repository
✓ Project folder structure
✓ README
✓ architecture.md
✓ High-level architecture diagram
✓ 20 interview questions answered
✓ 5–10 minute verbal architecture explanation
✓ First Git commit

No React implementation today.

No NestJS today.

No PostgreSQL today.

No Kafka today.

No AI today.

That's intentional.

Day 1 success criteria

Before moving to Day 2, you should be able to answer this:

"A user opens MarketMind and asks an AI assistant to analyze a stock. Give me the complete journey of that request through the system."

Your answer should roughly cover:

Browser
 ↓
React / Next.js
 ↓
HTTP request
 ↓
Authentication
 ↓
NestJS API
 ↓
Business logic
 ↓
Redis / PostgreSQL
 ↓
Market data
 ↓
AI service
 ↓
RAG / tools
 ↓
LLM
 ↓
Response
 ↓
Frontend

You don't need to know how any of those technologies work yet.

Day 1 is about knowing what problem each component solves and how the pieces fit together.

Tomorrow, Day 2 = Git + GitHub + development workflow + engineering practices, and then we'll progressively start writing code.