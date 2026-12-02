# Internal Polling Management System

## Database Design Document

**Technology stack:** MongoDB, Express.js, React.js, Node.js (MERN)\
**Authentication:** JSON Web Token (JWT)

This document describes the proposed MongoDB collections, sample
documents, collection purposes, logical ER diagram, and collection
relationships.

## 1. Collections and Sample Data

The system uses three MongoDB collections: `users`, `polls`, and
`votes`. Poll options are embedded as subdocuments inside each poll
document, so they do not require a separate collection.

*The IDs and dates below are illustrative. `ObjectId(...)` and
`ISODate(...)` show the intended MongoDB data types.*

### 1.1 `users` collection

Stores both regular user and administrator accounts. The `role` field
determines permissions.

  ----------------------------------------------------------------------------------------
  Field                   Sample value                             Purpose
  ----------------------- ---------------------------------------- -----------------------
  `_id`                   `ObjectId("665f10000000000000000001")`   Unique user ID

  `name`                  `"Aarav Sharma"`                         Display name

  `email`                 `"aarav@example.com"`                    Login email; unique

  `passwordHash`          `"$2b$12$exampleHashedPassword"`         Hashed password, never
                                                                   plain text

  `role`                  `"USER"`                                 `USER` or `ADMIN`

  `createdAt`             `ISODate("2026-12-01T09:00:00Z")`        Account creation time

  `updatedAt`             `ISODate("2026-12-01T09:00:00Z")`        Last update time
  ----------------------------------------------------------------------------------------

**Sample document**

``` javascript
{
  _id: ObjectId("665f10000000000000000001"),
  name: "Aarav Sharma",
  email: "aarav@example.com",
  passwordHash: "$2b$12$exampleHashedPassword",
  role: "USER",
  createdAt: ISODate("2026-12-01T09:00:00Z"),
  updatedAt: ISODate("2026-12-01T09:00:00Z")
}
```

An administrator account uses the same structure, with
`"role": "ADMIN"`.

### 1.2 `polls` collection

Stores poll questions, descriptions, options, creator, status, and
voting dates.

  ----------------------------------------------------------------------------------------------------
  Field                   Sample value                                         Purpose
  ----------------------- ---------------------------------------------------- -----------------------
  `_id`                   `ObjectId("665f20000000000000000001")`               Unique poll ID

  `question`              `"Which feature should we add next?"`                Poll question

  `description`           `"Choose the feature you would find most useful."`   Optional details

  `options[]._id`         `ObjectId("665f21000000000000000001")`               Embedded option ID

  `options[].text`        `"Dark mode"`                                        Option label

  `createdBy`             `ObjectId("665f10000000000000000002")`               References creator in
                                                                               `users`

  `status`                `"ACTIVE"`                                           `ACTIVE` or `CLOSED`

  `startAt`               `ISODate("2026-12-02T09:00:00Z")`                    Voting start time

  `endAt`                 `ISODate("2026-12-09T09:00:00Z")`                    Voting end time

  `createdAt`             `ISODate("2026-12-01T10:00:00Z")`                    Creation time

  `updatedAt`             `ISODate("2026-12-01T10:00:00Z")`                    Last update time
  ----------------------------------------------------------------------------------------------------

**Sample document**

``` javascript
{
  _id: ObjectId("665f20000000000000000001"),
  question: "Which feature should we add next?",
  description: "Choose the feature you would find most useful.",
  options: [
    {
      _id: ObjectId("665f21000000000000000001"),
      text: "Dark mode"
    },
    {
      _id: ObjectId("665f21000000000000000002"),
      text: "Export reports"
    },
    {
      _id: ObjectId("665f21000000000000000003"),
      text: "Email notifications"
    }
  ],
  createdBy: ObjectId("665f10000000000000000002"),
  status: "ACTIVE",
  startAt: ISODate("2026-12-02T09:00:00Z"),
  endAt: ISODate("2026-12-09T09:00:00Z"),
  createdAt: ISODate("2026-12-01T10:00:00Z"),
  updatedAt: ISODate("2026-12-01T10:00:00Z")
}
```

### 1.3 `votes` collection

Stores each submitted vote and references the user, poll, and selected
embedded option.

  ----------------------------------------------------------------------------------------
  Field                   Sample value                             Purpose
  ----------------------- ---------------------------------------- -----------------------
  `_id`                   `ObjectId("665f30000000000000000001")`   Unique vote ID

  `userId`                `ObjectId("665f10000000000000000001")`   References the voter in
                                                                   `users`

  `pollId`                `ObjectId("665f20000000000000000001")`   References the poll in
                                                                   `polls`

  `optionId`              `ObjectId("665f21000000000000000001")`   Identifies the selected
                                                                   option inside that poll

  `createdAt`             `ISODate("2026-12-02T10:15:00Z")`        Vote submission time
  ----------------------------------------------------------------------------------------

**Sample document**

``` javascript
{
  _id: ObjectId("665f30000000000000000001"),
  userId: ObjectId("665f10000000000000000001"),
  pollId: ObjectId("665f20000000000000000001"),
  optionId: ObjectId("665f21000000000000000001"),
  createdAt: ISODate("2026-12-02T10:15:00Z")
}
```

