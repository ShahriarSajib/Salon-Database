# My Salon - Appointment Booking System

A Bash + PostgreSQL CLI application for booking salon appointments. Built as part of the freeCodeCamp Relational Database certification.

## Project Structure

```
salon/
├── salon.sh          # Main executable Bash script (interactive CLI)
├── salon.sql         # PostgreSQL database schema + seed data
├── example.txt       # Example output showing script behavior
└── README.md         # This file
```

## Files Explained

### salon.sh - Main Script

The entry point of the application. An interactive Bash script that connects to PostgreSQL and walks the user through booking an appointment.

**Flow:**

```
salon.sh
│
├── Connects to PostgreSQL database "salon" as user "freecodecamp"
│
└── MAIN_MENU()
    │
    ├── Display welcome message
    │
    ├── Query & list all services from DB
    │   └── Output: "1) cut", "2) color", "3) perm", ...
    │
    ├── Prompt user to select a service (by ID)
    │
    ├── Validate service selection
    │   ├── Invalid? → Recursively call MAIN_MENU() with error message
    │   └── Valid? → Continue
    │
    ├── Prompt for customer phone number
    │
    ├── Look up customer by phone in DB
    │   ├── Not found → Ask for name, INSERT new customer into DB
    │   └── Found → Use existing customer record
    │
    ├── Prompt for appointment time
    │
    ├── INSERT appointment into DB (customer_id, service_id, time)
    │
    └── Print confirmation message
```

**Key details:**

- Uses `psql` CLI with flags: `--username=freecodecamp --dbname=salon --tuples-only --no-align -c`
- Services are fetched with `SELECT service_id, name FROM services ORDER BY service_id`
- Customer lookup is done by phone number (`phone` column is `UNIQUE` in DB)
- Invalid menu selections trigger a recursive call to `MAIN_MENU()` with an error message
- Appointment insertion links `customer_id`, `service_id`, and a `time` string

### salon.sql - Database Schema

Creates the PostgreSQL database and defines three tables with foreign key relationships.

```
salon (database)
│
├── customers
│   ├── customer_id  SERIAL PRIMARY KEY
│   ├── phone        VARCHAR(20) UNIQUE NOT NULL
│   └── name         VARCHAR(50) NOT NULL
│
├── services
│   ├── service_id   SERIAL PRIMARY KEY
│   └── name         VARCHAR(50) NOT NULL
│
└── appointments
    ├── appointment_id  SERIAL PRIMARY KEY
    ├── customer_id     INT NOT NULL → REFERENCES customers(customer_id)
    ├── service_id      INT NOT NULL → REFERENCES services(service_id)
    └── time            VARCHAR(50) NOT NULL
```

**Seed data:**

| service_id | name  |
|------------|-------|
| 1          | cut   |
| 2          | color |
| 3          | perm  |

### example.txt - Example Output

Shows two sample interactions:

1. **New customer** - selects service `1` (cut), enters phone `555-555-5555`, is asked for name since not in DB, books at `10:30`
2. **Existing customer** - same phone number, already in DB so skips name prompt, books service `2` (color) at `11am`
3. **Invalid selection** - entering `10` triggers error and re-displays menu

## Setup

1. Ensure PostgreSQL is running and user `freecodecamp` exists
2. Run the SQL schema:
   ```bash
   psql --username=freecodecamp --dbname=postgres -f salon.sql
   ```
3. Make the script executable:
   ```bash
   chmod +x salon.sh
   ```
4. Run the script:
   ```bash
   ./salon.sh
   ```

## Requirements

- PostgreSQL
- Bash
- A PostgreSQL user named `freecodecamp` with access to create/use the `salon` database
