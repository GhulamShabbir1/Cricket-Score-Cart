Ask User
Completed with input: {
  "question": "What would you like me to do with this feature refinement?",
  "choices": [
    "Create implementation plan (Recommended)",
    "Build initial project scaffold",
    "Review and prioritize features",
    "Add this document to the workspace"
  ]
}

Read 
Completed with input: {
  "path": "e:\\"
}

Read 
Completed with input: {
  "path": "e:\\ScoreCart"
}

Read 

Read 

Find files matching `**/{package.json,README*,pom.xml,build.gradle,requirements.txt,*.sln,*.csproj}`

Read 
Completed with input: {
  "path": "e:\\ScoreCart\\Backend"
}

Read 
Completed with input: {
  "path": "e:\\ScoreCart\\Frontend"
}

Find files matching `**/{package.json,README.md,*.sln,*.csproj}`

Ran terminal command: Get-ChildItem -LiteralPath 'e:\ScoreCart' -Force | Select-Object Name,Mode,Length

Ask User
Completed with input: {
  "question": "What implementation phase should the plan prioritize?",
  "choices": [
    "MVP: auth, tournaments, fixtures, teams, and live scoring (Recommended)",
    "Full platform: MVP plus analytics, awards, roles, sharing, and exports",
    "Architecture and database design only"
  ]
}

## Recommended MVP Implementation Plan

### 1. Technology Stack
- **Frontend:** Next.js, React, Tailwind CSS, PWA support
- **Backend:** NestJS with REST APIs
- **Database:** PostgreSQL
- **Realtime:** Socket.IO
- **Cache:** Redis
- **Authentication:** JWT with Google OAuth
- **Testing:** Jest and Playwright
- **Infrastructure:** Docker Compose

### 2. MVP Phases

#### Phase 1 — Foundation
- Project setup and Docker environment
- PostgreSQL schema and migrations
- JWT authentication and Google OAuth
- Organizer, Scorer, and Viewer roles
- API validation and audit logging
- Public and private tournament configuration

#### Phase 2 — Tournament Management
- Teams, players, squads, venues, and match officials
- League/series, single-match, knockout, round-robin, and group formats
- Automatic fixture generation
- Toss handling and playing-XI selection
- Tournament standings
- Points and net run-rate calculation

#### Phase 3 — Match Scoring Engine
- Match, innings, over, and ball event data model
- Runs, extras, dismissals, and free-hit support
- Automatic strike rotation and bowler selection
- Live score updates through Socket.IO
- Undo, redo, and immutable ball-event history
- Match statuses and innings completion
- Offline queue using IndexedDB

#### Phase 4 — Scorecards and Statistics
- Batting, bowling, extras, and fall-of-wicket views
- Basic player statistics and leaderboards
- Match summary and live commentary
- Shareable public match URLs
- CSV and PDF export
- Responsive and dark-mode UI

### 3. Core Data Model

- `users`
- `tournaments`
- `teams`
- `players`
- `team_memberships`
- `venues`
- `matches`
- `innings`
- `overs`
- `balls`
- `dismissals`
- `squads`
- `tournament_standings`
- `roles`
- `audit_logs`

Each ball should be stored as an append-only event. Derived totals and scorecards should be recalculated rather than edited directly.

### 4. Scoring API Examples

- `POST /matches/:id/innings`
- `POST /matches/:id/balls`
- `DELETE /matches/:id/balls/:ballId`
- `POST /matches/:id/toss`
- `POST /matches/:id/squads`
- `POST /matches/:id/complete`
- `GET /matches/:id/live`
- `GET /matches/:id/scorecard`
- `GET /tournaments/:id/standings`

Scoring endpoints must validate legal ball counts, available batsmen, wicket combinations, free hits, over completion, innings closure, and role permissions.

### 5. Development Milestones

1. **Week 1:** Authentication, roles, database, and project infrastructure
2. **Week 2:** Team, player, venue, and tournament management
3. **Week 3:** Fixtures, match setup, toss, and squads
4. **Week 4:** Ball-by-ball engine and score calculations
5. **Week 5:** Socket.IO live scores and offline synchronization
6. **Week 6:** Scorecards, standings, exports, and responsive UI
7. **Week 7:** Edge-case testing and deployment

### 6. Mandatory Edge-Case Tests
- All out before allotted overs
- Ties and abandoned matches
- Super overs
- No-ball and free-hit deliveries
- Wides and ball-by-ball strike rotation
- Invalid wicket or duplicate-bowler combinations
- Scoring while offline
- Concurrent two-scorer conflicts
- NRR recalculation after result changes
- Undoing balls without corrupting match totals