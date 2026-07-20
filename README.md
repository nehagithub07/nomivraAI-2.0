## Nomad + Intelligence + Aura (or vibe) + AI is Equal to Nomvira.AI

### Nomvira AI represents an intelligent travel companion built for modern explorers - combining the idea of nomadic travel with AI-driven personalization and adaptive decision-making.

## 1. Work Flow (These details will store in DB)
#### 1. User Input
##### -> Destination  
##### -> Buget  
##### -> Days  
##### -> Interest  

## 2. AI Itinerary (travel plan) Generation
#### Backend: Calls LLM -> Use Strategy pattern
#### output: 1. Day wise itinerary 2. Activites + Places + cost

## 3. Data Enrichment layer
#### After AI Generated plan -> enrich it with APIs: places, hotels, resturants, weather API

## 4. Hotel Recommendation Engine
#### This is your stronge differentiater
#### -> Hotels / Airbnb / Homestays
#### -> Rating: 3 to 5 only
####    -> Sorted: Low to High vice versa -> Price

### Hotel Workflow
#### Step1. Fetch Hotels from API (Google places / Rapid API / Booking API)
#### Step2. Filter -> rating >= 3 && rating <= 5
#### Step3. Normalise Data
##### return: Name, price, rating, type, location
#### Step4. Sort the logic of price 
#### Step 5: AI Enhancement
##### AI Suggests -> Best Value Hotels, Budget-friendly option, Premium Option

#### 5. Food Recommendation engine
##### Requirement -> Only resturants with rating >= 4 (Same workflow like hotel)

#### 6. Chatbot Layer
##### User can say 
###### -> Find cheap hotels
###### -> Suggest good resturants
###### -> Sort hotels by price

#### Backend Flow: 
1. Detect intent
2. Fetch relevant data
3. Apply filters
4. Send to AI for explanation
5. Return structure + conversational response

#### 7. Real time adaptive engine (use of observer pattern)
##### -> Weather change
##### -> User mood change
##### -> Chat request

#### 8. Trip Report Generator at the end
##### collect-> Itinerary, hotels selected, food visited, Budegt usage

# Core Features

## Conversational AI

### Natural language chat or interaction
### Handles: 
-   Trip planning
-   Trip modification
-   Suggestions
### Maintains Conversation memory

## Dynamic Itinerary Generator

-   Day-wise personalized plan
#### Based on:
-   Budget-aware
-   Days
-   Interest
#####  Structured JSON itinerary (cards/ timelin UI)

## Real time Adaptive Planning
Adjust itineary based on:
-   Weather updates
-   Time changes
-   User modifications

## Mood-based Recommendations
-   Input mood -> Ai adapts activites
    -> Chill / Adventure / Explore modes

## Live Companion Mode
Real time suggestions: 
-   What should I do now?
-   Food nearby
use live location + context

## Smart Budget Optimizer

-   Cost balancing (rebalance trip cost dynamically)
-   Suggest Cheaper alternatives

## AI Packing List

-   Destination
-   Weather
-   Activities


# Future Features
## Local Experience Engine

-   Hidden gems
-   Local food
-   Non-tourist attractions

## Memory Personalization

-   User preferences
-   Improved future trips

## AI Trip Rebuilder
-> Adjust Itinerary if: 
-   Budget changes
-   Day changes

## Group Planning (Group Travel Intelligence)

-   Preference balancing (Multi user preference balancing)
-   Conflict resolution planning

## Voice AI

-   Speech-to-text
-   Text-to-speech

## Predictive Insights

-   Best time (Sugegst best time to visit)
-   Crowd prediction
-   Price trends

## RAG Knowledge Base
-> Stores
-   Travel guides
-   User history
-> More accrate recommendations

## Export

-   PDF
-   Share links

------------------------------------------------------------------------

# Tech Stack

## Frontend

-   React
-   Tailwind CSS
-   Context API / Redux
-   Google Maps / Mapbox

## Backend

-> Python
-> FAST API
-> Uvicorn

## Database

-   Supabase (PostgraseSQL)

## AI

-   Gemini
-   Mistral
-   LangChain
-   Vector Database

## APIs

-   Weather API
-   Google Places API
-   Google Maps API

## Auth

-   JWT
-   OAuth

------------------------------------------------------------------------

# Architecture

## Patterns

-   MVC
###### -> Separation of concerns
        -> Routes, Controller, Services
-   Service Layer -> Separate Ai logic from controller, Example: ItineraryService, Chatservice
-   Repository
-   Factory
-   Strategy
-   Builder
-   Observer
-   Adapter
-   Facade
-   Command
-   State
-   API Aggregation

