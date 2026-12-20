# EventHive — Database Design & SQL Queries

## Project Overview
EventHive is a PostgreSQL database project designed for an event management platform. It stores users (both organizers and attendees), events, and ticket bookings, and answers practical business questions such as which events have never received a booking, how many tickets were sold, and how much revenue each popular event has earned.

The project demonstrates relational database design—including primary keys, foreign keys, defaults, unique constraints, and valid range checks—together with the four core SQL query types: joins, existence checks, filtering, and grouping.

---

## Design Considerations
The database consists of three core tables: `users`, `events`, and `bookings`.
- **Roles & Statuses:** Roles (`attendee`, `organizer`) and booking statuses (`confirmed`, `cancelled`) are enforced using `CHECK` constraints instead of `ENUM` types, making the allowed values easier to maintain and modify later.
- **Booking Price Snapshot:** A booking stores its `total_price` at the time of booking. If an event's ticket price changes later, earlier booking totals remain unchanged.
- **Capacity & Seat Control:** `total_seats` must be positive (`> 0`), and `available_seats` must stay between `0` and `total_seats` inclusive. Confirmed bookings reduce available seats, while cancelled bookings restore seats but remain in the booking history.
- **Revenue Rules:** Cancelled bookings are excluded from ticket sales and revenue calculations.
- **Security:** User passwords are stored as hashes (`password_hash`), never as plain text.
- **Timestamps & Auto-Update:** Every table has `id` as its primary key, along with `created_at` and `updated_at` timestamps that populate automatically. A PostgreSQL trigger refreshes `updated_at` whenever a row changes.
- **Code Style:** SQL keywords are written in `UPPERCASE`, and tables use short aliases in queries to keep the code clean and readable.

---

## Database Tables

### 1. Users Table
Stores all accounts—both event organizers and attendees.

**Attributes:**
- `id` — Integer / Serial (Primary Key, auto-generated)
- `name` — `VARCHAR(100)` (required)
- `email` — `VARCHAR(150)` (Unique, required)
- `password_hash` — `TEXT` (required, hashed)
- `role` — `VARCHAR(20)` (`attendee` or `organizer`, default `attendee`)
- `created_at`, `updated_at` — `TIMESTAMP` / `TIMESTAMPTZ` (auto-populated, required)

### 2. Events Table
Stores the events created and run by organizers.

**Attributes:**
- `id` — Integer / Serial (Primary Key, auto-generated)
- `title` — `VARCHAR(150)` (required, not unique because different events can share a title)
- `description` — `TEXT` (required)
- `category` — `VARCHAR(50)` (required, e.g., tech, music, workshop)
- `date` — `TIMESTAMPTZ` (required; stores date and time in Dhaka UTC+06:00)
- `location` — `VARCHAR(150)` (required)
- `total_seats` — `INTEGER` (required, `CHECK (total_seats > 0)`)
- `available_seats` — `INTEGER` (required, `CHECK (available_seats >= 0 AND available_seats <= total_seats)`)
- `price` — `NUMERIC(10, 2)` (required, `CHECK (price >= 0)`)
- `organizer_id` — `INTEGER` (Foreign Key referencing `users.id`, required)
- `created_at`, `updated_at` — `TIMESTAMP` / `TIMESTAMPTZ`

### 3. Bookings Table
Stores every ticket booking made by a user for an event.

**Attributes:**
- `id` — Integer / Serial (Primary Key, auto-generated)
- `event_id` — `INTEGER` (Foreign Key referencing `events.id`, required)
- `attendee_id` — `INTEGER` (Foreign Key referencing `users.id`, required)
- `tickets_booked` — `INTEGER` (required, `CHECK (tickets_booked >= 1)`)
- `total_price` — `NUMERIC(10, 2)` (required, `CHECK (total_price >= 0)`, fixed at booking time)
- `status` — `VARCHAR(20)` (`confirmed` or `cancelled`, default `confirmed`)
- `created_at`, `updated_at` — `TIMESTAMP` / `TIMESTAMPTZ`

---

## Table Relationships

