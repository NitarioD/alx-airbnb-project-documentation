# Airbnb-Style Microservices Architecture

## Overview

This project implements an Airbnb-style microservices architecture for property booking and management. The system is designed to handle search, booking, payments, and notifications through a distributed, event-driven approach.

## Architecture Components

### Core Services

#### **Frontend Layer**

- **Customer App**: User interface for customers to search and book properties
- **Host Manager**: Interface for property hosts to manage listings and bookings
- **Home Booking Management Software**: Comprehensive management system for property bookings

#### **API Gateway & Routing**

- **Natal Manager**: Main entry point and request router
- **Arts**: Additional routing/service layer component

#### **Business Services**

1. **Search Service**

   - Handles property search functionality
   - Integrates with Dates Search for availability checking
   - Processes search queries from customers

2. **Booking Service**

   - Manages the complete booking lifecycle
   - Generates Booking IDs
   - Handles booking creation and management

3. **Payment Service**

   - Processes payment transactions
   - Manages billing and financial operations
   - Handles payment activation workflows

4. **Home Service**
   - Manages property listings and host services
   - Handles property-related operations

### Data Layer

#### **Databases**

- **Cassandra**: Primary database for scalable data storage
- **Master Databases**:
  - Home Booking Master
  - Property/Listing Master

#### **Data Processing**

- **Apache Spark Streaming Service**: Real-time data processing and analytics
- **Content Distribution Network**: Manages static content and media distribution

### Event-Driven Communication

#### **Kafka Message Bus**

The system uses Kafka for asynchronous communication between services:

- **Kafka Consumer (Submit)**: Processes booking submission events
- **Kafka Consumer (Activate)**: Handles booking activation events
- **Kafka Consumer (Notification)**: Manages notification events

### Supporting Components

- **Hueh El Di Mysock**: Configuration/management service
- **Indoorp**: Internal operational service
- **Briefs**: Documentation/reporting service
- **SportX**: Additional business service module

## Technology Stack

- **Message Broker**: Apache Kafka
- **Stream Processing**: Apache Spark Streaming
- **Database**: Cassandra
- **Services**: Microservices architecture with Java/Spring Boot
- **Content Delivery**: CDN for media assets
- **Mobile**: Android application support

## Workflow

1. **Search Flow**: Customer → Search Service → Dates Search → Results
2. **Booking Flow**: Customer → Booking Service → Kafka Submit → Payment Service
3. **Payment Flow**: Payment Service → Kafka Activate → Notification Service
4. **Management Flow**: Host Manager → Home Service → Booking Management

## Key Features

- **Scalable Search**: Distributed search with availability checking
- **Event-Driven Architecture**: Loose coupling through Kafka events
- **Real-time Processing**: Spark streaming for real-time analytics
- **Reliable Bookings**: Transaction-safe booking management
- **Multi-platform Support**: Web and mobile applications

## Deployment

The system is designed for cloud-native deployment with:

- Containerized microservices
- Horizontal scaling capabilities
- Fault-tolerant data storage
- Distributed caching and CDN

## Monitoring & Operations

- Centralized logging and monitoring
- Performance metrics collection
- Health checks and circuit breakers
- Automated scaling policies

This architecture provides a robust, scalable foundation for an Airbnb-style property booking platform with clear separation of concerns and resilient communication patterns.
