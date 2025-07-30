MVP definition: a working prototype should have / be capable of:
1. Working prototype should be a web application that can support capabilities below.
2. Working prototype should have the list of available cities to choose from to create generated response about journey plan.
	- Currently is proposed to have two citites Kyiv and Lviv, the main goal is to create working version for 2 cities, then scale.
3. User should be capable of providing text and image(s) as a query for our conversational application and receive a response: proposed journey plan.
   Example:
	- **Input:** "I want to spend 5 days in Ukraine, visiting Kyiv and Lviv. I love history and food. Traveling in June with a moderate budget." (Optionally, providing an image of St. Sophia Cathedral)
	- **Output from the app:**  
		- **Day 1 - Kyiv:** Start your morning at the majestic **St. Sophia Cathedral**, UNESCO World Heritage site.  
		- **Day 2 - Kyiv:** Explore **Kyiv Pechersk Lavra**, famous for its underground catacombs.  
		- **Day 3 - Train to Lviv:** Take an intercity train from Kyiv to Lviv, enjoying scenic countryside views en route.
4. User should be capable of refining itineraries by adjusting details via some optimized mechanism that is not just another query without previous context.
5. User should be capable of seeing the past interactions with our application to be able to access historical responses and prompts.


## Sprint 1 Plan - Creation Of  Prototype Foundation

## Sprint Goal

Establish the foundational architecture and research necessary APIs/data sources, mine and create DB's accordingly for a conversational travel itinerary application supporting Kyiv and Lviv, while creating a basic UI with dummy data integration.
## Task Numbering System Explanation

**Epic/Task Numbering Convention:**

- **First digit** = Epic number (1, 2, 3...)
- **Second digit** = Task group within epic
- **Third digit** = Individual task within group

**Parallel Execution Rules:**
- Tasks with the **same first digit** (e.g., 1.1.x and 1.2.x) should be executed **in parallel**
- Tasks with different first digits are sequential and depend on previous epic completion
- Within the same task group (same first two digits), tasks should be done sequentially

**Example:** Epic 1.1 (API Research) and Epic 1.2 (Core UI Development) run simultaneously, while Epic 2.1 (Backend Development) starts after Epic 1 completion.

---
## Epic 1.1: API Research and Selection 

- Research and evaluate APIs for:
    - **Static attractions data**: WikiMedia, Google Places, Foursquare, TripAdvisor, local tourism APIs
    - **(Optional) Events data**: Eventbrite, Facebook Events, local event platforms
    - **(Optional) Restaurant/dining**: Google Places, Yelp, Zomato
    - **(Optional) Transportation**: Local transit APIs, Google Maps
- Document API capabilities, rate limits, costs, and data quality
- Create comparison matrix and recommend primary/fallback options
- Test API connectivity and sample data retrieval

**Deliverables:**

- API research document with recommendations
- API keys and test accounts setup
- Sample API response documentation

**Purpose:** Epic 1.1 directly enables the MVP's core capability - generating meaningful journey plans for Kyiv and Lviv. Without reliable data sources for attractions, events, and restaurants, the application cannot deliver the personalized itineraries that define its value proposition. This research phase is critical as it determines data quality, cost structure, and technical feasibility of the entire application.

---

## Epic 1.2: Core UI Development

### Task 1.2.1: UI/UX Design and Wireframes
- Create wireframes for main application screens:
    - Landing page with city selection
    - Chat interface for text/image input
    - Itinerary display and refinement interface
    - History/past interactions view
- Define component structure and navigation flow
- Design responsive layout considerations

**Deliverables:**

- Wireframes and mockups
- Component hierarchy diagram
- Design system basics (colors, typography, spacing)

**Purpose:** Task 1.2.1 establishes the user experience foundation that directly addresses prototype requirements #2 (city selection), #3 (text/image input), and #5 (historical interactions). Clear wireframes prevent costly UI rework and ensure all required capabilities have dedicated interface elements.

### Task 1.2.2: Basic Web Application Setup

- Initialize React/Streamlit application
- Set up routing between main views
- Implement basic responsive layout
- Configure build tools and development environment