| Relationship | Forward | Reverse | Meaning |
|---|---|---|---|
| User → Events (Organizer) | 1:N | N:1 | An organizer can run zero or more events. Each event has exactly one organizer. |
| User → Bookings (Attendee) | 1:N | N:1 | A user can make zero or more bookings. Each booking belongs to one user. |
| Event → Bookings | 1:N | N:1 | An event can receive zero or more bookings. Each booking is for one event. |
| Users ↔ Events (Attendance) | M:N | M:N | A user can attend many events and an event can have many attendees. This is represented through the `bookings` table, which also holds extra data like ticket quantity, total price, and status. |

---

## ERD
**EventHive Database ERD (PostgreSQL Schema)**

> **Viewable Link:** - https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&viewer-ui=classic&highlight=0000ff&edit=_blank&layers=1&nav=1&title=eventhive.drawio&dark=auto#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1tkcxS7-6xT6BCGtkaiV_PCnZXkrZrZoO%26export%3Ddownload#%7B%22pageId%22%3A%22S4Nj8WwKyezoGUteE8Fl%22%7D

---

## queries.sql Explanation
All four queries are written in `queries.sql` in order, and each is labelled with a comment.

### Query 1: INNER JOIN (Booking History)
**Requirement:** Return booking ID, attendee name, event ID, event title, ticket quantity, original booking total, and status for every booking (including cancelled), ordered by booking ID.

**Explanation:**
The `bookings` table is joined to `users` through `attendee_id` and to `events` through `event_id`, both using `INNER JOIN`. Every booking has a valid attendee and a valid event due to the foreign key constraints, so no booking is lost. Both confirmed and cancelled bookings appear, and `ORDER BY b.id ASC` gives the required order.

### Query 2: NOT EXISTS (Events with No Booking History)
**Requirement:** Find events that have never received a booking, returning event ID, title, and category sorted by event ID.

**Explanation:**
For each event, the inner `SELECT` checks whether any row exists in `bookings` pointing to that event. `NOT EXISTS` keeps the event only when that search finds nothing. An event whose only bookings were cancelled still has booking history, so it is correctly excluded. Events 103 and 105 are returned for the sample data.

### Query 3: WHERE (Available Tech Events)
**Requirement:** Find `tech` events with at least one available seat starting on or after `2027-02-01 09:00:00+06`, sorted by start time then event ID.

**Explanation:**
Three conditions are combined with `AND`: `category = 'tech'`, `available_seats >= 1`, and `date >= '2027-02-01 09:00:00+06'::timestamptz`. The cutoff timestamp is fixed so results do not depend on the current date. Events with no available seats are filtered out. Results are sorted by `date ASC, id ASC`. Events 103 and 101 are returned.

### Query 4: GROUP BY and HAVING (Ticket Sales and Revenue)
**Requirement:** Report events with more than two confirmed bookings, showing event ID, title, confirmed bookings, tickets sold, and revenue from confirmed bookings only.

**Explanation:**
`WHERE b.status = 'confirmed'` filters out cancelled bookings before grouping because `WHERE` filters rows. `GROUP BY e.id, e.title` creates one group per event, keeping events with the same title separate. `HAVING COUNT(b.id) > 2` removes groups with two or fewer confirmed bookings because `HAVING` filters groups after aggregates (`COUNT` and `SUM`) are calculated. The result is sorted by revenue descending, then by event ID ascending. Events 101, 107, and 104 are returned.

---

## Key Features
- Clean three-table relational design with primary keys, foreign keys, unique constraints, defaults, and range checks.
- Automatic `created_at` and `updated_at` timestamp management (with PostgreSQL trigger for updates).
- Booking total snapshot stored at booking time; later price changes do not affect historical totals.
- Strict exclusion of cancelled bookings from sales and revenue reports.
- Use of `INNER JOIN`, `NOT EXISTS`, `WHERE`, `GROUP BY`, `HAVING`, `COUNT`, and `SUM`.
- Tested in PostgreSQL against the provided sample dataset (5 users, 7 events, 15 bookings).

---

## Viva Video
**Video Submission Link:** `- https://drive.google.com/drive/folders/1tZbMAcw3wGdqXj6nxt7dCFXrlMNdaz_c?usp=sharing

---

## Conclusion
EventHive demonstrates how an event management platform can be modelled using three related tables with strong integrity constraints, and how practical business reports can be generated using joins, existence checks, filters, and grouped aggregations. Through this project, we learned how proper database design—especially foreign keys, capacity constraints, and historical price snapshots—directly affects query accuracy and data reliability.



