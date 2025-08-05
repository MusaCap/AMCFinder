# 🏄 AMC Premiere Finder App – Sprint Plan for Windsurf

**Team Type**: Mixed (AI agents + human devs)  
**Platform**: Windsurf agent-based AI IDE  
**Sprint Duration**: 2 Weeks  
**Goal**: Ship a working MVP of the AMC Premiere Finder App in 4 sprints (8 weeks)  

---

## 🚀 Sprint 0: Setup & Planning (Pre-Sprint Phase)

### Goals
- Establish project scope, architecture, and tooling in Windsurf
- Define PRD, ERD, backlog, and task structure

### Tasks
- ✅ Import PRD and data model as Windsurf knowledge objects
- ✅ Define workspace schema and entity structure (Users, Theaters, Movies, Showtimes, Favorites)
- ✅ Configure APIs (AMC, Google Maps, etc.) or setup mock data layer
- ✅ Set up Git integration and basic CI/CD pipelines (Windsurf DevOps agent)
- ✅ Create agent tasks for:
  - Geolocation handling
  - AMC API/movie data parsing
  - UI scaffolding (React + Tailwind)

### Output
- Base repo structure and service scaffolds
- Defined object models for MVP entities
- Functional project board with task breakdown

---

## 🧭 Sprint 1: Core Geolocation & Theater Discovery

### Goals
- Enable user location capture and show nearby AMC theaters

### Tasks
- [ ] Implement GPS-based and ZIP code fallback geolocation (AI agent-assisted)
- [ ] Use Google Places API to fetch AMC theaters within radius
- [ ] Display list of nearby theaters sorted by distance
- [ ] Agent: Build TheaterCard component with address and directions link
- [ ] Setup caching of location-based theater queries

### Output
- Working "Find Theaters Near Me" flow
- Responsive UI for theater list view
- Geolocation utility in backend

---

## 🎬 Sprint 2: Movie Data & Premiere Listings

### Goals
- Connect theater-level movie showtimes and highlight premieres

### Tasks
- [ ] Agent: Connect to AMC movie data API or load mock showtime data
- [ ] Create Movie entity schema and backend service
- [ ] Agent: Build MovieList component with premiere badge
- [ ] Link showtimes to theaters
- [ ] Tag and display "Now Playing" vs. "Premiere"
- [ ] Allow viewing movies per selected theater

### Output
- Fully browsable list of movie premieres per theater
- Data connection between theaters ↔ movies ↔ showtimes

---

## 🎛 Sprint 3: Filters, Favorites & Detail Views

### Goals
- Let users filter, view details, and save favorite movies

### Tasks
- [ ] Agent: Implement genre/date/distance filters on movie list
- [ ] Agent: Create MovieDetail component (poster, cast, runtime, trailer)
- [ ] Add "Favorite" functionality (toggle + save to backend)
- [ ] Display saved favorites with badge
- [ ] Agent: Add AMC ticket deep link to movie cards

### Output
- Interactive movie browsing with filtering
- Movie detail and favorites system
- Linked call-to-action for ticketing

---

## 🔔 Sprint 4: Notifications, QA & MVP Polish

### Goals
- Finish reminders, fix bugs, and polish MVP for handoff or launch

### Tasks
- [ ] Agent: Setup push/email reminder service (Firebase or mock)
- [ ] Build reminder scheduler (notify users 24hr before premieres)
- [ ] Add performance logging + location failure analytics
- [ ] Accessibility audit (agent-led WCAG scan)
- [ ] Manual + agent-driven bug sweep
- [ ] Finalize deployment for web and mobile PWA

### Output
- End-to-end MVP with personalized reminders
- Polished UI and accessibility compliance
- Ready-to-share app or internal alpha

---

## 🗺️ Optional: Sprint 5+ (Post-MVP)

**Scope**: User accounts, advanced analytics, full mobile apps (React Native)

- [ ] Add login + auth
- [ ] Cloud sync of favorites
- [ ] Native push notifications
- [ ] App Store & Play Store deployment
- [ ] Usage dashboards (admin view)

---

## 🧠 Notes on Using Windsurf Agents

- Use `DataAgent` to build entity schemas and manage object store
- Use `UIAgent` to scaffold components in Tailwind/React
- Use `DevOpsAgent` to handle pipelines, testing, and deployment
- Pair all tasks with clear prompts and example data
- Integrate `ReviewAgent` for merge approvals and refactor suggestions

---

## ✅ Success Criteria

| Metric                         | Target                     |
|-------------------------------|----------------------------|
| MVP Completion                | End of Sprint 4            |
| Theater Discovery Accuracy    | ≥ 95% within 25-mile radius |
| Movie Premiere Accuracy       | Matches AMC.com data       |
| Notification Engagement Rate  | ≥ 30%                      |
| Page Load Time                | < 2s                       |

---

Would you like me to convert this into a Windsurf-readable YAML import or pre-load it into a sprint planning template?