------------------------------------------------------------------------

# Database

## Users (Who is travelling)

Supabase `auth.users` (already exists -> You dont need to create)

Fields - id - email - name - dob - login timestamp

## Trips
### Fields - id - userID - destination - start date - enddate - budget - tripplan - timestamp 


``` sql
CREATE TABLE trips(
 id uuid primary key default uuid_generate_v4(),
 user_id uuid references auth.users(id),
 destination text,
 start_date date,
 end_date date,
 budget float,
 trip_plan jsonb,
 created_at timestamp default now()
);
```

### Why JSONB?

Stores dynamic AI output: - Day-wise itinerary - Activities - Costs -
Timeline
Structure is dynamic
## Chat Messages

``` sql
CREATE TABLE chat_messages(
 id uuid primary key default uuid_generate_v4(),
 trip_id uuid references trips(id),
 role text,
 message text,
 created_at timestamp default now()
);
```
Why this matters ? This is your: AI Memory  
Stores: - User messages - AI responses - Conversation history

## AI Context

Stores: - Weather - Mood - Location - User preferences - Interests -
Travel style

------------------------------------------------------------------------

# AI Layer

## BaseAIService

Every AI provider implements: - generate_text() - generate_json()

## AI Factory

Creates: - GeminiService - MistralService

## Model Router

Chooses the AI model according to user intent.

## GeminiService

-   Calls Gemini API
-   Sends prompts
-   Returns response

## MistralService

-   Faster
-   Lightweight
-   Lower cost

## Prompt Chains

Prompt templates for: - Chat - Trip generation - JSON itinerary

### Request Flow

User → Prompt Template → Model Router → AI Factory → Gemini/Mistral →
JSON Parser → Response

------------------------------------------------------------------------

# Services

## ChatService

Responsibilities: - Read previous chat - Load trip information - Send
context to AI - Receive reply & intent - Update trip when needed - Save
user + AI messages

Flow:

Chat → AI → Save Messages → Update Trip (optional) → Response

## TripService

Responsibilities: - Receive trip details - Apply travel strategy - Send
prompt to AI - Generate itinerary - Save trip - Return itinerary

Flow:

User Input → Strategy → AI → Save Trip → Response

------------------------------------------------------------------------

# Strategy System

## Base Strategy

Every strategy enriches trip context before sending it to AI.

## Strategy Selector

Selects one of: - BudgetStrategy (default) - LuxuryStrategy -
AdventureStrategy - RelaxedStrategy

### Budget Strategy

Focus: - Cheap hotels - Public transport - Local food - Save money

### Adventure Strategy

Focus: - Trekking - Water sports - Adventure activities - Safety tips

### Relaxed Strategy

Focus: - Cafes - Spa - Less travel - Leisure

### Luxury Strategy

Focus: - Premium hotels - Private transport - Fine dining

Flow:

Travel Style → Strategy Selected → Rules Added → AI Generates Itinerary

------------------------------------------------------------------------

# API

## Chat

POST /chat

## Trips

-   POST /trips/generate
-   GET /trips/{id}
-   GET /trips/user/{user_id}
-   PUT /trips/{id}
-   DELETE /trips/{id}

## Other

-   Health Check
-   Users

------------------------------------------------------------------------

# Controllers

## ChatController

API → ChatController → ChatService → AI → Response

## TripController

API → TripController → TripService → Database / AI → Response

------------------------------------------------------------------------

# Repository Layer

## ChatRepository

-   Save message
-   Fetch chat history

## TripRepository

-   Create trip
-   Get trip
-   Update trip
-   Get all user trips

------------------------------------------------------------------------

# Schemas

## ChatRequest

-   user_id
-   trip_id
-   message

## ChatResponse

-   reply
-   intent
-   itinerary_updated
-   itinerary

## TripCreateRequest

-   user_id
-   destination
-   days (1-30)
-   budget (\>0)
-   currency
-   interests
-   mood
-   travel_style

## TripCreateResponse

-   trip_id
-   message
-   itinerary

## TripUpdateRequest

Update an existing itinerary.

------------------------------------------------------------------------

# Project Startup

## config.py

Stores: - API keys - Model names - App name - Debug mode - Frontend URL

## main.py

-   Creates FastAPI app
-   Configures middleware
-   Adds routes

## run.py

Starts the application server.

Startup Flow:

run.py → main.py → config.py → API → Controllers → Services → AI +
Database

------------------------------------------------------------------------

# Recommended Folder Structure

``` text
app/
├── api/
├── controllers/
├── services/
├── repositories/
├── strategies/
├── schemas/
├── database/
├── ai/
├── config.py
├── main.py
└── run.py
```
