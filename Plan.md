# MyBible Application - Business Requirements & Implementation Plan

## Executive Summary

MyBible is a personal Bible study application that provides comprehensive tools for scripture reading, study, and spiritual growth. The application supports multiple Bible translations, personal note-taking, passage bookmarking, text highlighting, and reading plan tracking.

---

## Part 1: Business Requirements

### 1.1 Vision Statement

Create a modern, accessible Bible study application that helps users engage deeply with Scripture through multiple translations, personal annotations, and structured reading plans.

### 1.2 Target Users

| User Type | Description | Primary Needs |
|-----------|-------------|---------------|
| **Personal Bible Reader** | Individual seeking daily scripture reading | Easy navigation, multiple translations, reading plans |
| **Bible Student** | Person doing in-depth study | Notes, cross-references, parallel translations, search |
| **Small Group Leader** | Teacher/facilitator for group studies | Shareable notes, bookmarks, reading plan assignment |
| **Casual Browser** | Quick reference lookups | Fast search, simple UI, no login required |

### 1.3 Core Business Requirements

#### BR-1: Bible Reading (Critical)
- **BR-1.1**: Users must be able to read any Bible passage by book, chapter, and verse
- **BR-1.2**: Users must be able to switch between multiple translations
- **BR-1.3**: Users must be able to view passages in parallel (side-by-side translations)
- **BR-1.4**: The application must support at least 10 public domain translations
- **BR-1.5**: Navigation must support book lists, chapter lists, and direct reference entry

#### BR-2: Search (Critical)
- **BR-2.1**: Users must be able to search for words/phrases across the entire Bible
- **BR-2.2**: Search must support filtering by translation, testament, or specific books
- **BR-2.3**: Search results must show verse context and allow navigation to full passage
- **BR-2.4**: Search must return results within 2 seconds for typical queries

#### BR-3: Personal Notes (High)
- **BR-3.1**: Authenticated users must be able to create study notes linked to passages
- **BR-3.2**: Notes must support rich text (bold, italic, lists, links)
- **BR-3.3**: Users must be able to search within their own notes
- **BR-3.4**: Notes must be organized and browsable by passage reference
- **BR-3.5**: Users must be able to tag notes for categorization

#### BR-4: Bookmarks (High)
- **BR-4.1**: Authenticated users must be able to bookmark any passage
- **BR-4.2**: Bookmarks must support custom labels
- **BR-4.3**: Users must be able to view and manage all bookmarks
- **BR-4.4**: Bookmarks must be sortable by date added or passage order

#### BR-5: Highlights (Medium)
- **BR-5.1**: Authenticated users must be able to highlight verse text
- **BR-5.2**: Highlights must support multiple colors (yellow, green, blue, pink)
- **BR-5.3**: Users must be able to view all highlighted passages
- **BR-5.4**: Highlights must persist across sessions

#### BR-6: Reading Plans (Medium)
- **BR-6.1**: Users must be able to choose from pre-defined reading plans
- **BR-6.2**: Reading plans must include: Bible in a Year, Gospels, Psalms, Proverbs
- **BR-6.3**: Users must be able to track daily progress
- **BR-6.4**: The application must show current day's reading and completion status
- **BR-6.5**: Users must be able to mark days as complete

#### BR-7: User Authentication (High)
- **BR-7.1**: Users must be able to register with email and password
- **BR-7.2**: Users must be able to log in to access personal content
- **BR-7.3**: Guest users must be able to read Bible without authentication
- **BR-7.4**: User data must be private and secure
- **BR-7.5**: Password reset functionality must be available

#### BR-8: Cross-References (Low - Future)
- **BR-8.1**: System should display related passages for key verses
- **BR-8.2**: Cross-references should be navigable with single click

### 1.4 Non-Functional Requirements

#### NFR-1: Performance
- Page load time < 3 seconds on standard connection
- Search results returned < 2 seconds
- API response time < 500ms for 95th percentile

#### NFR-2: Availability
- 99.9% uptime target
- Graceful degradation when database unavailable

#### NFR-3: Security
- HTTPS for all connections
- Password hashing with SHA-256
- JWT tokens with 24-hour expiration
- SQL injection prevention via prepared statements

#### NFR-4: Scalability
- Support 1,000 concurrent users initially
- Horizontal scaling via Google Cloud Run

#### NFR-5: Accessibility
- Responsive design for mobile and desktop
- Minimum font size of 14px for readability
- High contrast mode for visually impaired

---

## Part 2: Available Bible Data