The backend must check that `optionId` belongs to the poll identified by
`pollId` before saving the vote.

## 2. Collection Names and Their Purpose

  -----------------------------------------------------------------------
  Collection name                     Purpose
  ----------------------------------- -----------------------------------
  `users`                             Stores user and admin account
                                      details, password hashes, roles,
                                      and timestamps. Supports
                                      registration, login, and role-based
                                      access control.

  `polls`                             Stores poll questions,
                                      descriptions, embedded options,
                                      creator reference, status, and
                                      voting dates. Admins create/manage
                                      polls; users view active polls.

  `votes`                             Stores each user's selected option
                                      and references the voter and poll.
                                      Supports voting-status checks,
                                      duplicate-vote prevention, and
                                      dynamic result calculation.
  -----------------------------------------------------------------------

**Why are options embedded in `polls`?** Each option belongs to one poll
and is generally retrieved with that poll. Embedding the options keeps
the poll and its options together in one document.

## 3. ER Diagram

This is a logical ER-style representation of the MongoDB document model.
`POLL_OPTIONS` is shown separately to make the relationship clear, but
it is embedded inside a `polls` document and is not a separate
collection.

``` mermaid
erDiagram
    USERS ||--o{ POLLS : creates
    USERS ||--o{ VOTES : casts
    POLLS ||--o{ VOTES : receives
    POLLS ||--|{ POLL_OPTIONS : embeds

    USERS {
        ObjectId _id PK
        string name
        string email UK
        string passwordHash
        string role
        date createdAt
        date updatedAt
    }

    POLLS {
        ObjectId _id PK
        string question
        string description
        ObjectId createdBy FK
        string status
        date startAt
        date endAt
        date createdAt
        date updatedAt
    }

    POLL_OPTIONS {
        ObjectId _id
        string text
    }

    VOTES {
        ObjectId _id PK
        ObjectId userId FK
        ObjectId pollId FK
        ObjectId optionId
        date createdAt
    }
```

**Diagram explanation:** - One administrator can create many polls; each
poll has one creator. - One user can cast votes in many different polls;
each vote belongs to one user. - One poll can receive many votes; each
vote belongs to one poll. - One poll contains one or more embedded
options. These options are subdocuments, not a standalone collection.

## 4. Relationships Between Collections

  -----------------------------------------------------------------------
  Relation                Type of relation        Field
  ----------------------- ----------------------- -----------------------
  User creates Poll       One-to-Many (1:N)       `polls.createdBy`
                                                  references `users._id`

  User casts Vote         One-to-Many (1:N)       `votes.userId`
                                                  references `users._id`

  Poll receives Vote      One-to-Many (1:N)       `votes.pollId`
                                                  references `polls._id`

  Poll contains Options   One-to-Many (1:N),      `polls.options[]`
                          embedded                contains option
                                                  subdocuments

  Vote selects Poll       Many-to-One (N:1),      `votes.optionId`
  Option                  logical reference       identifies an option in
                                                  `polls.options[]`,
                                                  together with
                                                  `votes.pollId`
  -----------------------------------------------------------------------

## 5. Important Voting Constraint

A user may vote only once in a particular poll. Enforce this at database
level with a unique compound index on `userId` and `pollId` in the
`votes` collection:

``` javascript
db.votes.createIndex(
  { userId: 1, pollId: 1 },
  { unique: true }
);
```

This prevents two vote documents for the same user and poll. The backend
should catch duplicate-key errors and return a clear message, such as
`"You have already voted in this poll."`

Before saving a vote, the backend must also validate that: 1. The
authenticated account has the `USER` role. 2. The poll exists, is
active, and is within its voting period. 3. The selected `optionId`
exists inside that poll's `options` array. 4. The user has not already
voted in that poll.

## 6. Suggested Indexes

  ---------------------------------------------------------------------------------------
  Collection              Index                                   Reason
  ----------------------- --------------------------------------- -----------------------
  `users`                 `{ email: 1 }` --- unique               Prevent duplicate
                                                                  accounts and support
                                                                  login lookup

  `votes`                 `{ userId: 1, pollId: 1 }` --- unique   Enforce one vote per
                          compound                                user per poll

  `polls`                 `{ status: 1, startAt: 1, endAt: 1 }`   Help find polls by
                                                                  status and voting
                                                                  period

  `votes`                 `{ pollId: 1, optionId: 1 }`            Help group votes by
                                                                  poll and selected
                                                                  option
  ---------------------------------------------------------------------------------------

## 7. Design Assumptions

1.  Both `USER` and `ADMIN` accounts are stored in `users`; permissions
    depend on the `role` field.
2.  Only administrators can create and manage polls.
3.  Poll options are embedded in each poll document.
4.  Votes are stored separately so they can be queried and counted.
5.  Poll results are calculated dynamically from the `votes` collection;
    totals are not hardcoded.
6.  Passwords are stored as secure hashes, never as plain text.
7.  The unique compound index on `votes.userId` and `votes.pollId`
    provides database-level duplicate-vote protection.

**End of Database Design Document**
