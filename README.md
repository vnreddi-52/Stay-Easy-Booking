# Stay-Easy | Hotel Booking Management System

A console-based hotel booking management application developed using Python and SQLite3. The system manages room reservations, guest information, booking operations, pricing, cancellations, and hotel reports.

## Features

- **Room Management:** Initializes room records from a CSV file and manages room availability.
- **Room Availability:** Checks room availability based on room type and booking dates, with alternative room suggestions.
- **Guest Management:** Stores and retrieves guest information using mobile numbers.
- **Booking Management:** Creates reservations with guest details, room information, check-in dates, and check-out dates.
- **Dynamic Pricing:** Calculates room charges based on weekdays, weekends, additional guests, breakfast, and applicable discounts.
- **Check-in & Check-out:** Manages booking status throughout the guest's stay.
- **Cancellation & Refunds:** Implements cancellation policies and calculates applicable refund amounts.
- **Invoice Generation:** Generates text-based invoices containing booking and pricing details.
- **Guest Stay History:** Retrieves previous bookings associated with a guest.
- **Hotel Reports:** Provides occupancy and revenue reports.
- **CSV Export:** Exports booking records into a CSV file.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Database | SQLite3 |
| Data Handling | CSV |
| Programming Concepts | OOP, Inheritance, Abstraction |
| Other Concepts | Exception Handling, Input Validation, SQL Queries |

## Project Structure

```text
Stay-Easy-Booking/
│
├── menu.py                 # Application entry point and menu
├── main.py                 # Core booking and hotel operations
├── models.py               # Guest, Booking and Room classes
├── database_access.py      # SQL queries and database operations
├── pricing.py              # Pricing, discounts and GST calculations
├── validations.py          # Input and date validations
├── exceptions.py           # Custom exception classes
├── reports.py              # Reporting module
│
├── rooms.csv               # Initial room data
├── stay_easy.db            # SQLite database
├── bookings_export.csv     # Exported booking records
├── invoices/               # Generated booking invoices
├── app.log                 # Validation error log
│
└── README.md
```

## Database Design

The application uses SQLite3 with three primary tables:

**1. ROOM**
- Room number (Primary Key)
- Room type
- Floor
- Availability status

**2. GUEST**
- Phone number (Primary Key)
- Guest name
- Email address

**3. BOOKING**
- Booking ID (Primary Key)
- Guest phone number (Foreign Key)
- Room number (Foreign Key)
- Check-in and check-out dates
- Number of guests
- Booking status
- Booking price
- Cancellation date and cancellation amount

## Pricing Rules

The application implements room-specific pricing rules:

| Room Type | Base Price / Night | Maximum Guests |
|---|---:|---:|
| Standard | ₹2,500 | 2 |
| Deluxe | ₹4,000 | 3 |
| Suite | ₹7,500 | 4 |

Additional pricing rules:

- Weekend tariff: 20% additional charge on Fridays and Saturdays.
- Extra guest charge: ₹800 per additional guest for Deluxe and Suite rooms.
- Standard room breakfast: Optional at ₹350 per guest per night.
- Long-stay discount: 10% for stays of 7 nights or more.
- Loyalty discount: 5% for guests with at least 3 completed stays.
- GST: Calculated according to the room tariff and applicable pricing rules.

## Booking Status

Bookings are managed using the following statuses:

- `CONFIRMED`
- `CHECKED_IN`
- `CHECKED_OUT`
- `CANCELLED`

## Installation & Execution

### Prerequisites

- Python 3.10 or later
- Git

SQLite3 is included in Python's standard library. No external Python packages are currently required.

### 1. Clone the repository

```bash
git clone https://github.com/vnreddi-52/Stay-Easy-Booking.git
```

### 2. Navigate to the project directory

```bash
cd Stay-Easy-Booking
```

### 3. Run the application

```bash
python menu.py
```

The application initializes the database tables, loads room information from `rooms.csv`, and displays the interactive menu.

## Application Menu

The application provides the following operations:

1. Search Room Availability
2. Create Booking
3. Check In
4. Check Out
5. Cancel Booking
6. View Booking Details
7. Guest Stay History
8. Occupancy Report
9. Revenue Report
10. Export Bookings to CSV
11. Exit

## Learning Outcomes

Through this project, I gained practical experience in:

- Designing object-oriented applications using Python.
- Applying inheritance and abstraction through room-specific classes.
- Integrating SQLite databases with Python.
- Writing SQL queries for CRUD operations and relational data management.
- Implementing input validation and custom exception handling.
- Developing business logic for hotel reservations and pricing.
- Working with CSV files for data initialization and export.

---

**Project:** Stay-Easy Hotel Booking Management System  
**Author:** Vaishnavi Reddi  
**GitHub:** https://github.com/vnreddi-52/Stay-Easy-Booking
