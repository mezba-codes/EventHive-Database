# EventHive — Event Management Database

A PostgreSQL database design for an event management platform. EventHive manages users, events, and ticket bookings while tracking seat availability, booking history, and event revenue.

## Project Overview

EventHive is designed to manage an event booking system where users can register as attendees or organizers. Organizers can create events, and users can book tickets for available events.

The database maintains booking history, automatically tracks seat availability, and stores the original booking price.

## Technologies Used

- PostgreSQL
- SQL
- pgAdmin 4
- Lucidchart / diagrams.net (ERD)

## Database Tables

The database consists of three main tables:

### 1. Users

Stores user account information.

- `id` — Primary Key
- `name` — User's full name
- `email` — Unique email address
- `password` — Hashed password
- `role` — attendee or organizer
- `created_at` — Account creation timestamp
- `updated_at` — Last update timestamp

### 2. Events

Stores event information.

- `id` — Primary Key
- `title` — Event title
- `description` — Event description
- `category` — Event category
- `date` — Event date and time
- `location` — Event location
- `total_seats` — Total event capacity
- `available_seats` — Remaining available seats
- `price` — Price per ticket
- `organizer_id` — Foreign Key referencing users(id)
- `created_at` — Creation timestamp
- `updated_at` — Last update timestamp

### 3. Bookings

Stores ticket booking information.

- `id` — Primary Key
- `event_id` — Foreign Key referencing events(id)
- `attendee_id` — Foreign Key referencing users(id)
- `tickets_booked` — Number of tickets booked
- `total_price` — Original booking total
- `status` — confirmed or cancelled
- `created_at` — Booking creation timestamp
- `updated_at` — Last update timestamp

## Relationships

- One user can organize multiple events (1:N).
- One user can make multiple bookings (1:N).
- One event can receive multiple bookings (1:N).
- Users and events have a many-to-many (M:N) relationship through the bookings table.

## Database Constraints

- All tables use `id` as the Primary Key.
- Email addresses must be unique.
- Required fields use NOT NULL.
- User roles are limited to attendee and organizer.
- Event capacity must be positive.
- Available seats must remain between zero and total capacity.
- Event prices cannot be negative.
- Bookings must contain at least one ticket.
- Booking status can only be confirmed or cancelled.
- Cancelled bookings remain in booking history.
- Booking totals preserve the ticket price at the time of booking.
- Timestamps are automatically populated and updated.

## SQL Queries

The project includes four SQL reports:

1. **Booking History** — Retrieves booking details, attendee names, event information, ticket quantities, original totals, and booking statuses.
2. **Events with No Booking History** — Finds events that have never received a booking using NOT EXISTS.
3. **Available Tech Events** — Finds upcoming tech events with available seats.
4. **Ticket Sales and Revenue** — Calculates confirmed bookings, tickets sold, and revenue for popular events.

## Project Files

- `queries.sql` — Contains all four SQL queries.
- `README.md` — Project documentation.
- `ERD` — Entity Relationship Diagram.

## Business Rules

- Confirmed bookings reduce available seats.
- Cancelled bookings restore available seats.
- Cancelled bookings are excluded from ticket sales and revenue.
- Each booking total is calculated using the ticket price at booking time.
- Organizers cannot book tickets for their own events.