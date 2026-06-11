# Database Schema Design (SCHEMA.md)

```sql
-- Enable UUID extension for cryptographic identifiers
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- 1. VENUES TABLE
CREATE TABLE venues (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    name VARCHAR(255) NOT NULL,
    city VARCHAR(100) NOT NULL,
    capacity INT NOT NULL CHECK (capacity > 0),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);

-- 2. EVENTS TABLE
CREATE TABLE events (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    name VARCHAR(255) NOT NULL,
    venue_id UUID NOT NULL REFERENCES venues(id) ON DELETE RESTRICT,
    start_time TIMESTAMP WITH TIME ZONE NOT NULL,
    status VARCHAR(50) NOT NULL DEFAULT 'upcoming',
    total_seat_count INT NOT NULL CHECK (total_seat_count > 0),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT chk_event_status CHECK (status IN ('upcoming', 'on_sale', 'sold_out', 'cancelled'))
);

-- 3. USERS TABLE
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    email VARCHAR(255) UNIQUE NOT NULL,
    phone VARCHAR(20) UNIQUE NOT NULL,
    name VARCHAR(255) NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);

-- 4. SEATS TABLE
CREATE TABLE seats (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    event_id UUID NOT NULL REFERENCES events(id) ON DELETE RESTRICT,
    section VARCHAR(50) NOT NULL,
    row_identifier VARCHAR(10) NOT NULL,
    number INT NOT NULL,
    price DECIMAL(10, 2) NOT NULL CHECK (price > 0),
    category VARCHAR(50) NOT NULL,
    status VARCHAR(50) NOT NULL DEFAULT 'available',
    held_until TIMESTAMP WITH TIME ZONE NULL,
    held_by UUID NULL REFERENCES users(id) ON DELETE SET NULL,
    version INT NOT NULL DEFAULT 1,
    CONSTRAINT chk_seat_status CHECK (status IN ('available', 'held', 'booked')),
    CONSTRAINT chk_seat_category CHECK (category IN ('VIP', 'Premium', 'General')),
    CONSTRAINT chk_hold_consistency CHECK (
        (status = 'available' AND held_until IS NULL AND held_by IS NULL) OR
        (status = 'held' AND held_until IS NOT NULL AND held_by IS NOT NULL) OR
        (status = 'booked' AND held_by IS NOT NULL)
    )
);

-- 5. BOOKINGS TABLE
CREATE TABLE bookings (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
    event_id UUID NOT NULL REFERENCES events(id) ON DELETE RESTRICT,
    status VARCHAR(50) NOT NULL DEFAULT 'pending',
    total_amount DECIMAL(10, 2) NOT NULL CHECK (total_amount >= 0),
    payment_reference VARCHAR(255) UNIQUE NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT chk_booking_status CHECK (status IN ('pending', 'confirmed', 'failed', 'refunded'))
);

-- 6. BOOKING_SEATS JUNCTION TABLE
CREATE TABLE booking_seats (
    booking_id UUID NOT NULL REFERENCES bookings(id) ON DELETE CASCADE,
    seat_id UUID NOT NULL REFERENCES seats(id) ON DELETE RESTRICT,
    PRIMARY KEY (booking_id, seat_id)
);

-- ==========================================
-- PERFORMANCE INDEXES
-- ==========================================

-- Critical workhorse query for rendering seat selection UI maps and state checks
CREATE INDEX idx_seats_event_status ON seats(event_id, status) 
INCLUDE (section, row_identifier, number, price, category);

-- Efficient rendering of user purchase/booking histories
CREATE INDEX idx_bookings_user ON bookings(user_id, created_at DESC);

-- Partial index targeting unresolved or hung transactions to optimize background cleanup tasks
CREATE INDEX idx_bookings_unresolved_partial ON bookings(status) 
WHERE status = 'pending';

-- Partial unique index to enforce that a seat cannot have more than one active booking 
CREATE UNIQUE INDEX idx_unique_active_seat_bookings ON booking_seats(seat_id);