**Deliverables:**

- Running web application skeleton
- Basic routing and navigation
- Development environment documentation

**Purpose:** Task 1.2.2 creates the technical foundation for requirement #1 (web application capability). Early setup enables parallel development of UI components while backend systems are being researched and designed.

### Task 1.2.3: Chat Interface Development 

- Build conversational UI with text input
- Implement image upload functionality
- Create message history display
- Add typing indicators and loading states
- Integrate with dummy API responses
**Deliverables:**

- Working chat interface
- Image upload with preview
- Mock conversation flow
- Responsive chat design

**Purpose:** Task 1.2.3 directly implements prototype requirement #3 (text and image input capability). The conversational interface is the primary user interaction method and must be functional early to enable end-to-end testing with dummy data.

### Task 1.2.4: History Sidebar Development

- Create collapsible sidebar component for conversation history
- Implement conversation list with timestamps and preview text
- Design conversation session management (new/continue/delete options)
- Integrate with dummy session storage API endpoints
- Add responsive behavior for mobile devices

**Deliverables:**

- Functional history sidebar with conversation list
- Session management controls (new chat, continue, delete)
- Basic search functionality for past conversations
- Mobile-responsive sidebar behavior

**Purpose:** Task 1.2.4 fulfills prototype requirement #5 (access to past interactions). This feature is essential for user retention and iterative itinerary refinement, allowing users to build upon previous conversations rather than starting from scratch each time.

---

## Epic 1.3: API Design and Documentation
### Task 1.3.1: API Endpoint Design

- Define REST API contract for all endpoints
- Define request/response schemas and error codes
### Task 1.3.2: Mock API Implementation

- Implement mock endpoints with realistic response data
- Set up basic request validation
- Create test data for Kyiv and Lviv
- Configure CORS and basic middleware

**Deliverables:**

- Complete API specification document
- Mock API server with all endpoints
- Test data for frontend integration
- API documentation (Swagger UI)

**Purpose:** Epic 1.3 enables parallel frontend and backend development by establishing clear contracts between systems. Mock APIs allow frontend development to proceed independently while real backend implementation happens in parallel, preventing development bottlenecks and ensuring proper integration testing.

---

## Epic 2.1: Backend Data Infrastructure

### Epic 2.1.1: Data Collection Pipeline

- Create scripts to fetch and structure data for Kyiv and Lviv
- Implement data validation and cleaning processes
- **(Optional)** Plan automated update mechanisms for events data

**Deliverables:**

- Data ingestion scripts
- Initial dataset for both cities
- Data validation reports

**Purpose:** Epic 2.1.1 transforms the API research from Epic 1.1 into actionable data that populates our application. Without clean, structured data for Kyiv and Lviv, the application cannot generate meaningful itineraries. This pipeline ensures data quality and consistency that directly impacts user experience.

### Epic 2.1.2: Vector Database Schema Design

**Assignee:** Backend Developer + Data Engineer

- Design vector database schemas for:
    - **Attractions DB**: name, description, category, address, coordinates, hours, rating, reviews, price_range, accessibility_info, tags
    - **(Optional) Events DB**: name, description, date_range, location, category, price, organizer, recurrence_pattern, tags
- Define embedding strategy for semantic search
- Plan data update frequencies and mechanisms
- Create database connection and basic CRUD operations

**Deliverables:**

- Database schema documentation
- Vector database setup (Pinecone/Weaviate/ChromaDB)
- Basic data models and connection layer

**Purpose:** Epic 2.1.2 is the critical foundation for intelligent itinerary generation. Vector databases enable semantic search capabilities that allow the application to understand user queries beyond keyword matching. This directly supports prototype requirement #4 (itinerary refinement) by enabling context-aware recommendations based on user preferences and previous interactions.

## Sprint Backlog Priority Order

1. **Highest Priority**: Epic 1.1 (API Research) + Epic 1.2 (UI Development) - parallel execution
2. **High Priority**: Epic 1.3 (API Design) - enables frontend/backend coordination
3. **Medium Priority**: Epic 2.1 (Backend Infrastructure) - depends on Epic 1 completio