### 2.1 Included Translations

The `bibles/` folder contains **10 Bible translation files**:

| File | Translation | Verses | Size | Era |
|------|-------------|--------|------|-----|
| `kjv.json` | King James Version | 31,102 | 6.3 MB | 1611/1769 |
| `asv.json` | American Standard Version | 31,102 | 6.2 MB | 1901 |
| `asvs.json` | ASV with Strongs Numbers | 31,102 | 8.6 MB | 1901 |
| `web.json` | World English Bible | 31,102 | 6.1 MB | 2000 |
| `net.json` | New English Translation | 31,102 | 6.3 MB | 2001 |
| `geneva.json` | Geneva Bible | 31,102 | 6.2 MB | 1560 |
| `bishops.json` | Bishops' Bible | 31,102 | 6.3 MB | 1568 |
| `coverdale.json` | Coverdale Bible | 31,102 | 6.2 MB | 1535 |
| `tyndale.json` | Tyndale Bible | ~13,000 | 2.6 MB | 1525 (NT only) |
| `kjv_strongs.json` | KJV with Strongs Numbers | 31,102 | 9.5 MB | 1611/1769 |

### 2.2 JSON Data Format

```json
{
  "metadata": {
    "name": "Authorized King James Version",
    "shortname": "KJV",
    "module": "kjv",
    "year": "1611 / 1769",
    "description": "..."
  },
  "verses": [
    {
      "book_name": "Genesis",
      "chapter": 1,
      "verse": 1,
      "text": "In the beginning God created the heaven and the earth."
    }
  ]
}
```

### 2.3 Book Order (66 Books)

**Old Testament (39 books):**
Genesis, Exodus, Leviticus, Numbers, Deuteronomy, Joshua, Judges, Ruth, 1 Samuel, 2 Samuel, 1 Kings, 2 Kings, 1 Chronicles, 2 Chronicles, Ezra, Nehemiah, Esther, Job, Psalms, Proverbs, Ecclesiastes, Song of Solomon, Isaiah, Jeremiah, Lamentations, Ezekiel, Daniel, Hosea, Joel, Amos, Obadiah, Jonah, Micah, Nahum, Habakkuk, Zephaniah, Haggai, Zechariah, Malachi

**New Testament (27 books):**
Matthew, Mark, Luke, John, Acts, Romans, 1 Corinthians, 2 Corinthians, Galatians, Ephesians, Philippians, Colossians, 1 Thessalonians, 2 Thessalonians, 1 Timothy, 2 Timothy, Titus, Philemon, Hebrews, James, 1 Peter, 2 Peter, 1 John, 2 John, 3 John, Jude, Revelation

---

## Part 3: Technical Architecture

### 3.1 Technology Stack

| Layer | Technology | Purpose |
|-------|------------|---------|
| **Frontend** | HTML/CSS/JavaScript | Web client interface |
| **API Server** | JAC + Jetty 12 | REST API backend |
| **Database** | PostgreSQL 15+ | User data persistence |
| **Bible Data** | JSON files | Scripture text (file-based or DB) |
| **Authentication** | JWT (HS256) | Stateless auth tokens |
| **Deployment** | Google Cloud Run | Container hosting |
| **Database Host** | Google Cloud SQL | Managed PostgreSQL |

### 3.2 System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        PRESENTATION                              │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐  │
│  │   Web Browser   │  │   PWA (Mobile)  │  │  API Clients    │  │
│  └────────┬────────┘  └────────┬────────┘  └────────┬────────┘  │
└───────────┼───────────────────┼───────────────────┼─────────────┘
            │                   │                   │
            └───────────────────┼───────────────────┘
                                │ HTTPS
┌───────────────────────────────┼─────────────────────────────────┐
│                          API LAYER                               │
│  ┌────────────────────────────▼────────────────────────────────┐│
│  │              MyBibleRouter.script (Jetty 12)                ││
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐        ││
│  │  │  Auth    │ │ Passages │ │  Notes   │ │  Plans   │        ││
│  │  │ Handlers │ │ Handlers │ │ Handlers │ │ Handlers │        ││
│  │  └──────────┘ └──────────┘ └──────────┘ └──────────┘        ││
│  └────────────────────────────┬────────────────────────────────┘│
└───────────────────────────────┼─────────────────────────────────┘
                                │
