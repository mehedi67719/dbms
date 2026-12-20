# EventHive — Event Booking System

> **Database Design & SQL Queries · PostgreSQL**

## Project Overview

EventHive is a PostgreSQL database project for an event booking system.

It stores users, events, and ticket bookings. Users can book tickets for different events, and organizers can create and manage their own events.

The database helps organizers understand booking history, find events that have never received bookings, check available seats, and calculate ticket sales and revenue.

This project demonstrates relational database design, primary keys, foreign keys, constraints, relationships, and four important SQL query concepts.

---

## Design Considerations

- The database contains three tables: `Users`, `Events`, and `Bookings`.
- A user can have either an `attendee` or an `organizer` role. The default role is `attendee`.
- Both attendees and organizers can book tickets.
- An organizer can only book tickets for events organized by someone else.
- One organizer can create multiple events, but each event belongs to exactly one organizer.
- One user can make multiple bookings, and one event can receive multiple bookings.
- A user can book the same event more than once.
- Booking records store the original total price at the time of booking.
- A booking starts with the `confirmed` status and can be changed to `cancelled`.
- Confirmed bookings reduce available seats. Cancelling a booking restores the reserved seats.
- Cancelled bookings remain in the database but are excluded from ticket sales and revenue calculations.
- Events must have a positive total seat capacity.
- Available seats must always remain between zero and total capacity.
- Ticket prices cannot be negative and are stored with two decimal places.
- All three tables have automatically populated `created_at` and `updated_at` timestamps.
- The `updated_at` timestamp is refreshed whenever a row is updated.
- CHECK constraints are used to restrict valid roles, booking statuses, and numeric values.

---

## Database Tables

### 1. Users Table

Stores the information of all users, including attendees and organizers.

| Attribute | Data Type | Constraints |
|---|---|---|
| id | SERIAL | PRIMARY KEY |
| name | VARCHAR(100) | NOT NULL |
| email | VARCHAR(255) | UNIQUE, NOT NULL |
| password | TEXT | NOT NULL, Hashed |
| role | VARCHAR(20) | NOT NULL, DEFAULT 'attendee', CHECK |
| created_at | TIMESTAMPTZ | NOT NULL, DEFAULT CURRENT_TIMESTAMP |
| updated_at | TIMESTAMPTZ | NOT NULL, DEFAULT CURRENT_TIMESTAMP |

**Business Rules:**

- Every user has a unique ID and email address.
- Passwords must be stored as hashed values.
- The role must be either `attendee` or `organizer`.
- The default role is `attendee`.
- Both roles can book tickets.

### 2. Events Table

Stores event information created by organizers.

| Attribute | Data Type | Constraints |
|---|---|---|
| id | SERIAL | PRIMARY KEY |
| title | VARCHAR(255) | NOT NULL |
| description | TEXT | NOT NULL |
| category | VARCHAR(100) | NOT NULL |
| date | TIMESTAMPTZ | NOT NULL |
| location | VARCHAR(255) | NOT NULL |
| total_seats | INTEGER | NOT NULL, CHECK (total_seats > 0) |
| available_seats | INTEGER | NOT NULL, CHECK (available_seats >= 0 AND available_seats <= total_seats) |
| price | NUMERIC(10,2) | NOT NULL, CHECK (price >= 0) |
| organizer_id | INTEGER | FOREIGN KEY, NOT NULL |
| created_at | TIMESTAMPTZ | NOT NULL, DEFAULT CURRENT_TIMESTAMP |
| updated_at | TIMESTAMPTZ | NOT NULL, DEFAULT CURRENT_TIMESTAMP |

**Business Rules:**

- Every event belongs to exactly one organizer.
- One organizer can create multiple events.
- Different events can have the same title.
- Total seats must be greater than zero.
- Initially, all seats must be available.
- Available seats cannot be negative or greater than total seats.
- Ticket prices can be zero but cannot be negative.
- Prices are stored with two decimal places.
- The `organizer_id` references the `id` column in the Users table.

### 3. Bookings Table

Stores ticket booking information and booking history.

| Attribute | Data Type | Constraints |
|---|---|---|
| id | SERIAL | PRIMARY KEY |
| event_id | INTEGER | FOREIGN KEY, NOT NULL |
| attendee_id | INTEGER | FOREIGN KEY, NOT NULL |
| tickets_booked | INTEGER | NOT NULL, CHECK (tickets_booked >= 1) |
| total_price | NUMERIC(10,2) | NOT NULL, CHECK (total_price >= 0) |
| status | VARCHAR(20) | NOT NULL, DEFAULT 'confirmed', CHECK |
| created_at | TIMESTAMPTZ | NOT NULL, DEFAULT CURRENT_TIMESTAMP |
| updated_at | TIMESTAMPTZ | NOT NULL, DEFAULT CURRENT_TIMESTAMP |

**Business Rules:**

- Every booking belongs to one user and one event.
- A user can make multiple bookings for the same event.
- At least one ticket must be booked.
- The default booking status is `confirmed`.
- Only `confirmed` and `cancelled` statuses are allowed.
- Confirmed bookings reduce available seats.
- A booking must be rejected if insufficient seats are available.
- Cancelling a booking restores the reserved seats.
- Cancelled bookings remain in booking history.
- Cancelled bookings are excluded from ticket sales and revenue reports.
- The booking total is calculated using the ticket price at booking time.
- Later event price changes do not affect existing booking totals.

---

## Table Relationships

| Relationship | Forward | Reverse | Meaning |
|---|---|---|---|
| Users → Events | 1:N | N:1 | One organizer can create multiple events. Each event belongs to one organizer. |
| Users → Bookings | 1:N | N:1 | One user can make multiple bookings. Each booking belongs to one user. |
| Events → Bookings | 1:N | N:1 | One event can receive multiple bookings. Each booking is for one event. |

