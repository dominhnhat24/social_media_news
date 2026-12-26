# Clozer – Social Networking Platform

**Clozer** is a personal social networking platform project designed to provide users with a modern space to connect, share content, communicate, and interact with friends.

The platform combines familiar social networking experiences inspired by Instagram, Facebook, and TikTok with two distinctive features: **Clozer Tags** and **Shared Moments**.

> **Project Status:** IN PROGRESS  
> **Current Phase:** Requirements Analysis & System Design

---

## 1. Project Overview

Clozer aims to build an integrated social networking experience where users can:

- Share photos, videos, and personal updates.
- Connect with friends and follow other users.
- Discover content through a unified social feed.
- Communicate through real-time messaging.
- Share temporary activity statuses.
- Collaborate with friends through shared photo and video collections.
- Manage personal profiles, privacy, and content visibility.

The system is designed with scalability, maintainability, security, and user privacy in mind.

## 2. Key Features

### 2.1. Unified Social Feed

A unified content feed combining traditional social posts and short-form video experiences.

- Share posts containing images and videos.
- Support multiple media files in a single post.
- Infinite scrolling and content discovery.
- Personalized content recommendations.
- Like, react, comment, reply, repost, and share posts.
- Save posts for later viewing.
- Full-screen immersive browsing experience.
- Video playback and audio controls.

### 2.2. Clozer Tags

A lightweight activity-sharing feature that allows users to express what they are currently doing or planning to do.

Examples:
- Going for coffee.
- Having lunch.
- Watching a movie.
- Playing games.
- Studying or working out.

Users can:
- Create and manage activity tags.
- Set visibility and expiration time.
- Attach messages and activity information.
- Invite or respond to activity participation requests.
- Interact through custom responses and comments.

### 2.3. Shared Moments

A collaborative photo and video-sharing feature that allows multiple users to contribute media to a shared collection.

Key capabilities:
- Create shared moments and invite friends.
- Accept or decline invitations.
- Allow accepted participants to contribute photos and videos.
- Display shared moments on participant profiles.
- Manage individual contributions.
- Remove a shared moment from a personal profile.
- Apply privacy and access-control rules.

### 2.4. Story

A temporary content-sharing feature supporting:

- Photos, videos, and text-based stories.
- Text, emoji, and sticker editing.
- Custom expiration settings.
- Audience and privacy controls.
- Story reactions and replies.
- Viewer lists.
- Story Archive and Profile Highlights.

### 2.5. Social Relationships

Support for multiple relationship types:

- Friend requests and acceptance.
- Following and unfollowing.
- Private account follow requests.
- Unfriend and remove follower.
- Block and report users.

### 2.6. Messaging

A communication module designed for user-to-user conversations.

Planned capabilities:
- Private messaging.
- Real-time message delivery.
- Conversation management.
- Media sharing.
- Message notifications.

### 2.7. User Profile

Each user has a personal profile containing:

- Profile information and avatar.
- Photos and videos.
- Shared Moments.
- Reposted posts.
- Saved posts.
- Privacy and profile visibility settings.

### 2.8. Notifications

Two separate notification systems:

- **Social Notifications:** Likes, comments, follows, friend requests, Story interactions, Clozer Tags, and Shared Moments.
- **System Messages:** Platform announcements, maintenance notifications, security notices, and important updates.

### 2.9. Search & Content Discovery

- Search users by name or username.
- Search posts and hashtags.
- Discover publicly accessible content.
- View recommended content.
- Manage recent search history.

---

## 3. Technology Stack

The planned technology stack:

| Layer | Technology |
|---|---|
| Backend | Java, Spring Boot |
| Backend Security | Spring Security |
| ORM | Spring Data JPA, Hibernate |
| Database | PostgreSQL |
| Frontend Web | React, TypeScript, Vite |
| Mobile Application | React Native, Expo |
| Real-time Communication | WebSocket, STOMP |
| Caching | Redis |
| Message Broker | RabbitMQ |
| Media Processing | FFmpeg |
| Object Storage | MinIO / S3-compatible storage |
| Reverse Proxy | Nginx |
| Containerization | Docker, Docker Compose |
| Version Control | Git, GitHub |

*Technologies are planned and may be introduced progressively during development.*

## 4. System Architecture

Clozer is planned to follow a **Modular Monolith Architecture**.

The backend will be organized into independent business modules within a single Spring Boot application.

Proposed modules:

```text
Clozer
│
├── Authentication
├── User Management
├── Social Relationships
├── Profile
├── Posts & Media
├── Feed & Recommendations
├── Stories
├── Clozer Tags
├── Shared Moments
├── Comments & Reactions
├── Messaging
├── Notifications
├── Search
└── Administration
```

This architecture aims to maintain clear module boundaries while keeping the initial deployment and development process manageable.

## 5. Database Design

PostgreSQL will be used as the primary relational database.

The database is responsible for managing:

- User accounts and profiles.
- Friendships and follow relationships.
- Posts and media metadata.
- Comments and reactions.
- Stories and their visibility settings.
- Clozer Tags and participation requests.
- Shared Moments and invitations.
- Conversations and messages.
- Notifications and system messages.

Media files will be stored separately using object storage rather than storing large binary files directly in PostgreSQL.

Privacy and authorization rules will be enforced on the backend to prevent unauthorized access to private content.

## 6. Security & Privacy

Security is an important consideration throughout the system design.

Planned mechanisms include:

- Authentication and authorization.
- Role-based access control where appropriate.
- Password hashing.
- Private and public account settings.
- Post-level and Story-level visibility controls.
- Backend authorization checks.
- Protection against unauthorized media access.
- User blocking and reporting.
- Input validation and centralized exception handling.

## 7. Development Roadmap

| Phase | Scope | Status |
|---|---|---|
| Phase 1 | Requirements Analysis | In Progress |
| Phase 2 | System Architecture & Database Design | Planned |
| Phase 3 | Authentication & User Management | Planned |
| Phase 4 | Social Relationships & Profile | Planned |
| Phase 5 | Posts, Media & Unified Feed | Planned |
| Phase 6 | Clozer Tags & Shared Moments | Planned |
| Phase 7 | Stories & Notifications | Planned |
| Phase 8 | Messaging & Search | Planned |
| Phase 9 | Testing, Optimization & Deployment | Planned |

## 8. Project Goals

Through this project, I aim to:

- Strengthen Java and Spring Boot backend development skills.
- Apply Object-Oriented Programming and clean code principles.
- Practice RESTful API design.
- Design relational databases and manage complex relationships.
- Implement authentication, authorization, and privacy rules.
- Understand real-time communication and media processing.
- Apply modular architecture to a practical software project.

## 9. Current Development Status

Clozer is currently in the requirements analysis and system design phase.

The initial product scope, core features, business rules, privacy requirements, and proposed technology stack have been defined.

Implementation will proceed incrementally, beginning with the backend foundation and core social networking functionality.

---

**Project:** Clozer  
**Type:** Personal Project  
**Category:** Social Networking Platform  
**Status:** In Progress  
**Backend:** Java / Spring Boot  
**Database:** PostgreSQL