┌───────────────────────────────┼─────────────────────────────────┐
│                       SERVICE LAYER                              │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐             │
│  │ BibleService │ │ NotesService │ │ PlansService │             │
│  │ (JSON files) │ │   (CRUD)     │ │   (CRUD)     │             │
│  └──────┬───────┘ └──────┬───────┘ └──────┬───────┘             │
└─────────┼────────────────┼────────────────┼─────────────────────┘
          │                │                │
┌─────────┼────────────────┼────────────────┼─────────────────────┐
│         │           DATA LAYER            │                      │
│  ┌──────▼───────┐ ┌──────▼───────┐ ┌──────▼───────┐             │
│  │ bibles/*.json│ │  PostgreSQL  │ │   Cache      │             │
│  │  (10 files)  │ │  (Cloud SQL) │ │  (In-memory) │             │
│  └──────────────┘ └──────────────┘ └──────────────┘             │
└─────────────────────────────────────────────────────────────────┘
```

### 3.3 Database Schema Summary

| Table | Records | Purpose |
|-------|---------|---------|
| `AUTH_USERS` | ~1K | User accounts |
| `TRANSLATIONS` | 10 | Bible metadata |
| `BOOKS` | 660 | 66 books x 10 translations |
| `VERSES` | ~311K | All verses (optional if using JSON) |
| `NOTES` | ~10K | User study notes |
| `BOOKMARKS` | ~5K | User bookmarks |
| `HIGHLIGHTS` | ~5K | User highlights |
| `READING_PLANS` | ~10 | Pre-defined plans |
| `READING_PLAN_ENTRIES` | ~3.7K | Daily readings |
| `USER_READING_PROGRESS` | ~2K | User progress |
| `TAGS` | ~500 | Note/bookmark tags |
| `ACTIVITY_LEDGER` | ~50K | Audit trail |

---

## Part 4: Implementation Plan

### Phase 1: Foundation (Week 1-2)

#### Week 1: Project Setup & Data Layer

**Day 1-2: Environment Setup**
- [ ] Create `bin/SetMyBible.bat` environment script
- [ ] Create `config/properties/Properties.xml` configuration
- [ ] Set up PostgreSQL database locally
- [ ] Create `bin/allPhases.bat` build orchestrator

**Day 3-4: Data Layer Generation**
- [ ] Create `data/MyBibleDdl.xml` with all 11 table schemas
- [ ] Create `data/MyBibleMake.xml` component inventory
- [ ] Run JAC generators to create JEO and CRUD classes
- [ ] Verify generated `.new` files compile successfully

**Day 5: Utility Classes**
- [ ] Implement `util/HashUtil.java` (password hashing)
- [ ] Implement `util/JWTUtil.java` (token management)
- [ ] Implement `util/JsonUtil.java` (JSON helpers)
- [ ] Implement `util/RequestContext.java` (auth extraction)

#### Week 2: Bible Data & Basic Server

**Day 1-2: Bible Data Loading**
- [ ] Implement `util/BibleLoader.java` to parse JSON files
- [ ] Implement `util/PassageParser.java` for reference parsing
- [ ] Create in-memory cache for Bible data
- [ ] Test loading all 10 translations

**Day 3-4: Server Bootstrap**
- [ ] Create `server/MyBibleRouter.script` skeleton
- [ ] Implement Jetty server initialization
- [ ] Add CORS filter configuration
- [ ] Add request logging filter
- [ ] Implement health check endpoint (`GET /health`)

**Day 5: Basic Endpoints**
- [ ] Implement `GET /api/translations` - list translations
- [ ] Implement `GET /api/books` - list books
- [ ] Implement `GET /api/passages/{ref}` - get single passage
- [ ] Test end-to-end passage retrieval

---

### Phase 2: Core Bible Features (Week 3-4)

#### Week 3: Bible API Completion

**Day 1-2: Passage Navigation**
- [ ] Implement `GET /api/chapters/{book}/{chapter}` - full chapter
- [ ] Implement passage range support (e.g., `John.3.16-21`)
- [ ] Implement `GET /api/passages/{ref}/parallel` - multiple translations
- [ ] Add previous/next chapter navigation

**Day 3-4: Search Implementation**
- [ ] Implement `GET /api/search` - full-text search
- [ ] Add translation filter parameter
- [ ] Add testament filter (OT/NT)
- [ ] Add book filter
- [ ] Implement result pagination

**Day 5: Performance Optimization**
- [ ] Implement Bible data caching strategy
- [ ] Add search result caching
- [ ] Load testing with 100 concurrent users
- [ ] Optimize slow queries

#### Week 4: Authentication System

**Day 1-2: User Registration**
- [ ] Implement `POST /auth/register` endpoint
- [ ] Email format validation
- [ ] Password strength requirements
- [ ] Duplicate email prevention
- [ ] Create AUTH_USERS record

**Day 3-4: Login & JWT**
- [ ] Implement `POST /auth/login` endpoint
- [ ] Password verification
- [ ] JWT token generation
- [ ] Token refresh mechanism
- [ ] Implement `POST /auth/logout`

**Day 5: Protected Routes**
- [ ] Add JWT validation middleware
- [ ] Implement `RequestContext` for all endpoints
- [ ] Test authenticated vs guest access
- [ ] Add rate limiting on auth endpoints

---

### Phase 3: User Features (Week 5-6)

#### Week 5: Notes System

**Day 1-2: Notes CRUD**
- [ ] Implement `POST /api/notes` - create note
- [ ] Implement `GET /api/notes` - list user notes
- [ ] Implement `GET /api/notes/{id}` - get single note
- [ ] Implement `PUT /api/notes/{id}` - update note
- [ ] Implement `DELETE /api/notes/{id}` - delete note

**Day 3-4: Notes Features**
- [ ] Add passage reference linking
- [ ] Implement note search within user's notes
- [ ] Add created/updated timestamps
- [ ] Implement soft delete pattern

**Day 5: Tags System**
- [ ] Implement `POST /api/tags` - create tag
- [ ] Implement `GET /api/tags` - list user tags
- [ ] Implement tag-to-note associations
- [ ] Implement filter notes by tag

#### Week 6: Bookmarks & Highlights

**Day 1-2: Bookmarks**
- [ ] Implement `POST /api/bookmarks` - create bookmark
- [ ] Implement `GET /api/bookmarks` - list bookmarks
- [ ] Implement `DELETE /api/bookmarks/{id}` - remove bookmark
- [ ] Add custom label support
- [ ] Implement sort options

**Day 3-4: Highlights**
- [ ] Implement `POST /api/highlights` - create highlight
- [ ] Implement `GET /api/highlights` - list highlights
- [ ] Implement `DELETE /api/highlights/{id}` - remove
- [ ] Add color support (yellow, green, blue, pink)
- [ ] Show highlights when viewing passages

**Day 5: Integration**
- [ ] User dashboard showing all personal content
- [ ] Activity ledger logging
- [ ] Data export capability (JSON)

---

### Phase 4: Reading Plans (Week 7)

**Day 1-2: Plan Definitions**
- [ ] Create "Bible in a Year" plan (365 days)
- [ ] Create "Gospels in 30 Days" plan
- [ ] Create "Psalms in 30 Days" plan
- [ ] Create "Proverbs in 31 Days" plan
- [ ] Load plans into database

**Day 3-4: Plan APIs**
- [ ] Implement `GET /api/plans` - list available plans
- [ ] Implement `GET /api/plans/{id}` - plan details
- [ ] Implement `POST /api/plans/{id}/start` - begin plan
- [ ] Implement `GET /api/plans/{id}/progress` - user progress
- [ ] Implement `POST /api/plans/{id}/complete-day` - mark done

**Day 5: Plan UX**
- [ ] Today's reading display
- [ ] Progress percentage calculation
- [ ] Streak tracking
- [ ] Plan completion celebration

---

### Phase 5: Web Client (Week 8-9)

#### Week 8: Basic UI

**Day 1-2: Layout & Navigation**
- [ ] Create responsive HTML layout
- [ ] Implement header with navigation
- [ ] Create book/chapter selector
- [ ] Implement passage reference input

**Day 3-4: Bible Reading View**
- [ ] Display passage text
- [ ] Translation selector dropdown
- [ ] Previous/next chapter navigation
- [ ] Verse number display

**Day 5: Search Interface**
- [ ] Search input with filters
- [ ] Search results display
- [ ] Navigate from result to passage

#### Week 9: User Features UI

**Day 1-2: Authentication UI**
- [ ] Login form
- [ ] Registration form
- [ ] Logout button
- [ ] User menu

**Day 3-4: Personal Content UI**
- [ ] Notes viewer/editor
- [ ] Bookmarks list
- [ ] Highlights display
- [ ] Reading plan progress

**Day 5: Polish**
- [ ] Mobile responsiveness
- [ ] Loading states
- [ ] Error handling
- [ ] Empty states

---

### Phase 6: Deployment (Week 10)

**Day 1-2: Containerization**
- [ ] Create `docker/Dockerfile`
- [ ] Create `docker/docker-compose.yml`
- [ ] Test local Docker deployment
- [ ] Verify all functionality in container

**Day 3-4: Google Cloud Setup**
- [ ] Create GCP project
- [ ] Set up Cloud SQL (PostgreSQL)
- [ ] Configure Cloud Run service
- [ ] Set up environment variables

**Day 5: Production Deployment**
- [ ] Deploy to Cloud Run
- [ ] Configure custom domain (optional)
- [ ] Set up monitoring and alerting
- [ ] Load testing in production
- [ ] Documentation finalization

---

## Part 5: Success Metrics

### Launch Criteria (MVP)

| Requirement | Metric | Target |
|-------------|--------|--------|
| Bible Reading | Passages loadable | 100% of 31,102 verses |
| Translations | Available | 10 translations |
| Search | Functional | Results in < 2 seconds |
| Registration | Working | Users can register |
| Login | Working | JWT auth functional |
| Notes | CRUD complete | Create, read, update, delete |
| Bookmarks | Working | Add and remove bookmarks |
| Performance | API response | < 500ms 95th percentile |
| Availability | Uptime | 99% in first month |

### Post-Launch Goals (3 months)

| Feature | Target |
|---------|--------|
| Active Users | 100 monthly active |
| Notes Created | 500 total |
| Search Queries | 1,000/month |
| Mobile Usage | 40% of traffic |
| User Retention | 30% monthly |

---

## Part 6: Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| Bible JSON parsing performance | Medium | High | Cache in memory at startup |
| Cloud SQL costs | Low | Medium | Start with smallest tier |
| JWT security issues | Low | High | Use established library |
| Search performance | Medium | Medium | Index critical fields |
| User data loss | Low | Critical | Regular backups |
| Scope creep | High | Medium | Strict MVP focus |

---

## Part 7: Future Enhancements (Backlog)

### Version 2.0 Features
- Cross-reference system
- Audio Bible integration
- Offline PWA support
- Social sharing
- Study group collaboration
- Greek/Hebrew word lookup
- Concordance integration
- Daily verse notifications
- Export notes to PDF
- Import from other Bible apps

### Version 3.0 Features
- AI-powered study suggestions
- Voice navigation
- Multiple language translations
- Annotation sharing
- Community discussions
- Pastor notes integration
- Sermon linking

---

## Appendix A: API Reference Summary

### Public Endpoints (No Auth Required)
```
GET  /health                           # Health check
GET  /api/translations                 # List translations
GET  /api/books?t={translation}        # List books
GET  /api/passages/{ref}?t={trans}     # Get passage
GET  /api/chapters/{book}/{chapter}    # Get chapter
GET  /api/search?q={query}&t={trans}   # Search
```

### Authentication Endpoints
```
POST /auth/register                    # Register user
POST /auth/login                       # Login
POST /auth/logout                      # Logout
POST /auth/forgot-password             # Password reset
GET  /auth/verify-email?token={token}  # Email verification
```

### Protected Endpoints (Auth Required)
```
# Notes
GET    /api/notes                      # List user notes
POST   /api/notes                      # Create note
GET    /api/notes/{id}                 # Get note
PUT    /api/notes/{id}                 # Update note
DELETE /api/notes/{id}                 # Delete note

# Bookmarks
GET    /api/bookmarks                  # List bookmarks
POST   /api/bookmarks                  # Create bookmark
DELETE /api/bookmarks/{id}             # Delete bookmark

# Highlights
GET    /api/highlights                 # List highlights
POST   /api/highlights                 # Create highlight
DELETE /api/highlights/{id}            # Delete highlight

# Reading Plans
GET    /api/plans                      # List available plans
GET    /api/plans/{id}                 # Plan details
POST   /api/plans/{id}/start           # Start plan
GET    /api/plans/{id}/progress        # Get progress
POST   /api/plans/{id}/complete-day    # Mark day complete

# Tags
GET    /api/tags                       # List user tags
POST   /api/tags                       # Create tag
DELETE /api/tags/{id}                  # Delete tag
```

---

## Appendix B: Passage Reference Format

```
Format: {book}.{chapter}.{verse}[-{end_verse}]

Examples:
  John.3.16           # Single verse
  John.3.16-21        # Verse range
  Psalms.23.1-6       # Full psalm
  1 Corinthians.13.4  # Book with number prefix
  Genesis.1           # Entire chapter
```

---

**Document Version:** 1.0
**Created:** 2025-12-10
**Author:** Claude Code
**Project:** MyBible Application
**Framework:** JAC (Java Architects Companion)
