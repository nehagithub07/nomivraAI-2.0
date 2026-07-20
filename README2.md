# Nomvira AI

> **Plan intelligently. Travel adaptively.**

Nomvira AI is an adaptive travel-planning companion that creates personalized, budget-aware, route-efficient, and weather-aware itineraries using verified real-world data. It helps travelers discover places, compare accommodation and food options, modify plans conversationally, track spending, and rebuild a trip when conditions change.

The name **Nomvira** combines:

- **Nomad** — freedom, exploration, and movement.
- **Intelligence** — data-driven decisions and constraint-aware planning.
- **Aura / Vibe** — recommendations that reflect the traveler’s mood and preferred travel style.
- **AI** — natural-language interaction, personalization, explanation, and adaptive planning.

---

## Project Status

Nomvira AI is currently in the **architecture and product-design stage**.

The first release will be built as a **production-quality modular monolith**. The goal is not to add every possible travel feature immediately. The goal is to complete one reliable end-to-end experience:

```text
Create a trip
    ↓
Collect real place, route, weather, hotel, and restaurant data
    ↓
Build a feasible itinerary
    ↓
Explain and personalize the itinerary with AI
    ↓
Allow conversational modifications
    ↓
Create and compare itinerary versions
    ↓
Track the budget and generate a final trip report
```

---

## Table of Contents

