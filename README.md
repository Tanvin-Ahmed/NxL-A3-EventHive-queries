# EventHive

EventHive is a PostgreSQL database for community events and ticket booking. Organizers create events with a seat limit and a ticket price. Users can book one or more tickets for an event. A booking starts as `confirmed` and can later become `cancelled`. Cancelled bookings stay in the history, but they do not count toward ticket sales or revenue.

This repository contains the four SQL reports for Assignment 3.

## Tables

- `users` stores accounts. Each user has a unique email and a role of `attendee` or `organizer`.
- `events` stores event details, capacity, available seats, and price. Each event belongs to one organizer.
- `bookings` stores ticket reservations. Each booking belongs to one user and one event, and it keeps the total charged at booking time.

## Relationships

- A user can organize zero or more events. Each event has one organizer (`events.organizer_id` → `users.id`). This is a 1:N relationship.
- A user can make zero or more bookings. Each booking belongs to one user (`bookings.attendee_id` → `users.id`). This is a 1:N relationship.
- An event can receive zero or more bookings. Each booking is for one event (`bookings.event_id` → `events.id`). This is a 1:N relationship.

Attendance is many-to-many: a user can attend many events, and an event can have many attendees. That relationship is stored through `bookings`. The organizer relationship is separate from attendance.

## Queries

`queries.sql` contains four reports, labeled `-- Query 1` through `-- Query 4`:

1. Booking history for every booking, including cancelled ones
2. Events that have never received a booking
3. Tech events with available seats on or after 1 February 2027 at 09:00 in Dhaka
4. Ticket sales and revenue for events with more than two confirmed bookings
# NxL-A3-EventHive-queries
