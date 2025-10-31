# Backend System Requirements Specification

## Table of Contents

1. [User Authentication & Registration](#1-user-authentication--registration)
2. [Property Management System](#2-property-management-system)
3. [Booking & Payment System](#3-booking--payment-system)
4. [Performance & SLA Requirements](#4-performance--sla-requirements)
5. [Security Requirements](#5-security-requirements)

---

## 1. User Authentication & Registration

### 1.1 Feature Overview

Secure user registration, authentication, and profile management for both guests and hosts with email verification and role-based access.

### 1.2 API Specifications

#### POST /users/ - User Registration

**Purpose**: Create new user account with comprehensive validation

**Request Body**:

```json
{
  "email": "user@example.com",
  "password": "SecurePass123!",
  "first_name": "John",
  "last_name": "Doe",
  "phone_number": "+1234567890",
  "user_type": "guest",
  "date_of_birth": "1990-01-01",
  "profile_picture": "optional_base64_string"
}
```

**Response Body**:

```json
{
  "user_id": "usr_abc123def456",
  "email": "user@example.com",
  "first_name": "John",
  "last_name": "Doe",
  "user_type": "guest",
  "status": "pending_verification",
  "created_at": "2024-01-15T10:30:00Z",
  "verification_token": "vrf_xyz789"
}
```

**Validation Rules**:
| Field | Rules | Error Code |
|-------|-------|------------|
| email | Valid format, unique, max 255 chars | 4001 |
| password | Min 8 chars, 1 uppercase, 1 lowercase, 1 number, 1 special char | 4002 |
| phone_number | E.164 format, valid country code | 4003 |
| date_of_birth | Must be 18+ years, valid date | 4004 |
| user_type | Must be "guest" or "host" | 4005 |

**Business Logic**:

- Generate UUIDv4 for user_id
- Hash password using bcrypt (cost factor: 12)
- Generate email verification token (JWT, expires in 24 hours)
- Publish `USER_REGISTERED` event to Kafka
- Set initial status to `pending_verification`

#### GET /users/{user_id}/ - User Profile Retrieval

**Purpose**: Retrieve user profile with data masking based on permissions

**Path Parameters**:

- `user_id`: UUID (required)

**Response Body**:

```json
{
  "user_id": "usr_abc123def456",
  "email": "j***@example.com",
  "first_name": "John",
  "last_name": "Doe",
  "user_type": "guest",
  "status": "verified",
  "phone_masked": "+1******890",
  "created_at": "2024-01-15T10:30:00Z",
  "last_login": "2024-01-20T14:22:00Z",
  "profile_completion_score": 85
}
```

**Security Rules**:

- Users can only access their own full profile
- Admins can access all profiles with full data
- Other users see masked email and phone
- Requires JWT authentication

---

## 2. Property Management System

### 2.1 Feature Overview

Complete property listing lifecycle management including creation, updates, availability management, and search optimization.

### 2.2 API Specifications

#### POST /properties/ - Create Property Listing

**Purpose**: Host creates new property listing with comprehensive details

**Request Body**:

```json
{
  "host_id": "usr_host123",
  "title": "Beautiful Beachfront Villa",
  "description": "Luxury villa with ocean views...",
  "property_type": "villa",
  "address": {
    "street": "123 Beach Road",
    "city": "Miami",
    "state": "FL",
    "zip_code": "33101",
    "country": "US"
  },
  "location": {
    "latitude": 25.7617,
    "longitude": -80.1918
  },
  "accommodates": 6,
  "bedrooms": 3,
  "beds": 4,
  "bathrooms": 2.5,
  "amenities": ["wifi", "pool", "air_conditioning", "kitchen"],
  "house_rules": ["No smoking", "No pets", "Check-in after 3PM"],
  "price_per_night": 250.0,
  "cleaning_fee": 75.0,
  "security_deposit": 300.0,
  "availability_calendar": [
    {
      "date": "2024-02-01",
      "available": true,
      "price": 250.0
    }
  ],
  "images": ["img1.jpg", "img2.jpg"]
}
```

**Response Body**:

```json
{
  "property_id": "prop_xyz789abc",
  "host_id": "usr_host123",
  "title": "Beautiful Beachfront Villa",
  "property_type": "villa",
  "status": "pending_approval",
  "created_at": "2024-01-15T11:45:00Z",
  "verification_status": "needs_verification",
  "search_indexed": false
}
```

**Validation Rules**:
| Field | Rules | Error Code |
|-------|-------|------------|
| host_id | Must be verified host, exists in system | 4101 |
| title | 10-100 characters, no special chars except punctuation | 4102 |
| location | Valid coordinates (-90 to 90 lat, -180 to 180 long) | 4103 |
| price_per_night | $10 - $10,000 range | 4104 |
| bedrooms | 1-20 range | 4105 |
| accommodates | 1-50 range | 4106 |
| images | Max 20 images, supported formats | 4107 |

**Business Logic**:

- Verify host exists and is verified
- Generate property_id (UUIDv4)
- Geocode address if coordinates not provided
- Validate availability calendar for conflicts
- Publish `PROPERTY_CREATED` event to Kafka
- Initiate background verification process

#### GET /properties/{property_id}/ - Retrieve Property Details

**Purpose**: Get comprehensive property information for display and booking

**Path Parameters**:

- `property_id`: UUID (required)

**Response Body**:

```json
{
  "property_id": "prop_xyz789abc",
  "host_id": "usr_host123",
  "title": "Beautiful Beachfront Villa",
  "description": "Luxury villa with ocean views...",
  "property_type": "villa",
  "address": {
    "city": "Miami",
    "state": "FL",
    "country": "US"
  },
  "location": {
    "latitude": 25.7617,
    "longitude": -80.1918
  },
  "accommodates": 6,
  "bedrooms": 3,
  "beds": 4,
  "bathrooms": 2.5,
  "amenities": ["wifi", "pool", "air_conditioning", "kitchen"],
  "house_rules": ["No smoking", "No pets", "Check-in after 3PM"],
  "pricing": {
    "price_per_night": 250.0,
    "cleaning_fee": 75.0,
    "security_deposit": 300.0
  },
  "availability": [
    {
      "date": "2024-02-01",
      "available": true,
      "price": 250.0
    }
  ],
  "images": ["img1.jpg", "img2.jpg"],
  "rating": 4.8,
  "review_count": 47,
  "host_profile": {
    "name": "Sarah Host",
    "response_rate": 98,
    "response_time": "within an hour"
  }
}
```

---

## 3. Booking & Payment System

### 3.1 Feature Overview

End-to-end booking lifecycle management including availability checks, reservation creation, payment processing, and confirmation.

### 3.2 API Specifications

#### POST /bookings/ - Create Booking

**Purpose**: Create a new booking with availability validation and payment initiation

**Request Body**:

```json
{
  "guest_id": "usr_guest456",
  "property_id": "prop_xyz789abc",
  "check_in": "2024-02-15",
  "check_out": "2024-02-20",
  "guests": {
    "adults": 2,
    "children": 1,
    "infants": 0
  },
  "total_guests": 3,
  "payment_method_id": "pm_123456789"
}
```

**Response Body**:

```json
{
  "booking_id": "book_abc123xyz",
  "guest_id": "usr_guest456",
  "property_id": "prop_xyz789abc",
  "check_in": "2024-02-15",
  "check_out": "2024-02-20",
  "total_nights": 5,
  "status": "payment_pending",
  "amount_breakdown": {
    "base_price": 1250.0,
    "cleaning_fee": 75.0,
    "service_fee": 112.5,
    "taxes": 93.75,
    "total_amount": 1531.25
  },
  "payment_intent_id": "pi_987654321",
  "created_at": "2024-01-20T14:30:00Z",
  "expires_at": "2024-01-20T15:00:00Z"
}
```

**Validation Rules**:
| Field | Rules | Error Code |
|-------|-------|------------|
| guest_id | Must be verified guest | 4201 |
| property_id | Must exist and be active | 4202 |
| check_in | Future date, min 1 day from today | 4203 |
| check_out | After check_in, max 90 days from check_in | 4204 |
| total_guests | Must not exceed property capacity | 4205 |
| dates | Must be available in property calendar | 4206 |

**Business Logic**:

1. **Availability Check**: Query property availability calendar
2. **Price Calculation**: Apply dynamic pricing rules
3. **Capacity Validation**: Ensure guest count ≤ property accommodates
4. **Payment Intent**: Create payment intent with external gateway
5. **Temporary Hold**: Reserve dates for 15 minutes
6. **Event Publishing**: `BOOKING_CREATED` → Kafka

#### POST /payments/ - Process Payment

**Purpose**: Complete payment for a pending booking

**Request Body**:

```json
{
  "booking_id": "book_abc123xyz",
  "payment_method_id": "pm_123456789",
  "confirmation_token": "confirm_xyz123"
}
```

**Response Body**:

```json
{
  "payment_id": "pay_987654321",
  "booking_id": "book_abc123xyz",
  "status": "succeeded",
  "amount": 1531.25,
  "currency": "USD",
  "payment_method": "card_ending_in_4242",
  "processed_at": "2024-01-20T14:35:00Z",
  "receipt_url": "https://payments.example.com/receipt/xyz"
}
```

**Business Logic Flow**:

1. Validate booking exists and is in `payment_pending` status
2. Confirm payment with external gateway (Stripe/PayPal)
3. Update booking status to `confirmed`
4. Update property availability calendar
5. Publish events:
   - `PAYMENT_SUCCEEDED` → Kafka
   - `BOOKING_CONFIRMED` → Kafka
   - `NOTIFICATION_SEND` → Notification Service

---

## 4. Performance & SLA Requirements

### 4.1 Response Time SLAs

| Endpoint             | P95 Response Time | Max Concurrent Requests |
| -------------------- | ----------------- | ----------------------- |
| POST /users/         | 500ms             | 1000/sec                |
| GET /users/{id}      | 200ms             | 5000/sec                |
| POST /properties/    | 800ms             | 500/sec                 |
| GET /properties/{id} | 300ms             | 3000/sec                |
| POST /bookings/      | 1000ms            | 300/sec                 |
| POST /payments/      | 2000ms            | 200/sec                 |

### 4.2 Availability Requirements

- Overall System Availability: 99.9% uptime
- Database Availability: 99.95%
- Payment Processing: 99.99%
- Regional Failover: Automatic within 5 minutes

### 4.3 Scalability Targets

- User Base: Support 1 million registered users
- Properties: Handle 100,000 active listings
- Bookings: Process 10,000 concurrent bookings
- Payments: Handle 1,000 transactions per minute

---

## 5. Security Requirements

### 5.1 Authentication & Authorization

- JWT tokens with 15-minute expiration
- Refresh token rotation
- Role-based access control (RBAC)
- API rate limiting per user/IP
