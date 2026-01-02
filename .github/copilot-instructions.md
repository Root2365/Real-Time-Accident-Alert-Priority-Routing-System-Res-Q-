# AI Coding Agent Instructions for ResQ

## Project Overview
**ResQ** is a real-time emergency response coordination platform combining a Spring Boot backend (Java 25, Spring Boot 4.0.0) and React frontend (Vite). It aggregates safety incident reports with priority-based queuing, broadcasts alerts via WebSockets (STOMP), and provides admin dashboards for dispatch management.

## Architecture & Data Flow

### Core Components
- **Backend**: Spring Boot microservice (`src/main/java/com/safety/alert/`)
- **Frontend**: React + Vite (`frontend/src/`)
- **Database**: PostgreSQL (Docker-based, port 5433) with H2 fallback
- **Real-time**: WebSocket (STOMP) at `/ws/alerts` endpoint

### Key Service Pattern: `AlertPriorityService`
The critical data flow is: **Report Created** → `AlertPriorityService.saveAndBroadcast()` → 
1. Sets defaults (timestamp, status=OPEN)
2. Saves to PostgreSQL via `AccidentReportRepository`
3. **Broadcasts to `/topic/alerts`** WebSocket topic (all connected clients)
4. Triggers email for HIGH severity incidents

When modifying report handling, always route through `saveAndBroadcast()` to ensure WebSocket clients receive updates.

### Role-Based Access Control
- **ADMIN**: Full dashboard access (user management, analytics, resolve reports)
- **REPORTER**: Create incidents (requires admin approval after signup)
- **VIEWER**: Read-only incident feed

User approval logic in `DataSeeder`: Reporters default to `isApproved=false`, others auto-approved.

### Frontend State Management
- React Hooks with localStorage (token, role, userEmail)
- WebSocket client (`@stomp/stompjs + sockjs-client`) connects in `App.jsx` useEffect
- Alert board sorted by severity: HIGH → MEDIUM → LOW
- Multiple views: Kanban board, Leaflet map, analytics charts

## Essential Workflows

### Local Development Startup
```bash
# Terminal 1: Database
docker-compose up -d

# Terminal 2: Backend (port 8080)
mvn spring-boot:run

# Terminal 3: Frontend (port 5173)
cd frontend && npm install && npm run dev
```

### Testing
- Backend tests: `mvn test` (JUnit 5 + Mockito in `src/test/`)
- Frontend: ESLint available (`npm run lint`)
- Example test pattern: Mock `SimpMessagingTemplate` to verify WebSocket broadcasts

### Building for Production
- Backend JAR: `mvn clean package` → `target/accident-report-system-0.0.1-SNAPSHOT.jar`
- Frontend build: `npm run build` → `dist/` (Vite output)

## Code Conventions & Patterns

### Models & Enums
- All entities use UUID (`@GeneratedValue(strategy = GenerationType.AUTO)`)
- `AccidentReport.Severity`: {HIGH, MEDIUM, LOW}
- `AccidentReport.ReportStatus`: {OPEN, IN_PROGRESS, RESOLVED, PENDING_REVIEW}
- Timestamps: Always `LocalDateTime` (no explicit timezone handling yet)

### Service Layer
- Services inject dependencies via constructor (e.g., `AlertPriorityService(SimpMessagingTemplate, Repository, EmailService)`)
- Email triggers for HIGH severity via `EmailService.sendHighAlertNotification()`
- Use `@Service` stereotype and depend on repositories

### REST Controllers
- All controllers use `@CrossOrigin(origins = "*")` (dev-only, tighten in production)
- PATCH for partial updates, POST for creation
- Controllers return `ResponseEntity<>` with proper status codes
- Location operations: Latitude/longitude stored as Double, address reverse-geocoded in frontend

### Frontend Components
- Modular: `AlertColumn.jsx`, `MapDashboard.jsx`, `AnalyticsDashboard.jsx`, `AdminPanel.jsx`
- WebSocket subscription pattern: Connect, listen on `/topic/alerts`, update state
- Bootstrap 5 for styling + custom glassmorphism CSS
- Charts via Recharts, maps via Leaflet + OpenStreetMap + Esri Satellite

## Important Considerations

### Security (Currently Permissive)
- `SecurityConfig` allows most requests (marked `TODO: Lock down after testing`)
- JWT token validated on login (stored in localStorage)
- CORS restricted to `localhost:5173` on backend but frontend allows `*`

### Email Configuration
- Uses Gmail SMTP (hardcoded in `application.properties`)
- Triggered for HIGH severity reports
- App password in config (rotate before production)

### Known Limitations
- H2 database available as fallback if PostgreSQL unavailable
- No explicit rate limiting on report creation
- WebSocket listeners don't auto-reconnect on network failure (frontend responsibility)

## File References for Common Tasks
- **Adding new model fields**: [AccidentReport.java](src/main/java/com/safety/alert/model/AccidentReport.java)
- **New API endpoint**: [AccidentReportController.java](src/main/java/com/safety/alert/controller/AccidentReportController.java)
- **Real-time broadcast logic**: [AlertPriorityService.java](src/main/java/com/safety/alert/service/AlertPriorityService.java)
- **WebSocket server config**: [WebSocketConfig.java](src/main/java/com/safety/alert/config/WebSocketConfig.java)
- **UI state management**: [App.jsx](frontend/src/App.jsx)
- **Database bootstrap**: [DataSeeder.java](src/main/java/com/safety/alert/config/DataSeeder.java)