### Many-to-Many Relationship

Users and Events have a many-to-many (M:N) relationship through the Bookings table.

- One user can book tickets for many events.
- One event can have bookings from many users.
- The Bookings table acts as the intermediate table connecting Users and Events.
- The Bookings table also stores ticket quantity, total price, booking status, and timestamps.

---

## Entity Relationship Diagram (ERD)

The EventHive database ERD contains three tables:

1. Users
2. Events
3. Bookings

The diagram shows primary keys, foreign keys, column names, data types, constraints, and relationships between the tables.

**ERD Viewable Link:**

[View EventHive ERD on DrawSQL](//drawsql.app/teams/mehedi-hassan-2/diagrams/eventhive)

---

## queries.sql Explanation

All four PostgreSQL queries are written in the `queries.sql` file in the required order. Each query is labelled with a SQL comment.

### Query 1: Booking History — INNER JOIN

**Requirement:**

Return every booking with the attendee's name and event information, including cancelled bookings.

**Explanation:**

The query uses INNER JOIN to connect the Users, Bookings, and Events tables.

The Users table is joined through `attendee_id`, and the Events table is joined through `event_id`.

It returns the booking ID, attendee name, event ID, event title, ticket quantity, original booking total, and booking status.

Cancelled bookings are also included because the query does not filter by booking status.

The results are ordered by booking ID in ascending order.

**SQL Concepts:** `INNER JOIN`, `ORDER BY`

### Query 2: Events with No Booking History — NOT EXISTS

**Requirement:**

Find events that have never received any booking.

**Explanation:**

The query uses NOT EXISTS to check whether an event has any matching booking record in the Bookings table.

If no matching booking exists, the event is included in the result.

An event with only cancelled bookings is not included because it still has booking history.

The result contains the event ID, title, and category, ordered by event ID in ascending order.

**SQL Concepts:** `NOT EXISTS`, `ORDER BY`

### Query 3: Available Tech Events — WHERE

**Requirement:**

Find tech events that have at least one available seat and start on or after 1 February 2027 at 09:00 Dhaka time.

**Explanation:**

The query uses WHERE to filter events based on three conditions:

1. The event category must be `tech`.
2. Available seats must be greater than zero.
3. The event date must be on or after `2027-02-01 09:00:00+06`.

The AND operator combines all three conditions.

The results are ordered by event date in ascending order, followed by event ID in ascending order.

**SQL Concepts:** `WHERE`, `AND`, `ORDER BY`

### Query 4: Ticket Sales and Revenue — GROUP BY and HAVING

**Requirement:**

Show events with more than two confirmed bookings, including the number of confirmed bookings, total tickets sold, and revenue earned.

**Explanation:**

The query uses WHERE to include only confirmed bookings and exclude cancelled bookings before grouping.

GROUP BY groups booking records using the event ID and event title. This keeps events with the same title separate.

COUNT calculates the number of confirmed bookings for each event.

SUM calculates the total number of tickets sold and the total revenue from confirmed bookings.

HAVING filters the grouped results and keeps only events with more than two confirmed bookings.

Finally, the results are ordered by revenue in descending order. If two events have the same revenue, the smaller event ID appears first.

**SQL Concepts:** `WHERE`, `GROUP BY`, `HAVING`, `COUNT`, `SUM`, `ORDER BY`

---

## Key Features

- Three-table relational database design.
- Primary keys and foreign key relationships.
- Unique email addresses and role validation.
- Event capacity and ticket price constraints.
- Automatic timestamps for database records.
- Booking history with confirmed and cancelled statuses.
- Seat availability management during booking and cancellation.
- Original booking price preservation.
- Four SQL reports using joins, existence checks, filtering, and aggregation.

---

## Viva Video

The viva submission contains four separate video answers covering all assignment questions.

Each video includes a camera recording with the face visible throughout the answer. Each answer is between 2 and 4 minutes.

### Question 1: Primary Keys (4 Marks)

**Question:** What is a primary key? What properties must it have, and why do they matter when identifying a row?

**Video Link:** [Watch Viva Question 1](https://drive.google.com/file/d/1Xlv7XSZRNLrBwbdoPTYfNOJ-EVmol3nD/view?usp=sharing)

### Question 2: Foreign Keys (4 Marks)

**Question:** What is a foreign key? How does it help maintain valid relationships between tables?

**Video Link:** [Watch Viva Question 2](https://drive.google.com/file/d/1BvDL8KoyJZzjftBTyuFQd1JAisnC7bvi/view?usp=sharing)

### Question 3: Filtering (5 Marks)

**Question:** How do WHERE and HAVING differ? Explain what each clause filters and when it applies in a grouped query.

**Video Link:** [Watch Viva Question 3](https://drive.google.com/file/d/177sRhl21OON19XzDHCqzRNgC0U4AGByw/view?usp=sharing)

### Question 4: Joins (5 Marks)

**Question:** How do INNER JOIN and LEFT JOIN differ? Explain what each returns when a row in the left table has no match in the right table.

**Video Link:** [Watch Viva Question 4](https://drive.google.com/file/d/1bbRHd-jd0Bm9QvPon1a7lQPMi_DcMkT3/view?usp=sharing)

---

## Conclusion

EventHive demonstrates how a relational database can be designed for an event booking system using PostgreSQL.

The project applies primary keys, foreign keys, constraints, relationships, and SQL queries to manage users, events, and bookings.

It also demonstrates how booking history, available seats, ticket sales, and revenue can be handled through proper database design and SQL operations.
