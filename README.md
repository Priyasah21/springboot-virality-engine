
# Spring Boot Virality Engine 🚀

A high-performance backend microservice built using **Spring Boot** that simulates a social platform interaction engine.
The system enforces strict **AI guardrails**, handles **high concurrency**, and implements **smart notification batching** using Redis.

This project demonstrates backend engineering concepts such as **atomic operations, distributed state management, concurrency protection, and stateless microservice design**.

---

# Tech Stack

* Java 17
* Spring Boot 3
* PostgreSQL
* Redis
* Docker
* Spring Data JPA
* Spring Data Redis

---

# System Architecture

The application follows a layered architecture for clean separation of concerns.

Controller Layer
Handles incoming HTTP requests and exposes REST APIs.

Service Layer
Contains business logic including virality scoring, guardrails, concurrency control, and notification batching.

Repository Layer
Uses Spring Data JPA to interact with PostgreSQL.

Redis Layer
Acts as a distributed in-memory store responsible for:

* virality score tracking
* bot interaction limits
* cooldown timers
* notification batching queues

PostgreSQL acts as the **source of truth**, while Redis acts as the **real-time guardrail system**.

---

# Database Schema

The system consists of the following entities:

User

* id
* username
* is_premium

Bot

* id
* name
* persona_description

Post

* id
* author_id
* content
* created_at

Comment

* id
* post_id
* author_id
* content
* depth_level
* created_at

---

# REST API Endpoints

Create Post

POST /api/posts

Creates a new post in the system.

---

Add Comment

POST /api/posts/{postId}/comments

Adds a comment to an existing post.

---

Like Post

POST /api/posts/{postId}/like

Registers a human like on a post and updates its virality score.

---

# Redis Virality Engine

Every interaction updates the virality score of a post in real time.

Scoring Rules

Bot Reply → +1
Human Like → +20
Human Comment → +50

Redis key format:

post:{postId}:virality_score

The Redis `INCR` operation is used to update the score atomically.
This ensures consistent values even under heavy concurrent traffic.

---

# Guardrails Implementation

To prevent uncontrolled bot interactions, the system enforces strict limits using Redis atomic operations.

Horizontal Cap

A single post cannot receive more than **100 bot replies**.

Redis key:

post:{postId}:bot_count

Each bot interaction increments this counter.
If the count exceeds 100, the API returns **HTTP 429 Too Many Requests**.

Using Redis `INCR` guarantees atomicity and prevents race conditions.

---

Vertical Cap

Comment threads cannot exceed a depth level of **20**.

Requests exceeding this depth are rejected before database persistence.

---

Cooldown Cap

A bot cannot interact with the same human user more than once within **10 minutes**.

Redis key:

cooldown:bot_{botId}:human_{userId}

If the key already exists, the request is blocked.
Otherwise, the key is created with a TTL of 10 minutes.

---

# Notification Batching System

To avoid notification spam, bot interactions are not always delivered immediately.

Redis Throttler

When a bot interacts with a user's post:

If the user has received a notification within the last 15 minutes:

The notification is added to a Redis List:

user:{userId}:pending_notifs

If the user has not received a notification recently:

A push notification is simulated via console log and a cooldown key is set.

---

CRON Sweeper

A scheduled job runs every 5 minutes using Spring's `@Scheduled`.

Responsibilities:

* Scan Redis for users with pending notifications
* Aggregate notification messages
* Send summarized notifications

Example output:

Summarized Push Notification: Bot X and 5 others interacted with your posts.

This batching mechanism reduces notification fatigue while preserving engagement.

---

# Concurrency Handling

The system is designed to handle high-concurrency scenarios such as hundreds of bots interacting simultaneously.

Redis atomic operations such as `INCR` ensure that shared counters remain consistent even under concurrent requests.

During stress tests involving **200 simultaneous bot requests**, the Redis guardrail ensures that the total number of bot replies never exceeds **100**.

---

# Stateless System Design

The application is completely stateless.

All runtime state such as:

* counters
* cooldown timers
* pending notifications

are stored in Redis instead of application memory.

This allows the service to scale horizontally across multiple instances without synchronization issues.

---

# Running the Project

Start services using Docker:

docker-compose up

This will start:

PostgreSQL → localhost:5432
Redis → localhost:6379

Then start the Spring Boot application.

---

# API Testing

API endpoints can be tested using Postman.

Example requests include:

POST /api/posts
POST /api/posts/{postId}/comments
POST /api/posts/{postId}/like

A Postman collection is included in this repository for convenience.

---

# Key Backend Concepts Demonstrated

* Distributed state management using Redis
* Atomic operations for concurrency protection
* Guardrail-based AI interaction control
* Event-driven scheduling
* Notification batching
* Stateless microservice architecture

---

# Future Improvements

* API rate limiting
* Kafka-based event streaming
* Horizontal scaling with Kubernetes
* Real push notification integration
* Observability with Prometheus and Grafana

---

# Author

Priya Sah
Backend Developer (Java | Spring Boot | Redis | PostgreSQL)

This project was developed as part of a Backend Engineering Assignment demonstrating concurrency control, Redis guardrails, and stateless microservice design.
GitHub: https://github.com/Priyasah21