1. [Product Vision](#product-vision)
2. [Problem Statement](#problem-statement)
3. [Core Product Principles](#core-product-principles)
4. [Primary Differentiator](#primary-differentiator)
5. [Feature Scope](#feature-scope)
6. [User Journey](#user-journey)
7. [System Architecture](#system-architecture)
8. [Core Planning Pipeline](#core-planning-pipeline)
9. [Technology Stack](#technology-stack)
10. [Technology Decisions](#technology-decisions)
11. [Repository Structure](#repository-structure)
12. [Backend Architecture](#backend-architecture)
13. [Frontend Architecture](#frontend-architecture)
14. [Domain Model](#domain-model)
15. [Database Design](#database-design)
16. [AI Architecture](#ai-architecture)
17. [Itinerary Planning Engine](#itinerary-planning-engine)
18. [Hotel Recommendation Engine](#hotel-recommendation-engine)
19. [Restaurant Recommendation Engine](#restaurant-recommendation-engine)
20. [Conversational Trip Modification](#conversational-trip-modification)
21. [Adaptive Replanning Engine](#adaptive-replanning-engine)
22. [Smart Budget Engine](#smart-budget-engine)
23. [Live Companion Mode](#live-companion-mode)
24. [Trip Report Generator](#trip-report-generator)
25. [External Provider Integrations](#external-provider-integrations)
26. [API Design](#api-design)
27. [Authentication and Authorization](#authentication-and-authorization)
28. [Background Jobs and Realtime Updates](#background-jobs-and-realtime-updates)
29. [Caching and Cost Control](#caching-and-cost-control)
30. [Reliability and Failure Handling](#reliability-and-failure-handling)
31. [Security and Privacy](#security-and-privacy)
32. [Observability](#observability)
33. [Testing Strategy](#testing-strategy)
34. [Local Development](#local-development)
35. [Environment Variables](#environment-variables)
36. [Deployment Architecture](#deployment-architecture)
37. [Development Roadmap](#development-roadmap)
38. [MVP Acceptance Criteria](#mvp-acceptance-criteria)
39. [Known Constraints](#known-constraints)
40. [Future Features](#future-features)
41. [Engineering Rules](#engineering-rules)
42. [Official Technical References](#official-technical-references)

---

# Product Vision

Nomvira AI should behave like an intelligent travel companion rather than a simple itinerary text generator.

A normal itinerary generator may return a list of attractive places. Nomvira should answer a harder question:

> What is the best realistic plan for this traveler, on these dates, within this budget, considering distance, opening hours, weather, pace, preferences, and changing conditions?

The finished product should support the complete trip lifecycle:

```text
Inspiration → Planning → Selection → Booking handoff → Live assistance
→ Adaptive replanning → Expense tracking → Trip report → Future personalization
```

Nomvira is not intended to replace official booking, emergency, immigration, medical, or safety services. It should present verified provider data, clearly identify estimates, and send the traveler to authoritative sources when necessary.

---

# Problem Statement

Travel planning is fragmented across multiple systems:

- Search engines provide general information.
- Maps provide places and routes.
- Booking platforms provide accommodation.
- Weather applications provide forecasts.
- Review platforms provide ratings.
- Notes and spreadsheets are used for manual budgeting.
- Chatbots often generate attractive but unverified plans.

This fragmentation creates several problems:

1. Plans are not automatically checked against opening hours.
2. Activities may be geographically inefficient.
3. Hotel recommendations may ignore the itinerary location.
4. Restaurant recommendations may not fit the meal time or dietary needs.
5. Generated costs may be inaccurate or outdated.
6. Weather changes can invalidate the day’s plan.
7. Users must manually rebuild itineraries after small changes.
8. AI systems may hallucinate places, prices, routes, or availability.

Nomvira solves this by separating facts, optimization, and language generation.

---

# Core Product Principles

## 1. Real data before AI narration

External providers supply facts. Backend services validate and calculate. The LLM personalizes and explains.

```text
External APIs → Normalization → Validation → Filtering → Ranking
→ Scheduling → Budget calculation → LLM explanation
```

The LLM must not be the authoritative source for:

- Current weather
- Hotel availability
- Hotel prices
- Restaurant opening status
- Route duration
- Distance
- Exchange rates
- Exact budget totals
- Booking conditions

## 2. Hard constraints before soft preferences

Hard constraints cannot be violated:

- Trip dates
- Maximum budget
- Opening hours
- Required accessibility
- Travel-document restrictions supplied by an authoritative source
- Traveller count
- Check-in/check-out dates
- Maximum acceptable travel time

Soft preferences should influence ranking but may be relaxed:

- Preferred cuisine
- Mood
- Premium versus budget style
- Preferred activity category
- Preferred pace
- Indoor versus outdoor preference

## 3. Explain every important recommendation

A recommendation should include:

- Why it was selected
- Which preferences it matches
- Estimated cost
- Travel-time impact
- Data source
- Retrieval timestamp
- Important uncertainty

## 4. Preserve user control

Adaptive changes should normally be proposed, not silently activated.

```text
Suggested change
Reason
Affected activities
Time impact
Budget impact
Accept / Reject
```

## 5. Version all meaningful itinerary changes

The system must retain prior itinerary versions so the user can compare, restore, accept, or reject changes.

## 6. Build a modular monolith first

Nomvira will begin as one backend deployment with clean internal modules. Microservices will only be introduced when scale, ownership, or independent deployment requirements justify them.

---

# Primary Differentiator

Nomvira’s main differentiator is not basic hotel sorting.

The primary differentiator is:

> **A constraint-aware adaptive itinerary engine that continuously balances budget, route efficiency, opening hours, weather, user preferences, pace, and live trip context.**

Example:

```text
Rain is expected between 2:00 PM and 5:00 PM.

Nomvira proposes:
- Move the outdoor market from 3:00 PM today to 10:00 AM tomorrow.
- Move the museum from tomorrow afternoon to today at 2:30 PM.
- Keep the dinner reservation unchanged.

Impact:
- Additional cost: $0
- Additional travel time: 8 minutes
- Outdoor exposure during rain: reduced by approximately 2.5 hours
```

---

# Feature Scope

## MVP — Must be completed first

1. Email and OAuth authentication
2. User profile and long-term travel preferences
3. Trip creation
4. Destination geocoding
5. Trip dates, travellers, budget, interests, pace, and style
6. Place discovery using external APIs
7. Weather-aware planning
8. Route-aware day scheduling
9. Structured day-wise itinerary
10. Hotel recommendations
11. Restaurant recommendations
12. Conversational itinerary modification
13. Itinerary version history
14. Budget allocation and estimated total
15. Shareable read-only trip page
16. PDF trip export
17. Basic notifications for completed itinerary generation
18. Logging, testing, retries, and error handling

## Phase 2

1. Actual expense tracking
2. Automatic weather-change proposals
3. Packing-list generation
4. Live companion mode
5. Current-location suggestions
6. Trip reminders
7. Offline itinerary access
8. Saved places and wish lists
9. Better geographic optimization

## Phase 3

1. Group planning
2. Multi-user preference balancing
3. Collaborative editing
4. Voice interaction
5. Curated travel RAG
6. Price monitoring
7. Crowd forecasting using real datasets
8. Predictive destination insights
9. Native mobile application

---

# User Journey

## 1. Create trip

The user provides:

- Destination
- Start date
- End date
- Number of adults
- Number of children
- Home currency
- Total budget
- Accommodation budget preference
- Interests
- Dietary requirements
- Accessibility requirements
- Preferred travel style
- Preferred pace
- Preferred transport modes
- Required or avoided activities

## 2. Validate trip input

The backend validates:

- Start date is not after end date
- Trip duration is within supported limits
- Budget is positive
- Currency is valid
- Destination can be geocoded
- Traveller count is valid
- Required fields are present

## 3. Collect real-world candidates

The backend retrieves:

- Destination coordinates and timezone
- Candidate attractions
- Candidate hotels
- Candidate restaurants
- Forecast data
- Route durations and distances
- Optional exchange rate

## 4. Normalize provider responses

Every provider must map its response to Nomvira domain models.

## 5. Apply constraints

Examples:

- Remove closed places
- Remove inaccessible places when accessibility is mandatory
- Remove activities outside the budget
- Remove restaurants that do not satisfy dietary requirements
- Remove hotels outside acceptable distance or rating

## 6. Rank candidates

Candidates receive deterministic scores based on user fit and confidence.

## 7. Build itinerary

The scheduling engine groups nearby activities, respects opening windows, reserves meal periods, includes travel time, and adds safety buffers.

## 8. Generate AI explanation

The LLM receives only validated candidates and calculated context. It returns schema-constrained itinerary descriptions, recommendation reasons, and user-facing summaries.

## 9. Validate and save

The backend validates the model response using Pydantic, calculates totals independently, creates an itinerary version, and returns the result.

## 10. Modify and adapt

The user can modify the itinerary through chat. The system converts the request into a structured command and creates a new version after validation.

---

# System Architecture

## High-level architecture

```mermaid
flowchart LR
    U[User] --> WEB[React Web Application]
    WEB --> AUTH[Supabase Auth]
    WEB --> API[FastAPI API]

    API --> ORCH[Trip Planning Orchestrator]
    API --> CHAT[Chat Service]
    API --> BUDGET[Budget Service]
    API --> REPORT[Report Service]

    ORCH --> PLACE[Place Provider Adapter]
    ORCH --> HOTEL[Hotel Provider Adapter]
    ORCH --> FOOD[Restaurant Provider Adapter]
    ORCH --> WEATHER[Weather Provider Adapter]
    ORCH --> ROUTE[Route Provider Adapter]
    ORCH --> RANK[Ranking Engine]
    ORCH --> PLAN[Scheduling Engine]
    ORCH --> AI[AI Provider Adapter]

    API --> DB[(Supabase PostgreSQL)]
    API --> CACHE[(Redis)]
    API --> QUEUE[Celery Queue]
    QUEUE --> WORKER[Background Workers]
    WORKER --> DB
    WORKER --> AI
    WORKER --> PLACE
    WORKER --> HOTEL
    WORKER --> WEATHER
    DB --> RT[Supabase Realtime]
    RT --> WEB
```

## Architectural style

- **Modular monolith** for business logic
- **REST API** between frontend and backend
- **Provider adapters** for external systems
- **Background workers** for long-running generation and export jobs
- **Domain events** for adaptive changes
- **PostgreSQL as source of truth**
- **Redis for short-lived cache, locks, and job transport**
- **Supabase Realtime for frontend progress updates**

---

# Core Planning Pipeline

The correct order is critical.

```mermaid
flowchart TD
    A[Trip Request] --> B[Input Validation]
    B --> C[Destination Geocoding and Timezone]
    C --> D[Fetch Places, Hotels, Restaurants, Weather and Routes]
    D --> E[Normalize Provider Data]
    E --> F[Deduplicate Candidates]
    F --> G[Apply Hard Constraints]
    G --> H[Score and Rank Candidates]
    H --> I[Build Feasible Daily Schedule]
    I --> J[Calculate Budget and Travel Time]
    J --> K[Send Verified Context to LLM]
    K --> L[Validate Structured Output]
    L --> M[Recalculate Trusted Totals]
    M --> N[Create Itinerary Version]
    N --> O[Return Timeline and Explanation]
```

The LLM is intentionally near the end of the pipeline.

---

# Technology Stack

## Final recommended stack

| Layer | Technology | Decision |
|---|---|---|
| Frontend | React + TypeScript + Vite | Keep |
| Styling | Tailwind CSS | Keep |
| Routing | React Router | Add |
| Server state | TanStack Query | Add |
| Client UI state | Zustand or Context API | Prefer Zustand for shared UI state |
| Forms | React Hook Form + Zod | Add |
| Maps | Google Maps JavaScript API | Choose one map provider |
| Backend | Python + FastAPI | Keep |
| ASGI server | Uvicorn locally; production process manager/container platform | Keep |
| Validation | Pydantic | Add explicitly |
| ORM | SQLAlchemy 2.x stable line | Add |
| Migrations | Alembic | Add |
| HTTP client | HTTPX | Add |
| Database | Supabase PostgreSQL | Keep |
| Geospatial | PostGIS | Add |
| Vector search | Supabase pgvector, later | Replace separate vector DB initially |
| Auth | Supabase Auth + OAuth + JWT validation | Keep, but do not build custom auth |
| Realtime | Supabase Realtime | Add |
| Queue | Celery | Add |
| Cache / broker | Redis | Add |
| Primary AI | Gemini | Keep |
| Secondary AI | Mistral | Keep as fallback or low-cost model |
| AI orchestration | Direct provider SDK first | Preferred |
| LangChain / LangGraph | Optional later | Do not require for MVP |
| Testing | Pytest, Vitest, React Testing Library, Playwright | Add |
| API mocking | Mock provider adapters / WireMock-style fixtures | Add |
| CI/CD | GitHub Actions | Add |
| Containers | Docker + Docker Compose | Add |
| Monitoring | Structured logs + Sentry/OpenTelemetry-compatible tracing | Add |
| Export storage | Supabase Storage | Add |

---

# Technology Decisions

## React is correct

React is appropriate for:

- Interactive itinerary timelines
- Map-based exploration
- Conversational UI
- Realtime status updates
- Dynamic budget dashboards
- Reusable recommendation cards

Use **TypeScript**, not plain JavaScript, because the frontend will handle complex structured entities such as itinerary items, hotel recommendations, provider metadata, and job states.

## Use TanStack Query for server state

Trip, hotel, itinerary, chat, and job data are server state. TanStack Query should manage:

- Fetching
- Caching
- Refetching
- Mutations
- Loading states
- Error states
- Query invalidation

Do not duplicate server responses into Redux unless there is a proven requirement.

## Use Zustand or Context for UI state

Use it for:

- Current map panel
- Selected itinerary item
- Open modal
- Draft filters
- Local wizard progress

Use Redux only if state transitions become complex enough to justify it.

## Use Google Maps rather than both Google Maps and Mapbox

For the first product, use one map ecosystem. Google Maps is the most natural choice because the project also uses Google Places and Google Routes.

A provider abstraction may be added later, but supporting two map providers in the MVP creates unnecessary complexity.

## FastAPI is correct

FastAPI is a strong fit because Nomvira requires:

- Async calls to multiple providers
- Pydantic validation
- Automatic OpenAPI documentation
- Python AI ecosystem access
- Clear dependency injection
- High development speed

## Supabase is correct

Supabase gives the project:

- Managed PostgreSQL
- Authentication
- OAuth
- Row Level Security
- Realtime events
- Storage
- Database extensions

Use Supabase PostgreSQL as the system of record. Do not treat Supabase as only an authentication service.

## Do not use a separate vector database initially

Use `pgvector` inside Supabase when RAG is introduced. A separate vector database should only be added after measuring a real scale or retrieval requirement that PostgreSQL cannot satisfy.

## Gemini and Mistral are reasonable

Recommended model responsibilities:

```text
Gemini:
- Complex itinerary explanation
- Structured itinerary generation from verified context
- Conversational modification reasoning
- Multimodal features later

Mistral:
- Intent classification
- Lower-cost summaries
- Optional fallback
- Lightweight structured tasks
```

Model names must be configured through environment variables, not hardcoded.

## LangChain should be optional

Start with:

- Official provider SDKs
- Pydantic schemas
- Prompt templates
- Tool definitions
- A custom orchestration service

Add LangChain or LangGraph only when the system requires complex branching, persistent agent state, multi-agent handoffs, or advanced tracing.

## Redis and Celery are required for the production version

A complete trip may require multiple network calls and AI operations. It should not keep an HTTP request open for a long period.

Use:

- Redis as Celery broker and short-lived cache
- Celery workers for itinerary generation, export, weather checks, and report generation
- Celery Beat or a scheduler for periodic checks

FastAPI `BackgroundTasks` may still be used for very small, non-critical operations, but not as the durable execution system for important trip generation.

---

# Repository Structure

A monorepo is recommended.

```text
nomvira-ai/
├── apps/
│   ├── web/
│   │   ├── src/
│   │   │   ├── app/
│   │   │   ├── components/
│   │   │   ├── features/
│   │   │   ├── hooks/
│   │   │   ├── lib/
│   │   │   ├── routes/
│   │   │   ├── services/
│   │   │   ├── stores/
│   │   │   ├── styles/
│   │   │   └── types/
│   │   ├── public/
│   │   ├── tests/
│   │   └── package.json
│   │
│   └── api/
│       ├── app/
│       │   ├── api/
│       │   │   ├── dependencies/
│       │   │   └── v1/
│       │   ├── core/
│       │   ├── domain/
│       │   │   ├── entities/
│       │   │   ├── enums/
│       │   │   ├── events/
│       │   │   └── value_objects/
│       │   ├── schemas/
│       │   ├── services/
│       │   ├── repositories/
│       │   ├── providers/
│       │   │   ├── ai/
│       │   │   ├── places/
│       │   │   ├── hotels/
│       │   │   ├── restaurants/
│       │   │   ├── weather/
│       │   │   ├── routes/
│       │   │   └── currency/
│       │   ├── strategies/
│       │   ├── ranking/
│       │   ├── planning/
│       │   ├── workers/
│       │   ├── database/
│       │   │   ├── models/
│       │   │   ├── migrations/
│       │   │   └── session.py
│       │   ├── observability/
│       │   └── main.py
│       ├── tests/
│       │   ├── unit/
│       │   ├── integration/
│       │   ├── contract/
│       │   └── golden/
│       ├── alembic.ini
│       └── pyproject.toml
│
├── packages/
│   ├── api-client/
│   └── design-tokens/
├── infra/
│   ├── docker/
│   ├── github-actions/
│   └── monitoring/
├── supabase/
│   ├── migrations/
│   ├── seed.sql
│   └── config.toml
├── docs/
│   ├── architecture/
│   ├── adr/
│   ├── api/
│   └── product/
├── scripts/
├── .env.example
├── docker-compose.yml
├── CONTRIBUTING.md
└── README.md
```

Use OpenAPI generation to create frontend request and response types where practical.

---

# Backend Architecture

## Request flow

```text
API Router
    ↓
Application Service / Orchestrator
    ↓
Domain Rules
    ↓
Repository and Provider Interfaces
    ↓
Database / External APIs / AI
```

## Avoid unnecessary controller duplication

FastAPI route modules already function as HTTP controllers. A separate controller class is not required unless it adds real value.

Keep route handlers thin:

```python
@router.post("/trips/{trip_id}/generate", status_code=202)
async def generate_trip(
    trip_id: UUID,
    current_user: CurrentUser,
    service: TripGenerationServiceDep,
) -> JobAcceptedResponse:
    return await service.enqueue_generation(
        trip_id=trip_id,
        user_id=current_user.id,
    )
```

## Service responsibilities

### TripService

- Create trip
- Validate ownership
- Update trip metadata
- Archive or delete trip
- Fetch trip summaries

### TripPlanningOrchestrator

- Load trip constraints
- Fetch provider data
- Normalize and deduplicate candidates
- Apply hard constraints
- Rank candidates
- Build a schedule
- Request AI explanation
- Validate output
- Save itinerary version

### ChatService

- Load trip context
- Load recent conversation context
- Detect intent
- Create a structured command
- Execute allowed tools
- Save user and assistant messages
- Return structured and conversational responses

### ReplanService

- Receive a domain event
- Determine whether the itinerary is affected
- Search alternatives
- Calculate impact
- Create a proposed itinerary version

### BudgetService

- Allocate budget
- Calculate estimated costs
- Track actual expenses
- Rebalance categories
- Convert currencies using stored rates

### ReportService

- Compile itinerary
- Compile selected accommodation and restaurants
- Compare planned versus actual spend
- Generate summary data
- Produce export job

---

# Frontend Architecture

Use feature-based organization.

```text
features/
├── auth/
├── trip-builder/
├── trips/
├── itinerary/
├── hotels/
├── restaurants/
├── map/
├── chat/
├── budget/
├── reports/
└── settings/
```

## Main screens

1. Landing page
2. Authentication
3. Dashboard
4. Trip creation wizard
5. Generation progress screen
6. Itinerary timeline
7. Map explorer
8. Hotel comparison
9. Restaurant discovery
10. Chat companion
11. Budget dashboard
12. Itinerary version comparison
13. Live companion screen
14. Trip report
15. Public shared-trip page
16. Profile and preferences

## Important reusable components

- `TripCard`
- `ItineraryDay`
- `ItineraryItemCard`
- `RecommendationCard`
- `HotelComparisonTable`
- `RestaurantCard`
- `BudgetProgress`
- `MapMarkerCluster`
- `ReplanProposal`
- `VersionDiffViewer`
- `GenerationProgress`
- `ProviderFreshnessBadge`
- `ConfidenceIndicator`

## UI requirements

- Mobile-first responsive design
- Keyboard accessibility
- Screen-reader labels
- High-contrast support
- Loading skeletons
- Empty states
- Partial-result states
- Clear error recovery actions
- Map-independent list views for accessibility

---

# Domain Model

## Trip states

```text
DRAFT
READY_TO_GENERATE
GENERATING
READY
ACTIVE
COMPLETED
ARCHIVED
FAILED
```

## Itinerary version states

```text
DRAFT
PROPOSED
ACTIVE
REJECTED
SUPERSEDED
```

## Generation job states

```text
QUEUED
RUNNING
PARTIAL
SUCCEEDED
FAILED
CANCELLED
```

## Itinerary item types

```text
ACTIVITY
MEAL
TRANSPORT
CHECK_IN
CHECK_OUT
FREE_TIME
REST
CUSTOM
```

## Recommendation categories

```text
BEST_VALUE
LOWEST_TOTAL_COST
BEST_LOCATION
PREMIUM_PICK
PERSONALIZED_PICK
WEATHER_SAFE
LOCAL_FAVORITE
```

## Constraint types

```text
HARD
SOFT
```

## Domain events

```text
trip.created
trip.generation.requested
trip.generation.completed
trip.generation.failed
itinerary.version.created
itinerary.version.activated
weather.forecast.changed
weather.alert.received
user.location.changed
user.mood.changed
user.budget.changed
activity.completed
activity.skipped
hotel.selected
restaurant.selected
replan.requested
replan.proposed
replan.accepted
replan.rejected
```

---

# Database Design

## Database principles

1. Use normalized tables for important queryable entities.
2. Use JSONB for snapshots, provider payload excerpts, flexible preferences, and model metadata.
3. Store money as `numeric`, never floating point.
4. Store timestamps as `timestamptz`.
5. Store currency as ISO-style three-character codes.
6. Store the destination IANA timezone.
7. Version itineraries instead of overwriting the only copy.
8. Enable RLS on all user-owned public tables.
9. Use `on delete cascade` where child records have no meaning without the parent.
10. Do not trust a `user_id` supplied by the browser.

## Main tables

```text
profiles
trips
trip_members
trip_preferences
itinerary_versions
itinerary_days
itinerary_items
external_places
recommendations
trip_selections
expenses
chat_sessions
chat_messages
context_events
replan_events
generation_jobs
provider_cache
exports
```

## Profiles

Application profile data should be stored separately from Supabase `auth.users`.

```sql
create table public.profiles (
    id uuid primary key references auth.users(id) on delete cascade,
    full_name text,
    date_of_birth date,
    home_currency char(3) not null default 'USD',
    locale text not null default 'en',
    default_preferences jsonb not null default '{}'::jsonb,
    created_at timestamptz not null default now(),
    updated_at timestamptz not null default now()
);
```

Do not store a separate login timestamp unless the application has a specific analytics requirement. Supabase Auth already manages authentication-related metadata.

## Trips

```sql
create table public.trips (
    id uuid primary key default gen_random_uuid(),
    owner_id uuid not null references public.profiles(id) on delete cascade,
    title text,
    destination_name text not null,
    destination_place_id text,
    destination_latitude numeric(9, 6),
    destination_longitude numeric(9, 6),
    destination_timezone text not null,
    start_date date not null,
    end_date date not null,
    adults smallint not null default 1 check (adults > 0),
    children smallint not null default 0 check (children >= 0),
    budget_amount numeric(12, 2) not null check (budget_amount > 0),
    currency char(3) not null,
    status text not null default 'DRAFT',
    active_itinerary_version_id uuid,
    created_at timestamptz not null default now(),
    updated_at timestamptz not null default now(),
    constraint valid_trip_dates check (end_date >= start_date)
);
```

## Trip preferences

```sql
create table public.trip_preferences (
    trip_id uuid primary key references public.trips(id) on delete cascade,
    interests text[] not null default '{}',
    travel_style text not null default 'BALANCED',
    pace text not null default 'MODERATE',
    mood text,
    dietary_requirements text[] not null default '{}',
    accessibility_requirements text[] not null default '{}',
    preferred_transport_modes text[] not null default '{}',
    required_activities text[] not null default '{}',
    avoided_activities text[] not null default '{}',
    hotel_preferences jsonb not null default '{}'::jsonb,
    restaurant_preferences jsonb not null default '{}'::jsonb,
    created_at timestamptz not null default now(),
    updated_at timestamptz not null default now()
);
```

## Itinerary versions

```sql
create table public.itinerary_versions (
    id uuid primary key default gen_random_uuid(),
    trip_id uuid not null references public.trips(id) on delete cascade,
    version_number integer not null,
    status text not null default 'DRAFT',
    reason text,
    source text not null default 'INITIAL_GENERATION',
    snapshot jsonb not null,
    estimated_total numeric(12, 2),
    currency char(3) not null,
    model_provider text,
    model_name text,
    prompt_version text,
    generated_at timestamptz not null default now(),
    activated_at timestamptz,
    unique (trip_id, version_number)
);
```

## Itinerary days

```sql
create table public.itinerary_days (
    id uuid primary key default gen_random_uuid(),
    itinerary_version_id uuid not null references public.itinerary_versions(id) on delete cascade,
    day_number integer not null,
    local_date date not null,
    title text,
    summary text,
    estimated_cost numeric(12, 2) not null default 0,
    unique (itinerary_version_id, day_number)
);
```

## Itinerary items

```sql
create table public.itinerary_items (
    id uuid primary key default gen_random_uuid(),
    itinerary_day_id uuid not null references public.itinerary_days(id) on delete cascade,
    external_place_id uuid,
    item_type text not null,
    title text not null,
    description text,
    local_start_time time,
    local_end_time time,
    duration_minutes integer,
    estimated_cost numeric(12, 2) not null default 0,
    currency char(3) not null,
    latitude numeric(9, 6),
    longitude numeric(9, 6),
    status text not null default 'PLANNED',
    sequence_number integer not null,
    metadata jsonb not null default '{}'::jsonb,
    unique (itinerary_day_id, sequence_number)
);
```

## External places

This table stores normalized provider references. Provider-specific retention and caching rules must be respected.

```sql
create table public.external_places (
    id uuid primary key default gen_random_uuid(),
    provider text not null,
    provider_place_id text not null,
    place_type text not null,
    name text not null,
    formatted_address text,
    latitude numeric(9, 6),
    longitude numeric(9, 6),
    rating numeric(3, 2),
    review_count integer,
    price_level text,
    opening_hours jsonb,
    provider_url text,
    source_retrieved_at timestamptz not null,
    expires_at timestamptz,
    normalized_payload jsonb not null default '{}'::jsonb,
    unique (provider, provider_place_id)
);
```

## Recommendations

```sql
create table public.recommendations (
    id uuid primary key default gen_random_uuid(),
    trip_id uuid not null references public.trips(id) on delete cascade,
    external_place_id uuid references public.external_places(id),
    recommendation_type text not null,
    category text not null,
    score numeric(6, 4) not null,
    score_components jsonb not null,
    explanation text,
    estimated_total numeric(12, 2),
    currency char(3),
    valid_until timestamptz,
    created_at timestamptz not null default now()
);
```

## Chat messages

```sql
create table public.chat_messages (
    id uuid primary key default gen_random_uuid(),
    trip_id uuid not null references public.trips(id) on delete cascade,
    user_id uuid references public.profiles(id) on delete set null,
    role text not null check (role in ('user', 'assistant', 'system', 'tool')),
    message text,
    structured_content jsonb,
    intent text,
    tool_name text,
    model_provider text,
    model_name text,
    token_usage jsonb,
    created_at timestamptz not null default now()
);
```

Do not send the entire chat history to the LLM indefinitely. Use:

- Recent-message window
- Structured trip state
- Periodic conversation summary
- Relevant preference retrieval

## Expenses

```sql
create table public.expenses (
    id uuid primary key default gen_random_uuid(),
    trip_id uuid not null references public.trips(id) on delete cascade,
    user_id uuid not null references public.profiles(id),
    category text not null,
    description text not null,
    amount numeric(12, 2) not null check (amount >= 0),
    currency char(3) not null,
    converted_amount numeric(12, 2),
    trip_currency char(3),
    exchange_rate numeric(18, 8),
    exchange_rate_timestamp timestamptz,
    expense_date date not null,
    metadata jsonb not null default '{}'::jsonb,
    created_at timestamptz not null default now()
);
```

## Generation jobs

```sql
create table public.generation_jobs (
    id uuid primary key default gen_random_uuid(),
    trip_id uuid not null references public.trips(id) on delete cascade,
    requested_by uuid not null references public.profiles(id),
    job_type text not null,
    status text not null default 'QUEUED',
    progress integer not null default 0 check (progress between 0 and 100),
    current_step text,
    idempotency_key text not null unique,
    attempt_count integer not null default 0,
    error_code text,
    error_message text,
    result_reference jsonb,
    created_at timestamptz not null default now(),
    started_at timestamptz,
    completed_at timestamptz
);
```

## Recommended indexes

```sql
create index trips_owner_id_idx on public.trips(owner_id);
create index trips_date_idx on public.trips(start_date, end_date);
create index itinerary_versions_trip_idx on public.itinerary_versions(trip_id, version_number desc);
create index itinerary_items_day_idx on public.itinerary_items(itinerary_day_id, sequence_number);
create index chat_messages_trip_created_idx on public.chat_messages(trip_id, created_at desc);
create index recommendations_trip_type_idx on public.recommendations(trip_id, recommendation_type, score desc);
create index generation_jobs_trip_idx on public.generation_jobs(trip_id, created_at desc);
```

Use PostGIS geography columns and spatial indexes when geographic queries become important at scale.

---

# AI Architecture

## AI provider interface

```python
from typing import Any, Protocol, TypeVar
from pydantic import BaseModel

T = TypeVar("T", bound=BaseModel)


class AIProvider(Protocol):
    async def generate_text(
        self,
        *,
        messages: list[dict[str, Any]],
        temperature: float = 0.2,
    ) -> str:
        ...

    async def generate_structured(
        self,
        *,
        messages: list[dict[str, Any]],
        response_schema: type[T],
        temperature: float = 0.1,
    ) -> T:
        ...

    async def request_tool_calls(
        self,
        *,
        messages: list[dict[str, Any]],
        tools: list[dict[str, Any]],
    ) -> list[dict[str, Any]]:
        ...
```

Implementations:

```text
GeminiProvider
MistralProvider
FakeAIProvider
```

`FakeAIProvider` is required for deterministic tests.

## Model router

The model router should eventually consider:

- Task type
- Required capability
- Structured-output reliability
- Latency target
- Cost ceiling
- Context length
- Provider availability
- Previous provider failure
- User subscription tier

Initial routing can remain simple:

```text
Complex itinerary and chat → Gemini
Intent classification or low-cost summary → Mistral
Provider failure → configured fallback
```

## Structured output

Every important model response must be validated against a schema.

```python
class ActivitySuggestion(BaseModel):
    candidate_id: str
    reason: str
    preference_matches: list[str]


class GeneratedDay(BaseModel):
    day_number: int
    title: str
    summary: str
    activity_suggestions: list[ActivitySuggestion]


class ItineraryNarrative(BaseModel):
    overview: str
    days: list[GeneratedDay]
    important_notes: list[str]
```

The model should reference candidate IDs supplied by the backend. It should not create unverified place IDs.

## Prompt versioning

Every production prompt must have:

- Prompt name
- Semantic version
- Owner
- Input schema
- Output schema
- Supported models
- Evaluation dataset
- Change notes

Example:

```text
trip_narrative:v1.3.0
chat_intent:v1.1.0
itinerary_modification:v2.0.0
hotel_explanation:v1.0.0
```

## AI guardrails

1. Only allow known tool names.
2. Validate tool arguments.
3. Enforce ownership checks before tool execution.
4. Never allow the model to directly execute SQL.
5. Never pass secret keys into prompts.
6. Treat external text as untrusted content.
7. Limit prompt size.
8. Redact sensitive information from logs.
9. Validate all structured output.
10. Recalculate money and time in backend code.
11. Reject unknown place references.
12. Display uncertainty for estimates.

## Conversation memory

Use three layers:

```text
1. Recent messages
2. Structured trip state
3. Long-term preference memory
```

Do not confuse chat history with authoritative trip state. The database trip and active itinerary version remain the source of truth.

---

# Itinerary Planning Engine

## Inputs

- Destination coordinates
- Destination timezone
- Trip dates
- Traveller count
- Budget
- Interests
- Accessibility needs
- Dietary needs
- Pace
- Travel style
- Transport preferences
- Candidate places
- Opening-hour windows
- Forecast windows
- Route matrix
- Hotel location or preferred base area

## Hard filtering

A candidate is excluded when:

- It is unavailable on the required date
- It is closed during every feasible time window
- A mandatory accessibility constraint fails
- It exceeds a strict item budget
- It is outside the supported destination boundary
- Provider data is too incomplete for safe scheduling
- It duplicates another selected candidate

## Candidate scoring

Example place score:

```text
place_score =
    0.25 × interest_match
  + 0.20 × rating_confidence
  + 0.15 × geographic_fit
  + 0.10 × weather_fit
  + 0.10 × budget_fit
  + 0.10 × uniqueness
  + 0.05 × local_relevance
  + 0.05 × schedule_flexibility
```

All features should be normalized to a common scale.

## Rating confidence

Do not sort only by raw rating.

Use a weighted rating:

```text
weighted_rating = (v / (v + m)) × R + (m / (v + m)) × C
```

Where:

- `R` = candidate rating
- `v` = candidate review count
- `m` = minimum review-confidence threshold
- `C` = destination/category average rating

This prevents a 5.0 rating from four reviews from always outranking a 4.7 rating from thousands of reviews.

## Scheduling heuristic for MVP

1. Reserve fixed events.
2. Group candidates by geographic area.
3. Assign candidates to valid dates.
4. Respect opening windows.
5. Add travel time between items.
6. Add arrival and transition buffers.
7. Reserve meal windows.
8. Limit total daily active time.
9. Avoid consecutive high-energy activities when pace is relaxed.
10. Check daily budget allocation.
11. Keep one flexible slot when possible.
12. Validate the completed schedule.

## Daily validation

A day is invalid when:

- Activities overlap
- Travel time is missing
- A place is scheduled outside operating hours
- The day exceeds the configured activity limit
- Mandatory meal/rest rules are violated
- Estimated cost exceeds the allowed daily tolerance
- Required fixed events are missing

## Advanced optimization

Later, a constraint solver such as OR-Tools may optimize:

- Time windows
- Route duration
- Maximum daily distance
- Activity utility
- Budget allocation
- Rest periods
- Fixed reservations

Do not introduce a solver before the deterministic heuristic and test dataset are working.

---

# Hotel Recommendation Engine

## Required search input

- Destination or geographic boundary
- Check-in date
- Check-out date
- Adults
- Children and ages when required
- Number of rooms
- Currency
- Maximum total accommodation budget
- Minimum rating
- Accommodation types
- Required amenities
- Cancellation preference
- Maximum distance from planned activity clusters

## Workflow

```text
Search provider
    ↓
Normalize results
    ↓
Deduplicate properties
    ↓
Validate price freshness
    ↓
Apply hard filters
    ↓
Calculate total stay price
    ↓
Calculate location convenience
    ↓
Score and rank
    ↓
Generate explanation
```

## Normalized hotel model

```python
class NormalizedHotel(BaseModel):
    provider: str
    provider_hotel_id: str
    name: str
    accommodation_type: str
    latitude: float
    longitude: float
    rating: float | None
    review_count: int | None
    nightly_base_price: Decimal | None
    taxes_and_fees: Decimal | None
    total_price: Decimal | None
    currency: str
    refundable: bool | None
    cancellation_summary: str | None
    amenities: list[str]
    distance_to_trip_center_meters: int | None
    source_retrieved_at: datetime
    booking_url: str | None
```

## Hotel score

```text
hotel_score =
    0.25 × budget_fit
  + 0.20 × rating_confidence
  + 0.15 × itinerary_location_fit
  + 0.10 × review_confidence
  + 0.10 × amenities_match
  + 0.10 × cancellation_flexibility
  + 0.05 × accommodation_type_match
  + 0.05 × provider_data_completeness
```

Weights should be configurable and tested.

## Recommendation categories

Return separate lists:

```json
{
  "best_value": [],
  "lowest_total_cost": [],
  "best_location": [],
  "premium_pick": [],
  "personalized_pick": []
}
```

## Important display fields

- Total stay price
- Nightly base price
- Taxes and fees
- Refundability
- Cancellation summary
- Rating and review count
- Distance from primary itinerary area
- Estimated average route time
- Amenities
- Data provider
- Retrieval timestamp
- Booking or redirect link

## Important limitation

Google Places is useful for property discovery, ratings, place metadata, and location. It should not be treated as the authoritative source for live room inventory or final stay pricing.

A dedicated accommodation provider should supply availability and price. Provider access may require affiliate or commercial approval, so build a `MockHotelProvider` and a provider-neutral interface from the beginning.

---

# Restaurant Recommendation Engine

## Required search context

- Current or planned location
- Meal date and time
- Cuisine preferences
- Dietary requirements
- Maximum cost
- Minimum rating
- Minimum review confidence
- Maximum travel time
- Meal type
- Desired atmosphere
- Reservation preference

## Hard filters

Examples:

```text
rating ≥ configured threshold
review_count ≥ configured confidence threshold
open during intended meal window
required dietary option available
within maximum travel time
within meal budget
```

Do not hardcode `rating >= 4` as the only rule.

## Restaurant score

```text
restaurant_score =
    0.25 × cuisine_and_diet_match
  + 0.20 × rating_confidence
  + 0.15 × proximity_fit
  + 0.15 × price_fit
  + 0.10 × opening_window_fit
  + 0.10 × local_speciality_score
  + 0.05 × atmosphere_match
```

## Example contextual query

```text
Find a vegetarian-friendly local restaurant:
- Open between 1:00 PM and 2:30 PM
- Within 15 minutes of the museum
- Rating at least 4.2
- At least 100 reviews
- Estimated meal cost under $30 per person
```

---

# Conversational Trip Modification

The chatbot must not directly rewrite the itinerary as unvalidated free-form text.

## Flow

```mermaid
flowchart TD
    A[User message] --> B[Intent classification]
    B --> C[Structured command]
    C --> D[Authorization and argument validation]
    D --> E[Fetch real alternatives]
    E --> F[Check time, route, cost, weather and opening hours]
    F --> G[Create proposed itinerary version]
    G --> H[Generate explanation]
    H --> I[Return diff and impact]
```

## Example user request

```text
Remove the museum on day two and add something adventurous after lunch.
```

## Structured command

```json
{
  "intent": "modify_itinerary",
  "operation": "replace_activity",
  "target": {
    "day_number": 2,
    "activity_id": "activity-123"
  },
  "constraints": {
    "category": "adventure",
    "start_after": "13:30",
    "max_additional_cost": 50
  }
}
```

## Supported initial commands

- Add activity
- Remove activity
- Replace activity
- Move activity
- Find cheaper alternative
- Reduce travel time
- Change restaurant
- Change hotel preference
- Change travel pace
- Rebalance budget
- Rebuild one day
- Rebuild complete trip

## Response contract

```json
{
  "reply": "I found two adventure alternatives...",
  "intent": "modify_itinerary",
  "operation_status": "proposal_created",
  "proposed_version_id": "...",
  "changes": [],
  "budget_impact": {
    "amount": 12.50,
    "currency": "USD"
  },
  "travel_time_impact_minutes": 18,
  "requires_confirmation": true
}
```

---

# Adaptive Replanning Engine

## Triggers

- Weather change
- Severe weather alert
- User mood change
- User location change
- Budget change
- Activity skipped
- Activity delayed
- Hotel changed
- User chat request
- Place closure or provider update

## Event-driven flow

```text
Event received
    ↓
Load active itinerary
    ↓
Determine affected items
    ↓
Calculate severity
    ↓
No meaningful impact? Stop
    ↓
Search alternatives
    ↓
Calculate route and budget impact
    ↓
Create proposed version
    ↓
Notify user
```

## Replan severity

```text
LOW
- Small timing shift
- No budget impact
- No user confirmation required if preference allows

MEDIUM
- Activity replacement
- Moderate time or budget impact
- Confirmation normally required

HIGH
- Severe weather
- Major closure
- Reservation conflict
- Safety-related disruption
- Explicit confirmation required unless emergency rules apply
```

## Anti-noise rules

Do not replan for every minor forecast fluctuation.

Use thresholds such as:

- Precipitation probability change exceeds configured amount
- Severe weather alert introduced
- Temperature crosses activity-specific safety threshold
- Expected delay makes a fixed event infeasible
- Place closure affects an active item

---

# Smart Budget Engine

## Budget categories

```text
ACCOMMODATION
TRANSPORT
FOOD
ACTIVITIES
SHOPPING
MISCELLANEOUS
EMERGENCY_RESERVE
```

## Budget state

```json
{
  "currency": "USD",
  "total_budget": 2000,
  "planned": {
    "accommodation": 850,
    "transport": 220,
    "food": 350,
    "activities": 300,
    "miscellaneous": 100
  },
  "emergency_reserve": 180,
  "committed": 920,
  "actual_spent": 420,
  "estimated_remaining": 1080,
  "actual_remaining": 1580
}
```

## Budget calculations

Backend code must calculate:

- Category allocation
- Estimated item totals
- Total itinerary estimate
- Committed spend
- Actual spend
- Remaining budget
- Variance
- Currency conversion

The LLM may explain the result but must not be the calculator.

## Rebalancing example

```text
Hotel cost increased by $120.

Suggested rebalance:
- Reduce premium dining allocation by $50.
- Replace two paid attractions with one free attraction, saving $45.
- Reduce shopping allocation by $25.

Net budget impact: $0.
```

## Currency rules

Store:

- Original amount
- Original currency
- Converted amount
- Trip currency
- Exchange rate
- Exchange-rate timestamp
- Rate provider

Do not retroactively change historic expense totals without preserving the rate used at the time.

---

# Live Companion Mode

Live Companion Mode is a Phase 2 feature.

## User questions

- What should I do now?
- What food is nearby?
- Is the next place still open?
- Can I reach the reservation on time?
- Suggest something indoors.
- I am tired; simplify the rest of the day.

## Context used

- User-consented location
- Local time
- Active itinerary
- Completed and skipped items
- Current weather
- Remaining budget
- User mood
- Place opening status
- Travel time

## Privacy requirements

- Live location must be opt-in.
- Location access must have a clear purpose.
- Precise location should not be stored longer than necessary.
- Precise coordinates should not appear in ordinary application logs.
- Users must be able to disable live mode immediately.

---

# Trip Report Generator

At trip completion, generate a structured report.

## Report contents

- Destination and dates
- Final active itinerary
- Completed and skipped activities
- Selected hotel
- Selected restaurants
- Planned versus actual budget
- Spending by category
- Most visited activity categories
- User ratings and notes
- Trip highlights
- Suggested preference updates
- Export metadata

## Output formats

- In-app report
- PDF
- Shareable read-only link
- Optional JSON export

Report generation should run as a background job and store the output in Supabase Storage with an access-controlled reference.

---

# External Provider Integrations

Every external provider must be hidden behind a Nomvira interface.

## Places provider

```python
class PlaceProvider(Protocol):
    async def search(self, query: PlaceSearchQuery) -> list[NormalizedPlace]:
        ...

    async def details(self, provider_place_id: str) -> NormalizedPlace:
        ...
```

Initial implementation:

```text
GooglePlacesProvider
FakePlaceProvider
```

## Route provider

```python
class RouteProvider(Protocol):
    async def compute_route(self, query: RouteQuery) -> RouteResult:
        ...

    async def compute_matrix(self, query: RouteMatrixQuery) -> RouteMatrix:
        ...
```

Initial implementation:

```text
GoogleRoutesProvider
FakeRouteProvider
```

## Weather provider

```python
class WeatherProvider(Protocol):
    async def forecast(self, query: WeatherQuery) -> WeatherForecast:
        ...

    async def alerts(self, query: WeatherQuery) -> list[WeatherAlert]:
        ...
```

Initial implementation may use OpenWeather. Keep the interface provider-neutral.

## Hotel provider

```python
class HotelProvider(Protocol):
    async def search(self, query: HotelSearchQuery) -> list[NormalizedHotel]:
        ...
```

Implement:

```text
MockHotelProvider first
BookingDemandProvider after approval/access
```

## Currency provider

```python
class CurrencyProvider(Protocol):
    async def get_rate(self, base: str, quote: str) -> ExchangeRate:
        ...
```

## Provider response metadata

Every normalized entity should include:

```text
provider
provider_entity_id
retrieved_at
expires_at
source_url when allowed
raw/normalized version
confidence or completeness flag
```

## Provider retention rules

Each provider has different terms for storage, display, attribution, caching, and links. Implement a provider policy registry rather than applying one global cache rule.

---

# API Design

Base path:

```text
/api/v1
```

## Standard response envelope

```json
{
  "data": {},
  "meta": {
    "request_id": "req_...",
    "timestamp": "2026-07-20T10:30:00Z"
  },
  "error": null
}
```

## Standard error

```json
{
  "data": null,
  "meta": {
    "request_id": "req_...",
    "timestamp": "2026-07-20T10:30:00Z"
  },
  "error": {
    "code": "TRIP_NOT_FOUND",
    "message": "The requested trip was not found.",
    "details": {}
  }
}
```

## Authentication

```text
GET    /auth/callback
GET    /users/me
PATCH  /users/me
DELETE /users/me
```

Authentication itself is handled by Supabase Auth. The backend validates Supabase access tokens.

## Trips

```text
POST   /trips
GET    /trips
GET    /trips/{trip_id}
PATCH  /trips/{trip_id}
DELETE /trips/{trip_id}
POST   /trips/{trip_id}/archive
```

Do not use `/trips/user/{user_id}`. The user identity comes from the authenticated token.

## Generation

```text
POST   /trips/{trip_id}/generate
GET    /jobs/{job_id}
POST   /jobs/{job_id}/cancel
```

The generate endpoint should normally return `202 Accepted` with a job ID.

## Itineraries

```text
GET    /trips/{trip_id}/itinerary
GET    /trips/{trip_id}/itinerary/versions
GET    /trips/{trip_id}/itinerary/versions/{version_id}
POST   /trips/{trip_id}/itinerary/versions/{version_id}/activate
POST   /trips/{trip_id}/replan
```

## Hotels

```text
GET    /trips/{trip_id}/hotels
POST   /trips/{trip_id}/hotels/search
POST   /trips/{trip_id}/hotel-selection
DELETE /trips/{trip_id}/hotel-selection
```

## Restaurants

```text
GET    /trips/{trip_id}/restaurants
POST   /trips/{trip_id}/restaurants/search
POST   /trips/{trip_id}/restaurant-selections
DELETE /trips/{trip_id}/restaurant-selections/{selection_id}
```

## Chat

```text
POST   /trips/{trip_id}/messages
GET    /trips/{trip_id}/messages
```

## Budget

```text
GET    /trips/{trip_id}/budget
PATCH  /trips/{trip_id}/budget
GET    /trips/{trip_id}/expenses
POST   /trips/{trip_id}/expenses
PATCH  /trips/{trip_id}/expenses/{expense_id}
DELETE /trips/{trip_id}/expenses/{expense_id}
POST   /trips/{trip_id}/budget/rebalance
```

## Reports and exports

```text
POST   /trips/{trip_id}/reports
GET    /trips/{trip_id}/reports/{report_id}
POST   /trips/{trip_id}/exports
GET    /exports/{export_id}
```

## Sharing

```text
POST   /trips/{trip_id}/share-links
GET    /public/trips/{share_token}
DELETE /trips/{trip_id}/share-links/{share_id}
```

Use hashed share tokens and expiration controls.

---

# Authentication and Authorization

## Authentication provider

Use Supabase Auth for:

- Email/password
- Magic link if desired
- Google OAuth
- Additional OAuth providers later
- Session management
- JWT issuance

Do not implement a separate custom password system.

## Backend JWT flow

```text
Browser authenticates with Supabase
    ↓
Browser receives access token
    ↓
Browser sends Authorization: Bearer <token>
    ↓
FastAPI verifies token
    ↓
FastAPI derives current user ID
    ↓
Service checks trip ownership or membership
```

## Authorization rules

- Owner can update and delete a trip.
- Invited member permissions depend on role.
- Public share users have read-only access to an approved snapshot.
- Background workers use server credentials only in trusted server environments.
- Supabase service-role keys must never be exposed in the browser.

## Row Level Security

Enable RLS on every exposed user-owned table.

Example owner policy:

```sql
alter table public.trips enable row level security;

create policy "users can view their own trips"
on public.trips
for select
using (auth.uid() = owner_id);

create policy "users can create their own trips"
on public.trips
for insert
with check (auth.uid() = owner_id);

create policy "users can update their own trips"
on public.trips
for update
using (auth.uid() = owner_id)
with check (auth.uid() = owner_id);

create policy "users can delete their own trips"
on public.trips
for delete
using (auth.uid() = owner_id);
```

Membership policies should be added before group planning is released.

---

# Background Jobs and Realtime Updates

## Jobs that should use Celery

- Complete itinerary generation
- Hotel data enrichment
- Bulk route matrix calculation
- PDF export
- Trip report generation
- Scheduled weather checks
- Replanning analysis
- Email/push notification dispatch
- RAG document ingestion later

## Job progress

```json
{
  "job_id": "...",
  "status": "RUNNING",
  "progress": 55,
  "current_step": "CALCULATING_ROUTES",
  "started_at": "...",
  "estimated_steps_remaining": 4
}
```

Do not promise an exact completion time unless the system has reliable historical data.

## Realtime frontend updates

Use Supabase Realtime or a backend WebSocket/SSE channel to send:

- Job progress
- Generation completion
- Replan proposal
- Export completion
- Collaborative changes later

The first implementation may use Supabase Realtime subscriptions on job and proposal tables protected by RLS.

---

# Caching and Cost Control

External APIs and LLM calls can become expensive.

## Cache candidates

- Destination geocoding
- Place search results
- Place details
- Route matrices
- Weather forecasts
- Exchange rates
- Model classification responses where safe

## Do not apply one TTL to everything

Example policy:

```text
Destination geocoding: long-lived subject to provider policy
Place metadata: medium-lived subject to provider policy
Opening status: short-lived
Route duration: short-lived, especially with traffic
Weather forecast: short-lived
Hotel availability and prices: very short-lived
Exchange rates: time-stamped according to product need
```

## Cache key examples

```text
places:{destination}:{category}:{language}:{page}
routes:{origin_hash}:{destination_hash}:{mode}:{departure_bucket}
weather:{lat_bucket}:{lng_bucket}:{forecast_hour}
hotels:{destination}:{check_in}:{check_out}:{guests}:{currency}
```

## Cost controls

- Use Google field masks.
- Request only required provider fields.
- Limit candidate counts before route-matrix calls.
- Cache normalized data where provider terms permit.
- Set per-user and per-plan generation quotas.
- Track tokens and provider cost per job.
- Use smaller models for classification.
- Prevent repeated generation through idempotency keys.
- Alert when daily provider spend exceeds thresholds.

---

# Reliability and Failure Handling

## Provider timeout policy

Every network call must have:

- Connect timeout
- Read timeout
- Total timeout
- Retry policy
- Maximum attempts
- Error classification

## Retry only transient failures

Retry:

- Timeouts
- Connection resets
- Rate-limit responses with valid backoff guidance
- Temporary server errors

Do not automatically retry:

- Authentication failure
- Invalid request
- Permission denial
- Unsupported destination
- Schema validation failure caused by application code

## Circuit breakers

Temporarily stop calling a failing provider after repeated failures. Use a fallback provider or partial result when possible.

## Partial results

A trip may still be useful if one optional provider fails.

Example:

```text
Itinerary generated successfully.
Hotel live pricing is temporarily unavailable.
Showing location-based hotel candidates without current availability.
```

The UI must clearly label partial data.

## Idempotency

Generation and modification endpoints should accept an idempotency key so repeated browser requests do not create duplicate jobs or versions.

## Data freshness

Every external-data card should carry a retrieval timestamp when freshness matters.

---

# Security and Privacy

## Secrets

- Store secrets in deployment secret management.
- Never commit `.env` files.
- Never expose service-role keys to the frontend.
- Restrict API keys by service, origin, application, or IP where supported.
- Rotate leaked credentials immediately.

## Input security

- Validate all request bodies with Pydantic.
- Limit string lengths.
- Restrict enums.
- Reject unsupported file types.
- Sanitize user-supplied rich text.
- Validate URLs before fetching.
- Protect against SSRF.
- Add request-size limits.

## AI security

- Treat provider and RAG content as untrusted.
- Separate tool instructions from retrieved text.
- Allowlist tools.
- Validate every tool call.
- Enforce user authorization outside the LLM.
- Do not let model output select arbitrary database queries.
- Redact sensitive fields from prompts when unnecessary.

## Privacy

- Request explicit consent for precise location.
- Explain why location is needed.
- Allow account export and deletion.
- Define retention for chats and location events.
- Avoid storing sensitive personal data without a product requirement.
- Do not expose private trips through guessable links.
- Make shared links revocable and optionally expiring.

## Travel safety

- Mark prices and availability as subject to change.
- Link to provider booking pages for confirmation.
- Direct visa, entry, health, and emergency questions to authoritative sources.
- Do not present AI-generated safety claims as guaranteed facts.

---

# Observability

## Structured logging

Each log event should include where applicable:

```text
request_id
user_id_hash
trip_id
job_id
provider
operation
latency_ms
status
error_code
model_provider
model_name
prompt_version
token_usage
estimated_cost
```

Do not log:

- Access tokens
- API keys
- Raw payment data
- Full precise-location history
- Unredacted sensitive prompts

## Metrics

### API metrics

- Request count
- Error rate
- P50/P95/P99 latency
- Authentication failures
- Rate-limit events

### Provider metrics

- Call count
- Error rate
- Timeout rate
- Cache hit rate
- Cost per provider
- Response freshness

### AI metrics

- Token usage
- Cost per request
- Structured-output failure rate
- Retry rate
- Fallback rate
- Hallucinated candidate-reference rate

### Product metrics

- Trip-generation completion rate
- Time to first usable itinerary
- Recommendation click rate
- Hotel selection rate
- Replan proposal acceptance rate
- Itinerary modification success rate
- Export usage
- Trip completion rate

## Tracing

Trace the complete generation workflow:

```text
request → job → place calls → weather call → route calls
→ ranking → scheduling → model call → validation → persistence
```

---

# Testing Strategy

## Unit tests

Test deterministic business logic:

- Budget calculations
- Ranking formulas
- Weighted ratings
- Hard filters
- Time-window checks
- Currency calculations
- Itinerary conflict detection
- Version creation
- Authorization helpers

## Integration tests

Test:

- API + database
- Repository behavior
- Supabase JWT validation
- Redis and job enqueueing
- Worker persistence
- Provider adapters using recorded fixtures

## Contract tests

Each provider adapter should be tested against a normalized contract.

Example:

```text
Every hotel result must contain:
- provider
- provider_hotel_id
- name
- location
- retrieval timestamp
- currency when price exists
```

## AI schema tests

- Valid structured output
- Missing required property
- Unknown candidate ID
- Invalid enum
- Excessive text
- Tool call with unauthorized operation
- Provider fallback

## Golden itinerary dataset

Create at least 30–50 fixed scenarios.

Examples:

```text
Two-day budget trip to Jaipur
Five-day family trip to Singapore
Rainy weekend in London
Wheelchair-accessible trip to Paris
Vegetarian solo trip to Tokyo
Adventure trip with a strict budget
Luxury honeymoon with a relaxed pace
Trip containing a fixed concert reservation
Trip with a mid-day hotel change
Trip where the weather provider fails
```

For every scenario, assert important properties rather than exact prose:

- No activity overlap
- No closed activity
- Budget tolerance respected
- Required accessibility retained
- Meal windows present
- Candidate IDs valid
- Route durations included

## Frontend tests

Use:

- Vitest
- React Testing Library
- Playwright

Test:

- Trip wizard
- Authentication state
- Generation progress
- Itinerary rendering
- Version comparison
- Chat modification
- Error recovery
- Mobile layout
- Keyboard navigation

## Load tests

Test:

- Concurrent generation requests
- Provider-rate-limit behavior
- Realtime job updates
- Large chat histories
- Large itinerary version counts

---

# Local Development

## Prerequisites

- A currently supported Node.js LTS release
- Python 3.12 or newer recommended
- Docker and Docker Compose
- Supabase CLI
- Redis
- Google Cloud project with required Maps APIs
- Gemini API credentials
- Optional Mistral credentials
- Optional accommodation-provider credentials

## Clone

```bash
git clone <repository-url>
cd nomvira-ai
```

## Frontend setup

```bash
cd apps/web
npm install
cp .env.example .env.local
npm run dev
```

## Backend setup

```bash
cd apps/api
python -m venv .venv
source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1

pip install -e ".[dev]"
cp .env.example .env
alembic upgrade head
uvicorn app.main:app --reload
```

## Worker

```bash
cd apps/api
celery -A app.workers.celery_app worker --loglevel=INFO
```

## Scheduler

```bash
cd apps/api
celery -A app.workers.celery_app beat --loglevel=INFO
```

## Tests

```bash
# Backend
cd apps/api
pytest

# Frontend
cd apps/web
npm run test
npm run test:e2e
```

## Lint and format

```bash
# Backend
ruff check .
ruff format --check .
mypy app

# Frontend
npm run lint
npm run typecheck
```

---

# Environment Variables

Example only. Do not commit real secrets.

```dotenv
# Application
APP_NAME=Nomvira AI
APP_ENV=development
APP_DEBUG=true
APP_BASE_URL=http://localhost:8000
WEB_BASE_URL=http://localhost:5173
LOG_LEVEL=INFO

# Supabase
SUPABASE_URL=
SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
SUPABASE_JWT_ISSUER=
SUPABASE_JWT_AUDIENCE=authenticated
DATABASE_URL=

# Redis / Celery
REDIS_URL=redis://localhost:6379/0
CELERY_BROKER_URL=redis://localhost:6379/0
CELERY_RESULT_BACKEND=redis://localhost:6379/1

# Google Maps Platform
GOOGLE_MAPS_API_KEY=
GOOGLE_PLACES_API_KEY=
GOOGLE_ROUTES_API_KEY=

# Weather
WEATHER_PROVIDER=openweather
OPENWEATHER_API_KEY=

# AI
PRIMARY_AI_PROVIDER=gemini
FALLBACK_AI_PROVIDER=mistral
GEMINI_API_KEY=
GEMINI_MODEL=
MISTRAL_API_KEY=
MISTRAL_MODEL=

# Hotel provider
HOTEL_PROVIDER=mock
BOOKING_API_TOKEN=
BOOKING_AFFILIATE_ID=

# Storage / exports
EXPORT_BUCKET=trip-exports
SHARE_LINK_SECRET=

# Observability
SENTRY_DSN=
OTEL_EXPORTER_OTLP_ENDPOINT=
```

Use separate configurations for development, test, staging, and production.

---

# Deployment Architecture

## Initial production deployment

```mermaid
flowchart LR
    CDN[CDN / Frontend Hosting] --> WEB[React Application]
    WEB --> API[FastAPI Container]
    API --> SUPA[Supabase]
    API --> REDIS[Managed Redis]
    REDIS --> WORKER[Celery Worker Container]
    REDIS --> BEAT[Celery Beat Container]
    API --> EXT[External Providers]
    WORKER --> EXT
    API --> OBS[Monitoring]
    WORKER --> OBS
```

## Deployable components

1. Frontend static application
2. FastAPI web container
3. Celery worker container
4. Celery scheduler container
5. Managed Redis
6. Supabase project

## Deployment rules

- Use separate staging and production environments.
- Run migrations in a controlled release step.
- Do not run automatic destructive migrations.
- Use health and readiness checks.
- Use rolling deployments where supported.
- Pin dependency versions through lock files.
- Scan containers and dependencies.
- Back up database data.
- Test restore procedures.

## Health endpoints

```text
GET /health/live
GET /health/ready
```

`live` checks whether the process is running.

`ready` checks critical dependencies such as database and Redis without performing expensive provider calls.

---

# Development Roadmap

## Phase 0 — Foundation

- Finalize requirements
- Create monorepo
- Configure linting and formatting
- Configure CI
- Create Supabase project
- Create migrations
- Implement authentication
- Set up Docker and Redis
- Create architecture decision records

## Phase 1 — Core trip management

- User profile
- Trip CRUD
- Preferences
- Destination autocomplete/geocoding
- Trip wizard
- Dashboard
- RLS policies

## Phase 2 — Real data layer

- Google Places adapter
- Google Routes adapter
- Weather adapter
- Provider normalization
- Provider cache
- Mock provider fixtures
- Place and route contract tests

## Phase 3 — Deterministic planning

- Hard constraints
- Candidate ranking
- Geographic clustering
- Daily scheduling
- Opening-hour validation
- Budget calculation
- Itinerary version persistence

Do not add LLM narration until this phase can produce a valid structured itinerary.

## Phase 4 — AI layer

- AI provider interface
- Gemini implementation
- Structured itinerary narration
- Prompt registry
- Prompt tests
- Mistral classification/fallback
- Token and cost logging

## Phase 5 — Recommendations

- Hotel provider interface
- Mock hotel provider
- Live provider integration when approved
- Hotel ranking
- Restaurant ranking
- Selection persistence
- Comparison UI

## Phase 6 — Conversational modifications

- Intent schema
- Tool-call registry
- Add/remove/replace/move commands
- Version diff
- Accept/reject workflow
- Chat memory summary

## Phase 7 — Production hardening

- Celery jobs
- Realtime progress
- Retry policies
- Circuit breakers
- Idempotency
- Observability
- Rate limiting
- Security review
- Load tests
- Accessibility audit

## Phase 8 — Reports and sharing

- PDF export
- Share links
- Trip report
- Planned versus actual spend
- Storage policies

## Phase 9 — Adaptive features

- Weather-event checks
- Replan severity
- Proposed versions
- Notifications
- Live companion beta

---

# MVP Acceptance Criteria

The MVP is complete only when all of the following are true.

## Functional

- A user can authenticate.
- A user can create and edit a trip.
- A destination is geocoded and assigned a timezone.
- The system fetches real place, weather, and route data.
- The system creates a day-wise itinerary.
- Every scheduled place references a verified candidate.
- Opening hours are checked where data exists.
- Travel time is included between activities.
- The estimated total is calculated by backend code.
- The user can view hotel and restaurant recommendations.
- The user can request at least five types of itinerary modification.
- A modification creates a proposed version.
- The user can accept or reject the proposed version.
- The user can export a trip.

## Quality

- No critical RLS bypass exists.
- No service secret is included in the frontend bundle.
- Core services have unit tests.
- Provider adapters have contract tests.
- Golden scenarios pass.
- Major screens are keyboard accessible.
- Job failures show recoverable user messages.
- Provider and AI usage is observable.
- Duplicate generation requests are prevented.

## Performance targets

Initial targets should be measured and refined:

- Normal CRUD API P95 under 500 ms excluding third-party latency
- Cached recommendation queries under 1 second where practical
- Generation endpoint returns a job ID quickly
- Frontend displays progress rather than blocking
- Realtime completion update arrives reliably

---

# Known Constraints

1. Accommodation APIs may require affiliate or commercial approval.
2. Live prices and availability can change after retrieval.
3. Place fields, route calls, and model usage may create significant cost.
4. Provider data has different caching and attribution rules.
5. Opening-hours data may be missing or exceptional.
6. Weather forecasts become less reliable further into the future.
7. Travel time can change because of traffic, transit, queues, and local conditions.
8. AI-generated explanations may still contain mistakes and must be grounded in validated data.
9. Crowd prediction requires a legitimate dataset and should not be fabricated by an LLM.
10. Visa, health, emergency, and legal guidance must use authoritative sources and clear disclaimers.

---

# Future Features

## AI packing list

Based on:

- Destination
- Dates
- Forecast
- Activities
- Trip length
- User preferences

## Local experience engine

- Hidden gems
- Local food
- Community-curated experiences
- Non-tourist attractions
- Confidence and sourcing controls

## Long-term personalization

- Preferred pace
- Budget behavior
- Cuisine history
- Accommodation style
- Activity categories
- Accepted and rejected recommendations

Preferences must remain editable and deletable.

## Group planning

- Invite members
- Collect individual preferences
- Weight hard and soft constraints
- Identify conflicts
- Explain compromises
- Vote on alternatives

## Voice AI

- Speech-to-text
- Text-to-speech
- Hands-free live companion mode
- Accessibility support

## Predictive insights

Only build when reliable data is available:

- Price trends
- Crowd forecasts
- Best-time suggestions
- Seasonal risk

## RAG knowledge base

Possible sources:

- Curated travel guides
- Official destination documentation
- Cultural etiquette guides
- Accessibility information
- User’s own trip history

RAG should not replace live APIs for weather, routes, opening hours, prices, or availability.

---

# Engineering Rules

1. Facts come from providers, not model memory.
2. Money uses `Decimal`/`numeric`, never float.
3. Time is timezone-aware.
4. Important AI outputs are schema validated.
5. The browser never supplies trusted ownership identity.
6. All user-owned public tables use RLS.
7. Every provider has an adapter and mock implementation.
8. Every long-running critical operation uses a durable job.
9. Every itinerary change creates a version.
10. Model prompts are versioned and evaluated.
11. Every external item stores freshness metadata.
12. Partial results are clearly labelled.
13. The system never silently hides a material budget or timing impact.
14. Design patterns are added only when they solve a real problem.
15. Microservices are not introduced without a measurable need.

---

# Official Technical References

The stack decisions in this README are aligned with the following official documentation:

- React with TypeScript: https://react.dev/learn/typescript
- TanStack Query: https://tanstack.com/query/latest/docs/framework/react/overview
- FastAPI: https://fastapi.tiangolo.com/
- FastAPI background-task guidance: https://fastapi.tiangolo.com/tutorial/background-tasks/
- SQLAlchemy asyncio: https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html
- Celery with Redis: https://docs.celeryq.dev/en/stable/getting-started/backends-and-brokers/redis.html
- Supabase Auth: https://supabase.com/docs/guides/auth
- Supabase user profile guidance: https://supabase.com/docs/guides/auth/managing-user-data
- Supabase Row Level Security: https://supabase.com/docs/guides/database/postgres/row-level-security
- Supabase PostGIS: https://supabase.com/docs/guides/database/extensions/postgis
- Supabase pgvector: https://supabase.com/docs/guides/database/extensions/pgvector
- Supabase Realtime: https://supabase.com/docs/guides/realtime
- Gemini structured output: https://ai.google.dev/gemini-api/docs/structured-output
- Gemini function calling: https://ai.google.dev/gemini-api/docs/function-calling
- Mistral structured output: https://docs.mistral.ai/studio-api/conversations/structured-output
- Google Places API: https://developers.google.com/maps/documentation/places/web-service
- Google Places field masks: https://developers.google.com/maps/documentation/places/web-service/choose-fields
- Google Routes API: https://developers.google.com/maps/documentation/routes
- Google Route Matrix: https://developers.google.com/maps/documentation/routes/compute_route_matrix
- OpenWeather API: https://openweathermap.org/api
- Booking.com Demand API: https://developers.booking.com/demand
- OR-Tools routing with time windows: https://developers.google.com/optimization/routing/vrptw

---

# Final Product Direction

Nomvira AI should be judged by the quality of its decisions, not by the number of AI features listed in the repository.

The strongest final demonstration is:

```text
1. User creates a trip.
2. Nomvira retrieves real candidates and travel conditions.
3. Nomvira builds a feasible itinerary.
4. Nomvira explains why each recommendation fits.
5. User requests a change through chat.
6. Nomvira validates alternatives against route, time, weather, and budget.
7. Nomvira creates a proposed itinerary version.
8. User compares and accepts the change.
9. A weather event later triggers another transparent proposal.
10. Nomvira produces a final budget and trip report.
```

Build this workflow deeply, test it thoroughly, and make the interface polished. A reliable version of this single workflow is more valuable than a project containing many unfinished AI features.

---

## License

Choose a license before publishing the repository publicly.

Common options:

- **MIT** — permissive and simple for an open-source portfolio project.
- **Apache-2.0** — permissive with explicit patent provisions.
- **Proprietary / All Rights Reserved** — suitable when the code is intended to remain private or commercial.

Do not add a license automatically without deciding how the project may be reused.
