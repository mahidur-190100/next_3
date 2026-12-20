
**Topic:** EventHive Event Management Database Design, SQL Reporting & Viva

---

##  Overview

This project implements the database schema and reporting queries for **EventHive**, an event management platform. The system tracks users (organizers and attendees), events, and ticket bookings while enforcing business rules such as seat capacity, booking status, and pricing history.

The repository includes:
1. **ERD Design** (Entity Relationship Diagram) with constraints and relationships.
2. **PostgreSQL Schema & Sample Data** (`schema.sql` / `data.sql`).
3. **Four Required SQL Reports** (`queries.sql`).
4. **Viva Explanations** covering primary keys, foreign keys, filtering, and joins.

---


### Relationships / Cardinality
- **Users → Events (Organizer):** `1:N` — One organizer can run zero or more events; each event has one organizer.
- **Users → Bookings (Attendee):** `1:N` — One user can make zero or more bookings; each booking belongs to one user.
- **Events → Bookings:** `1:N` — One event can receive zero or more bookings; each booking is for one event.
- **Attendance (M:N):** Users ↔ Events is represented through the `bookings` table.

### Business Rules Enforced
- All tables have `id` as Primary Key, plus auto-populated `created_at` and `updated_at` timestamps.
- `updated_at` is refreshed automatically via a PostgreSQL trigger.
- `available_seats` must remain between `0` and `total_seats`.
- Confirmed bookings reduce available seats; cancelled bookings restore seats and remain in history.
- Revenue and ticket sales calculations exclude cancelled bookings.
- Booking `total_price` is stored at booking time, so later event price changes do not affect past bookings.


**ERD Design** - https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&viewer-ui=classic&highlight=0000ff&edit=_blank&layers=1&nav=1&title=eventhive.drawio&dark=auto#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1tkcxS7-6xT6BCGtkaiV_PCnZXkrZrZoO%26export%3Ddownload#%7B%22pageId%22%3A%22S4Nj8WwKyezoGUteE8Fl%22%7D
**viva-link** - https://drive.google.com/drive/folders/1tZbMAcw3wGdqXj6nxt7dCFXrlMNdaz_c?usp=sharing
