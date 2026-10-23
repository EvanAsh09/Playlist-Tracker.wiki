# Playlist-Tracker — System Design & Architecture

**Project:** Playlist-Tracker  
**Platform:** Web Application → Native iOS Application  
**Status:** Planning & Design  
**Last Updated:** October 23, 2026

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Project Scope](#2-project-scope)
3. [Technology Stack](#3-technology-stack)
4. [System Architecture](#4-system-architecture)
5. [Apple Music Integration](#5-apple-music-integration)
6. [Playlist Monitoring System](#6-playlist-monitoring-system)
7. [Database Design](#7-database-design)
8. [API Design](#8-api-design)
9. [User Interface Design](#9-user-interface-design)
10. [Security and Privacy](#10-security-and-privacy)
11. [Testing Strategy](#11-testing-strategy)
12. [Project Structure](#12-project-structure)
13. [Development Roadmap](#13-development-roadmap)
14. [Risks and Challenges](#14-risks-and-challenges)
15. [Future Enhancements](#15-future-enhancements)
16. [Success Criteria](#16-success-criteria)

---

# 1. Project Overview

## 1.1 Description

Playlist-Tracker is an application designed to monitor Apple Music playlists, detect songs that have been removed, and maintain a historical record of playlist changes.

Apple Music users may occasionally discover that songs are missing from their playlists without knowing when or why they disappeared. This can occur because of changes in music availability, licensing, catalog updates, synchronization issues, or modifications made by the user.

Playlist-Tracker addresses this problem by periodically retrieving playlist information, comparing it against previously stored records, and identifying changes.

The application will initially be developed as a web-based platform, with plans to expand into a native iOS application.

## 1.2 Problem Statement

Apple Music does not provide users with a comprehensive, easily accessible history of songs removed from their playlists.

This creates several problems:

- Users may not notice when songs disappear.
- Missing songs can be difficult to remember or identify.
- Users have limited visibility into historical playlist changes.
- Recovering songs can require manually searching the Apple Music catalog.
- Large playlists are especially difficult to monitor manually.

## 1.3 Proposed Solution

Playlist-Tracker will maintain independent records of selected Apple Music playlists and their contents.

By comparing current playlist data with previously recorded snapshots, the application can identify songs that are no longer present.

Users will be able to review missing songs, inspect playlist history, and access recovery tools.

The system will preserve historical information even when a song is no longer accessible through Apple Music.

## 1.4 Project Goals

The primary goals are:

1. Provide secure Apple Music account authorization.
2. Retrieve and display user playlists.
3. Allow users to select playlists for monitoring.
4. Automatically identify removed songs.
5. Maintain a persistent history of playlist changes.
6. Provide an intuitive dashboard for reviewing changes.
7. Support song recovery when possible.
8. Establish a reusable backend for future web and iOS clients.

---

# 2. Project Scope

## 2.1 Minimum Viable Product (MVP)

The initial release will focus on core playlist monitoring functionality.

### MVP Features

- Apple Music account authorization
- Playlist retrieval
- Playlist selection and monitoring controls
- Initial playlist snapshots
- Manual playlist synchronization
- Song removal detection
- Historical removal records
- Dashboard displaying missing songs
- Basic playlist statistics

The MVP will prioritize reliable tracking over advanced interface features.

## 2.2 Planned Features

Following the MVP, additional functionality may include:

- Automatic scheduled playlist synchronization
- Email or push notifications
- Song addition history
- Playlist backup and export
- Song restoration assistance
- Advanced filtering and searching
- Playlist change analytics
- Multi-user accounts
- Native iOS application

## 2.3 Out of Scope for the MVP

The initial version will not attempt to:

- Download or store copyrighted audio files.
- Bypass Apple Music subscription requirements.
- Guarantee restoration of unavailable songs.
- Determine the exact cause of every song removal.
- Modify playlists without explicit user authorization.
- Provide continuous real-time monitoring.

---

# 3. Technology Stack

| Component | Technology | Purpose |
|---|---|---|
| Backend | Python / FastAPI | API endpoints and application logic |
| Frontend | React / TypeScript | Interactive web application |
| Build Tool | Vite | Frontend development and bundling |
| Database | SQLite → PostgreSQL | Persistent application data |
| ORM | SQLAlchemy | Database models and queries |
| Migrations | Alembic | Database schema management |
| Music Integration | Apple Music API / MusicKit | Apple Music authorization and data |
| Scheduling | Python scheduler / background worker | Periodic playlist synchronization |
| API Communication | REST / JSON | Frontend and backend communication |
| Version Control | Git / GitHub | Source control and collaboration |
| Backend Testing | Pytest | Automated Python testing |
| Frontend Testing | Vitest | Automated frontend testing |
| iOS (Future) | Swift / SwiftUI | Native iPhone application |

## 3.1 Backend — FastAPI

FastAPI will provide the application's primary backend services.

### Responsibilities

- Managing application data
- Handling authorized Apple Music API interactions
- Retrieving playlist information
- Processing playlist snapshots
- Comparing historical and current playlist contents
- Recording detected changes
- Exposing REST API endpoints
- Supporting scheduled monitoring tasks

FastAPI is selected because of its lightweight architecture, Python compatibility, and suitability for building APIs shared by multiple clients.

## 3.2 Frontend — React and TypeScript

React will be responsible for the user interface.

TypeScript will provide static type checking to improve maintainability and reduce development errors.

### Frontend Components

- User dashboard
- Playlist selection
- Playlist details
- Missing song history
- Monitoring controls
- Application settings

## 3.3 Database

SQLite will be used during initial local development to simplify setup.

PostgreSQL is the intended production database when the application requires hosted persistence, concurrent access, and multiple users.

SQLAlchemy and Alembic will help maintain consistent database models and migrations across environments.

---

# 4. System Architecture

Playlist-Tracker will use a client-server architecture.

The frontend and backend will be developed as separate components communicating through REST API endpoints.

## 4.1 Architecture Diagram

```mermaid
flowchart TD
    A[React Web Application] --> B[FastAPI Backend]
    I[Future SwiftUI Application] --> B
    B --> C[Application Database]
    B --> D[Apple Music API]
    E[Background Scheduler] --> B
    B --> F[Playlist Comparison Engine]
    F --> C
    F --> G[Change History]
    G --> C
```

## 4.2 Frontend Responsibilities

The frontend will:

- Display playlist information.
- Allow users to enable or disable monitoring.
- Present detected playlist changes.
- Provide access to historical records.
- Display synchronization status.
- Communicate with backend endpoints.

## 4.3 Backend Responsibilities

The backend will:

- Validate and process API requests.
- Manage authorized access to Apple Music.
- Maintain playlist and song records.
- Coordinate synchronization.
- Execute playlist comparison logic.
- Store detected changes.
- Handle application errors.
- Provide data to the frontend and future iOS client.

## 4.4 Separation of Concerns

The application will separate user interface logic, API handling, database operations, and playlist comparison logic.

This separation is important because the future iOS application should be able to reuse the existing backend without requiring a complete redesign.

---

# 5. Apple Music Integration

## 5.1 Apple Music API

The application will use Apple's official developer tools to retrieve playlist information.

### Relevant Resources

- [Apple Music API Documentation](https://developer.apple.com/documentation/applemusicapi/)
- [MusicKit Documentation](https://developer.apple.com/musickit/)

## 5.2 Authentication and Authorization

Accessing personal Apple Music library information requires appropriate developer credentials and user authorization.

The planned integration will involve:

1. Configuring Apple Music developer credentials.
2. Initializing MusicKit in the web application.
3. Requesting permission from the user.
4. Obtaining the necessary authorization token.
5. Retrieving permitted library data.
6. Managing authorization expiration and failures.

The application must not request or store the user's Apple ID password.

Developer private keys must never be exposed in frontend code.

> **Implementation Dependency:** Apple Developer Program access, token generation, MusicKit web authorization, and the required library endpoints must be validated during initial development.

## 5.3 Playlist Data

The application will attempt to retrieve:

- Playlist identifier
- Playlist name
- Playlist description, when available
- Playlist track collection
- Track identifiers
- Track titles
- Artist names
- Album names
- Duration, when available
- Artwork references, when available
- Catalog identifiers, when available

Not every field is guaranteed to be available for every song.

## 5.4 Integration Limitations

The application must account for:

- API rate limits and request failures
- Expired authorization
- Catalog identifier changes
- Regional availability differences
- Deleted or inaccessible playlists
- Temporary synchronization inconsistencies
- Incomplete API responses
- User-created playlist modifications

A song's disappearance from an API response does not automatically prove that Apple Music permanently removed it.

---

# 6. Playlist Monitoring System

## 6.1 Initial Snapshot

When a user enables monitoring for a playlist, the application retrieves the playlist's complete track collection.

The system records this collection as the initial snapshot.

This establishes the baseline against which future changes will be compared.

## 6.2 Synchronization Process

Each synchronization will:

1. Identify playlists scheduled for monitoring.
2. Request the current playlist contents.
3. Retrieve all available pages of track data.
4. Validate that retrieval completed successfully.
5. Normalize song identifiers and metadata.
6. Compare current contents against the previous successful snapshot.
7. Identify additions, removals, and other relevant changes.
8. Record detected changes.
9. Save the new snapshot.
10. Update synchronization status.

## 6.3 Comparison Algorithm

The comparison engine will identify differences between two playlist snapshots.

### Basic Example

```python
previous_songs = set(previous_snapshot)
current_songs = set(current_snapshot)

removed_songs = previous_songs - current_songs
added_songs = current_songs - previous_songs
```

This example illustrates the basic comparison concept.

The production implementation will use playlist-track identities or occurrence counts as appropriate because playlists may contain duplicate songs and identifiers may change.

## 6.4 Missing Song Detection

A song will initially be marked as potentially missing when it appears in a previous successful snapshot but not in the current snapshot.

To reduce false positives, the application may require confirmation through a subsequent successful synchronization.

### Missing Song Records

Each missing song record will include:

- Song title
- Artist
- Album, if available
- Original playlist
- Last observed timestamp
- First missing timestamp
- Detection status
- Recovery status

## 6.5 Detection Statuses

| Status | Description |
|---|---|
| Present | Song exists in the current playlist |
| Potentially Missing | Song absent from one successful comparison |
| Confirmed Missing | Absence verified by the confirmation policy |
| Restored | Previously missing song detected again |
| Unavailable | Catalog availability issue identified, where supported |
| Unknown | Insufficient information to classify the change |

The system should distinguish observed changes from assumptions about their causes.

## 6.6 Monitoring Frequency

The initial MVP will support manual synchronization.

Scheduled monitoring will be added after the comparison engine is tested.

### Possible Monitoring Intervals

- Every 6 hours
- Every 12 hours
- Every 24 hours

The final frequency will depend on API limitations, server resources, and application requirements.

> **Important:** The timestamp stored for a missing song represents when the change was detected, not necessarily the exact moment the song disappeared.

---

# 7. Database Design

The database must preserve playlist history independently of Apple Music.

## 7.1 Primary Entities

### Users

Stores application account information and associated authorization metadata.

### Playlists

Stores monitored playlist identifiers, ownership, names, and monitoring settings.

### Songs

Stores song metadata and available Apple Music identifiers.

### Playlist Snapshots

Stores records of successful playlist synchronization events.

### Snapshot Tracks

Stores the songs and their positions or occurrences within each snapshot.

### Playlist Changes

Stores detected additions, removals, and restorations.

### Sync Jobs

Stores synchronization attempts, results, errors, and completion timestamps.

## 7.2 Entity Relationship Diagram

```mermaid
erDiagram
    USERS ||--o{ PLAYLISTS : monitors
    PLAYLISTS ||--o{ PLAYLIST_SNAPSHOTS : contains
    PLAYLIST_SNAPSHOTS ||--o{ SNAPSHOT_TRACKS : includes
    SONGS ||--o{ SNAPSHOT_TRACKS : referenced_by
    PLAYLISTS ||--o{ PLAYLIST_CHANGES : records
    SONGS ||--o{ PLAYLIST_CHANGES : associated_with
    PLAYLISTS ||--o{ SYNC_JOBS : schedules
```

## 7.3 Example Database Fields

### Users

| Field | Type |
|---|---|
| id | UUID / Integer |
| created_at | Timestamp |
| updated_at | Timestamp |
| account_status | String |

### Playlists

| Field | Type |
|---|---|
| id | UUID / Integer |
| user_id | Foreign Key |
| apple_playlist_id | String |
| name | String |
| monitoring_enabled | Boolean |
| last_successful_sync | Timestamp |

### Songs

| Field | Type |
|---|---|
| id | UUID / Integer |
| apple_library_id | Nullable String |
| apple_catalog_id | Nullable String |
| title | String |
| artist | String |
| album | Nullable String |
| duration_ms | Nullable Integer |

### Playlist Snapshots

| Field | Type |
|---|---|
| id | UUID / Integer |
| playlist_id | Foreign Key |
| captured_at | Timestamp |
| track_count | Integer |
| sync_job_id | Foreign Key |

### Snapshot Tracks

| Field | Type |
|---|---|
| id | UUID / Integer |
| snapshot_id | Foreign Key |
| song_id | Foreign Key |
| position | Integer |
| occurrence_key | String |

### Playlist Changes

| Field | Type |
|---|---|
| id | UUID / Integer |
| playlist_id | Foreign Key |
| song_id | Foreign Key |
| change_type | String |
| detected_at | Timestamp |
| status | String |
| previous_snapshot_id | Foreign Key |
| current_snapshot_id | Foreign Key |

> **Note:** These schemas are preliminary and will be refined during implementation.

The final design must preserve historical song metadata even if an Apple Music identifier becomes invalid.

---

# 8. API Design

The backend will expose REST endpoints for the frontend and future iOS application.

## 8.1 Proposed Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/playlists` | Retrieve available playlists |
| GET | `/api/playlists/{id}` | Retrieve playlist details |
| POST | `/api/playlists/{id}/monitor` | Enable monitoring |
| DELETE | `/api/playlists/{id}/monitor` | Disable monitoring |
| POST | `/api/playlists/{id}/sync` | Request synchronization |
| GET | `/api/playlists/{id}/history` | Retrieve playlist history |
| GET | `/api/changes` | Retrieve detected changes |
| GET | `/api/sync-jobs/{id}` | Retrieve synchronization status |
| GET | `/api/health` | Service health check |

Endpoints will use JSON responses and appropriate HTTP status codes.

## 8.2 API Security

Protected endpoints must validate the requesting user's identity and authorization.

A user must not be able to access another user's playlist history by changing a URL identifier.

## 8.3 Error Handling

The API should return structured errors for:

- Invalid requests
- Missing playlists
- Unauthorized access
- Expired Apple Music authorization
- Apple Music service failures
- Incomplete synchronization
- Database errors

Failed synchronization attempts must not overwrite valid snapshots.

---

# 9. User Interface Design

## 9.1 Design Goals

The interface should be:

- Simple and intuitive
- Responsive across desktop and mobile browsers
- Focused on playlist status and changes
- Accessible and readable
- Consistent across pages
- Easy to extend for future features

## 9.2 Main Dashboard

The dashboard will provide an overview of the user's monitored playlists.

### Dashboard Information

- Total monitored playlists
- Total tracked songs
- Number of detected missing songs
- Most recent synchronization
- Recent playlist changes
- Synchronization warnings

## 9.3 Playlist Details Page

Each playlist will have a dedicated details page displaying:

- Playlist name
- Total songs
- Monitoring status
- Last synchronization
- Missing song count
- Current track collection
- Historical changes
- Manual synchronization control

## 9.4 Missing Songs Page

The missing songs page will serve as the primary recovery interface.

### User Actions

- View missing songs across all monitored playlists.
- Filter results by playlist.
- Search by song or artist.
- Sort by detection date.
- Inspect previous song metadata.
- Open a matching song in Apple Music.
- Mark a change as reviewed.

## 9.5 Settings Page

The settings page will eventually support:

- Apple Music connection management
- Playlist monitoring preferences
- Synchronization frequency
- Notification preferences
- Account settings
- Data export and deletion

---

# 10. Security and Privacy

## 10.1 Security Requirements

The application will follow standard web application security practices.

These include:

- HTTPS for production communication
- Secure management of developer credentials
- Protected authentication sessions
- Authorization checks on protected endpoints
- Input validation
- Restricted cross-origin access
- Secure handling of sensitive tokens
- Dependency updates
- Environment-based configuration

## 10.2 Credential Storage

Sensitive configuration values must not be committed to GitHub.

Environment variables or an appropriate secrets manager will be used for private credentials.

The repository will include a `.env.example` file documenting required configuration variables without exposing actual secrets.

## 10.3 Data Privacy

The application will store only the information needed to provide playlist monitoring and history.

Users should eventually be able to export or delete their stored playlist data.

Music metadata will be stored for tracking purposes; copyrighted audio content will not be downloaded or stored.

---

# 11. Testing Strategy

## 11.1 Unit Testing

Unit tests will verify:

- Song comparison logic
- Addition detection
- Removal detection
- Duplicate song handling
- Song restoration detection
- Identifier normalization
- Snapshot validation

## 11.2 Integration Testing

Integration tests will verify:

- API and database interactions
- Playlist synchronization
- Snapshot persistence
- Change history generation
- Authorization handling
- Failed synchronization recovery

## 11.3 Frontend Testing

Frontend tests will verify:

- Playlist rendering
- Dashboard statistics
- Monitoring controls
- Missing song lists
- Loading and error states
- Responsive layouts

## 11.4 Important Edge Cases

The application must handle:

- Empty playlists
- Deleted playlists
- Renamed playlists
- Duplicate songs
- Reordered songs
- Songs removed and later re-added
- Changed Apple Music identifiers
- Unavailable songs
- Expired authorization
- Network interruptions
- Partial API responses
- Multiple overlapping synchronization attempts

> **Critical Requirement:** An incomplete or failed synchronization must never be interpreted as evidence that every missing track was removed.

---

# 12. Project Structure

The following repository layout is proposed:

```text
Playlist-Tracker/
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── core/
│   │   ├── models/
│   │   ├── schemas/
│   │   ├── services/
│   │   │   ├── apple_music/
│   │   │   ├── monitoring/
│   │   │   └── notifications/
│   │   ├── db/
│   │   └── main.py
│   │
│   ├── tests/
│   ├── alembic/
│   └── requirements.txt
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── hooks/
│   │   └── types/
│   │
│   ├── public/
│   └── package.json
│
├── docs/
│
├── .gitignore
├── .env.example
└── README.md
```

The future iOS application may be added under a separate `ios/` directory or maintained in a dedicated repository.

---

# 13. Development Roadmap

## Milestone 1 — Project Initialization

**Tasks:**

- [ ] Create GitHub repository.
- [ ] Initialize backend and frontend.
- [ ] Configure Python and Node.js environments.
- [ ] Establish project structure.
- [ ] Configure Git ignore rules.
- [ ] Create initial documentation.
- [ ] Establish testing conventions.

**Deliverable:** Running frontend and backend development environments.

## Milestone 2 — Apple Music Integration

**Tasks:**

- [ ] Configure Apple developer credentials.
- [ ] Implement MusicKit authorization.
- [ ] Retrieve user playlists.
- [ ] Retrieve complete playlist track collections.
- [ ] Handle authorization and API failures.

**Deliverable:** Authorized retrieval and display of Apple Music playlists.

## Milestone 3 — Database and Snapshot System

**Tasks:**

- [ ] Design database models.
- [ ] Configure SQLAlchemy and Alembic.
- [ ] Store playlist metadata.
- [ ] Store song metadata.
- [ ] Save playlist snapshots.
- [ ] Validate database persistence.

**Deliverable:** Persistent playlist records and historical snapshots.

## Milestone 4 — Change Detection

**Tasks:**

- [ ] Implement snapshot comparison.
- [ ] Detect removed songs.
- [ ] Detect added songs.
- [ ] Handle duplicates and reordered tracks.
- [ ] Implement missing-song confirmation.
- [ ] Record historical changes.

**Deliverable:** Reliable playlist change detection engine.

## Milestone 5 — Web Dashboard

**Tasks:**

- [ ] Build dashboard layout.
- [ ] Display monitored playlists.
- [ ] Implement playlist selection.
- [ ] Create missing song history page.
- [ ] Add manual synchronization.
- [ ] Display synchronization status.

**Deliverable:** Functional MVP web application.

## Milestone 6 — Automated Monitoring

**Tasks:**

- [ ] Implement scheduled synchronization.
- [ ] Prevent overlapping synchronization jobs.
- [ ] Add retry and failure handling.
- [ ] Configure monitoring preferences.
- [ ] Validate background operation.

**Deliverable:** Automatic playlist monitoring.

## Milestone 7 — Recovery and Notifications

**Tasks:**

- [ ] Add song recovery assistance.
- [ ] Add playlist export functionality.
- [ ] Implement notifications.
- [ ] Improve history filtering.
- [ ] Expand error reporting.

**Deliverable:** Enhanced playlist management experience.

## Milestone 8 — Production Deployment

**Tasks:**

- [ ] Configure PostgreSQL.
- [ ] Deploy backend and frontend.
- [ ] Configure HTTPS.
- [ ] Secure application credentials.
- [ ] Implement production logging.
- [ ] Complete security and integration testing.

**Deliverable:** Hosted web application.

## Milestone 9 — Native iOS Application

**Tasks:**

- [ ] Initialize SwiftUI project.
- [ ] Connect to existing backend.
- [ ] Implement Apple Music authorization for iOS.
- [ ] Recreate core dashboard functionality.
- [ ] Display missing songs and history.
- [ ] Integrate notifications where appropriate.
- [ ] Test on physical iPhone devices.

**Deliverable:** Native iOS client using the established backend.

---

# 14. Risks and Challenges

| Risk | Impact | Mitigation |
|---|---|---|
| Apple Music API limitations | Restricted access to playlist information | Validate required endpoints early |
| Temporary synchronization failures | False missing-song alerts | Require complete successful snapshots |
| Track identifier changes | Incorrect change detection | Preserve metadata and use robust matching |
| Apple developer requirements | Integration delays | Confirm credentials during early development |
| Background scheduling failures | Missed synchronization windows | Log jobs and track last successful sync |
| Database data loss | Lost playlist history | Backups and database migrations |
| Unauthorized access | Privacy and security risks | Authentication and per-user authorization |
| Future iOS integration | Additional development complexity | Maintain a reusable REST API |

---

# 15. Future Enhancements

## 15.1 Playlist Recovery

Allow users to review missing songs and add available matches back to their playlists with explicit authorization.

## 15.2 Playlist Backups

Export playlist history to JSON or CSV so users can retain an independent record of their music collections.

## 15.3 Advanced Analytics

Display trends such as:

- Songs removed over time
- Playlists with the most changes
- Total historical additions and removals
- Restoration frequency
- Long-term playlist growth

## 15.4 Cross-Platform Support

The backend architecture may eventually support additional music services, such as Spotify, through separate integration modules.

## 15.5 Native iOS Experience

The iOS application will provide a mobile-first interface while sharing the same backend, historical records, and comparison logic as the web application.

---

# 16. Success Criteria

The MVP will be considered successful when:

- [ ] A user can authorize Apple Music access.
- [ ] The application can retrieve complete selected playlists.
- [ ] Playlist data can be stored persistently.
- [ ] Two successful snapshots can be compared accurately.
- [ ] Removed songs are detected without confusing reordering with removal.
- [ ] Missing songs remain visible in historical records.
- [ ] Failed API requests do not generate false removals.
- [ ] Users can view detected changes through a functional web dashboard.
- [ ] The backend exposes reusable endpoints suitable for a future iOS client.

---

# Conclusion

Playlist-Tracker aims to solve a common problem for Apple Music users by providing visibility into playlist changes and preserving information that might otherwise be lost.

The application will begin with a focused web-based MVP emphasizing reliable data retrieval, historical snapshots, and missing-song detection.

Its modular architecture will support additional functionality, automated monitoring, and eventual development of a native iOS application.

The primary development priority is **accuracy and reliability**. Before expanding into notifications, analytics, or recovery features, the system must consistently distinguish genuine playlist changes from temporary API or synchronization failures.

---

**Document Status:** Initial Design  
**Project:** Playlist-Tracker  
**Maintained in:** GitHub Wiki

*This document will be updated as implementation decisions are finalized and development progresses.*