# CLAUDE.md - AI Assistant Guide for QuestFlow

**Last Updated:** November 17, 2025
**Project:** QuestFlow - Gamified Task Management SaaS
**Status:** Early Development (MVP Phase)
**Primary Branch:** `main`

---

## Purpose of This Document

This guide helps AI assistants (Claude, GPT, etc.) understand the QuestFlow codebase, development workflows, conventions, and context needed to provide effective assistance. Whether you're helping with debugging, implementing features, or answering questions about the project, this document is your starting point.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Codebase Structure](#codebase-structure)
3. [Development Environment](#development-environment)
4. [Architecture & Tech Stack](#architecture--tech-stack)
5. [Key Conventions](#key-conventions)
6. [Development Workflows](#development-workflows)
7. [Common Tasks](#common-tasks)
8. [Important Context](#important-context)
9. [Troubleshooting](#troubleshooting)
10. [Resources](#resources)

---

## Project Overview

### What is QuestFlow?

QuestFlow is a **gamified task management SaaS application** that transforms mundane tasks into engaging narrative-driven quests. It's specifically designed for individuals with **ADHD and executive function challenges**.

**Core Features:**
- Narrative-driven task management (tasks embedded in stories)
- AI-powered energy-based task matching
- Visual quest maps with spatial organization
- Adaptive difficulty based on executive function state
- Voice-activated quest journal

**Target Users:**
- Primary: Adults with ADHD/executive function challenges (ages 25-45)
- Secondary: Students and knowledge workers seeking gamified productivity

**Business Model:**
- Freemium: Free tier + Premium ($5.99/mo) + Enterprise ($12.99/user/mo)

### Current Project State

⚠️ **Critical Context:** This project is **heavily planned but lightly implemented**

- **Planning/Documentation:** ~100% complete (2000+ lines across 12+ docs)
- **Implementation:** ~15% complete (frontend structure only, no backend)
- **Build Status:** ❌ Currently broken (missing dependencies in package.json)
- **Deployment Status:** Not deployed

**See `UPDATES.md` for comprehensive status report.**

---

## Codebase Structure

### High-Level Organization

```
QuestFlow/
│
├── app_development/          # 🔧 APPLICATION CODE (where you'll work)
│   └── frontend/             # React frontend (Vite + Material-UI)
│       ├── src/
│       │   ├── components/   # React components (layout, features)
│       │   ├── pages/        # Page components (routes)
│       │   ├── App.jsx       # Main app component with routing
│       │   ├── main.jsx      # React entry point
│       │   └── theme.js      # Material-UI theme (design system)
│       ├── index.html        # HTML entry point
│       ├── vite.config.js    # Vite configuration
│       └── package.json      # ⚠️ Currently broken (missing deps)
│
├── business_plan/            # 📊 PLANNING DOCS (reference only)
│   └── questflow_business_plan.md
│
├── design/                   # 🎨 DESIGN SYSTEM (reference for UI work)
│   └── questflow_ux_ui_design.md
│
├── documentation/            # 📚 PROJECT DOCS (handoff, testing)
│   ├── project_handoff.md
│   └── testing_validation_protocols.md
│
├── idea_generation/          # 💡 CONCEPT DOCS (historical reference)
│   ├── micro_app_ideas.md
│   └── idea_selection_justification.md
│
├── implementation_guide/     # 🛠️ IMPLEMENTATION GUIDES
│   └── mcp_n8n_implementation.md  # MCP & n8n integration guide
│
├── market_research/          # 📈 MARKET RESEARCH (reference)
│   ├── productivity_tools_analysis.md
│   └── user_profile_analysis.md
│
├── marketing_plan/           # 📢 MARKETING STRATEGY (reference)
│   └── social_media_strategy.md
│
├── technical_roadmap/        # 🗺️ TECHNICAL SPECS (architecture guide)
│   └── questflow_technical_roadmap.md
│
├── README.md                 # Main project README
├── todo.md                   # Phase tracking checklist
├── UPDATES.md                # Status report (read this first!)
├── CLAUDE.md                 # This file
└── .gitignore                # Git ignore rules
```

### Directory Purposes

#### Work Directories (You'll Edit These)

**`/app_development/frontend/src/`**
- `components/layout/` - Reusable layout components (AppHeader, AppSidebar)
- `pages/` - Page-level components (Dashboard, HabitBuilder, etc.)
- `App.jsx` - Main app with routing (6 routes defined)
- `main.jsx` - React initialization, theme provider
- `theme.js` - Material-UI theme (colors, typography, spacing)

**Missing (Not Created Yet):**
- `/app_development/backend/` - Backend API (Flask) - NOT STARTED
- `/deployment/` - Deployment configs - NOT STARTED
- `/tests/` - Test files - NOT STARTED

#### Reference Directories (Read for Context)

**`/design/`** - UI guidelines, color palette, typography, component specs
**`/technical_roadmap/`** - Architecture diagrams, tech stack, security plan
**`/implementation_guide/`** - MCP/n8n integration instructions
**`/business_plan/`** - Market positioning, pricing, financial projections

---

## Development Environment

### Prerequisites

**Required:**
- Node.js 18+ (for frontend)
- Python 3.10+ (for backend - when implemented)
- npm or yarn

**Recommended:**
- VS Code with extensions:
  - ESLint
  - Prettier
  - ES7+ React/Redux snippets
  - Material-UI snippets

**Future (Not Yet Needed):**
- MongoDB (local or Atlas)
- Redis (for caching)
- Docker (for deployment)

### Current Setup

⚠️ **The app currently CANNOT run** due to missing dependencies.

**To fix (urgent):**

```bash
cd app_development/frontend

# Add dependencies to package.json first, then:
npm install

# Expected dependencies (not currently in package.json):
# - react, react-dom
# - @mui/material, @mui/icons-material
# - @emotion/react, @emotion/styled
# - react-router-dom
# - vite, @vitejs/plugin-react
```

**Once fixed, you should be able to run:**

```bash
npm run dev      # Start dev server (port 3000)
npm run build    # Build for production
npm run preview  # Preview production build
```

### File Locations

**Frontend Source:** `/home/user/QuestFlow/app_development/frontend/src/`
**Build Config:** `/home/user/QuestFlow/app_development/frontend/vite.config.js`
**Package Config:** `/home/user/QuestFlow/app_development/frontend/package.json`

---

## Architecture & Tech Stack

### Application Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        USER INTERFACE                        │
│                     (React + Material-UI)                    │
└─────────────────┬───────────────────────────────────────────┘
                  │ HTTP/REST
┌─────────────────▼───────────────────────────────────────────┐
│                      BACKEND API                             │
│                    (Flask + Python)                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │     Auth     │  │   Business   │  │   AI Service │      │
│  │  (JWT-based) │  │     Logic    │  │  (Task Match)│      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────┬───────────────────────────────────────────┘
                  │
┌─────────────────▼───────────────────┬───────────────────────┐
│         MongoDB                     │      Redis            │
│      (Primary Data)                 │     (Caching)         │
└─────────────────────────────────────┴───────────────────────┘
```

**Data Flow:**
1. User interacts with React frontend
2. Frontend calls Flask API endpoints
3. Backend processes requests, queries MongoDB, calls AI service
4. Backend returns JSON responses
5. Frontend updates UI based on responses

### Tech Stack

#### Frontend (Implemented)
- **Framework:** React 18+
- **Build Tool:** Vite (fast dev server, HMR)
- **UI Library:** Material-UI (MUI) v5
- **Styling:** Emotion (CSS-in-JS, comes with MUI)
- **Routing:** React Router v6
- **State Management:** (Planned: Redux, not yet implemented)

#### Backend (Planned, Not Implemented)
- **Language:** Python 3.10+
- **Framework:** Flask
- **API:** Flask-RESTful
- **Auth:** Flask-JWT-Extended (JWT tokens)
- **ODM:** MongoEngine (for MongoDB)
- **Background Tasks:** Celery (for async processing)

#### Database (Planned, Not Implemented)
- **Primary:** MongoDB (flexible schema for quests/tasks)
- **Cache:** Redis (session data, frequently accessed data)

#### DevOps (Planned, Not Implemented)
- **Hosting:** Google Cloud Platform (GCP) - $2300 credits available
- **Containerization:** Docker
- **CI/CD:** GitHub Actions
- **Monitoring:** Sentry (error tracking)

#### Third-Party Services (Planned)
- **Email:** SendGrid
- **Analytics:** Mixpanel
- **Payments:** Stripe (test mode)

---

## Key Conventions

### Code Style

#### JavaScript/React

**File Naming:**
- Components: PascalCase (`HabitBuilder.jsx`, `AppHeader.jsx`)
- Utilities: camelCase (`apiService.js`, `formatDate.js`)
- Constants: UPPER_SNAKE_CASE (`API_BASE_URL.js`)

**Component Structure:**
```jsx
import React, { useState, useEffect } from 'react';
import { Box, Typography } from '@mui/material';

// 1. Component definition
function MyComponent({ prop1, prop2 }) {
  // 2. Hooks (useState, useEffect, etc.)
  const [state, setState] = useState(null);

  // 3. Event handlers
  const handleClick = () => {
    // ...
  };

  // 4. Render
  return (
    <Box>
      <Typography>{state}</Typography>
    </Box>
  );
}

export default MyComponent;
```

**Styling:**
- Use Material-UI `sx` prop for component-specific styles
- Use `theme.js` for global theming
- Follow the design system in `/design/questflow_ux_ui_design.md`

**Example:**
```jsx
<Box
  sx={{
    p: 3,                    // padding: theme.spacing(3)
    backgroundColor: 'background.paper',  // theme color
    borderRadius: 2          // theme.shape.borderRadius * 2
  }}
>
```

#### Python/Flask (When Implemented)

**File Naming:**
- Modules: snake_case (`user_service.py`, `quest_controller.py`)
- Classes: PascalCase (`UserService`, `QuestController`)

**Code Structure:**
```python
from flask import Flask, jsonify, request
from flask_jwt_extended import jwt_required, get_jwt_identity

@app.route('/api/quests', methods=['GET'])
@jwt_required()
def get_quests():
    """
    Get all quests for the current user.

    Returns:
        JSON response with quests array
    """
    user_id = get_jwt_identity()
    # Implementation
    return jsonify({'quests': []})
```

### Design System

**Reference:** `/design/questflow_ux_ui_design.md`

**Color Palette:**
```javascript
// In theme.js
primary: {
  main: '#6366F1',      // Indigo (primary actions)
  light: '#818CF8',
  dark: '#4F46E5',
},
secondary: {
  main: '#8B5CF6',      // Purple (secondary actions)
  light: '#A78BFA',
  dark: '#7C3AED',
},
success: {
  main: '#10B981',      // Green (quest completion)
},
warning: {
  main: '#F59E0B',      // Amber (caution)
},
error: {
  main: '#EF4444',      // Red (errors)
},
```

**Typography:**
- Headings: Poppins (weights: 600, 700)
- Body: Inter (weights: 400, 500, 600)
- Code/Monospace: Fira Code

**Spacing:**
- Base unit: 8px (Material-UI default)
- Common: 8, 16, 24, 32, 48px

### Routing

**Route Structure:**
```javascript
// In App.jsx
/                  → Dashboard (main landing)
/quests            → QuestJourney (quest visualization)
/tasks             → TaskManagement (task list)
/habits            → HabitBuilder (habit creation)
/narrative-studio  → NarrativeStudio (narrative editor)
/profile           → Profile (user settings)
```

### API Conventions (When Backend Implemented)

**Base URL:** `http://localhost:5000/api/`

**Endpoints (Planned):**
```
POST   /api/auth/register      # User registration
POST   /api/auth/login         # User login
GET    /api/users/me           # Get current user
PUT    /api/users/me           # Update current user

GET    /api/quests             # Get all quests
POST   /api/quests             # Create quest
GET    /api/quests/:id         # Get quest by ID
PUT    /api/quests/:id         # Update quest
DELETE /api/quests/:id         # Delete quest

GET    /api/tasks              # Get all tasks
POST   /api/tasks              # Create task
PUT    /api/tasks/:id          # Update task
DELETE /api/tasks/:id          # Delete task

GET    /api/habits             # Get all habits
POST   /api/habits             # Create habit
PUT    /api/habits/:id         # Update habit
```

**Request/Response Format:**
```json
{
  "success": true,
  "data": { /* payload */ },
  "message": "Optional message",
  "errors": []  // If success: false
}
```

---

## Development Workflows

### Git Workflow

**Branch Strategy:**
- `main` - Production-ready code
- `develop` - Integration branch for features
- `feature/*` - Feature branches (e.g., `feature/voice-journal`)
- `fix/*` - Bug fix branches
- `claude/*` - AI assistant work branches

**Commit Messages:**
```
feat: Add voice journal recording functionality
fix: Resolve sidebar navigation bug on mobile
docs: Update CLAUDE.md with API conventions
style: Format theme.js with Prettier
refactor: Simplify HabitBuilder component structure
test: Add unit tests for QuestService
```

**Standard Workflow:**
```bash
# Create feature branch
git checkout -b feature/new-feature

# Make changes, commit frequently
git add .
git commit -m "feat: Implement new feature"

# Push to remote
git push -u origin feature/new-feature

# Create PR, get review, merge to main
```

### Adding a New Page

**Example: Creating Dashboard.jsx**

1. **Create the file:**
   ```bash
   touch app_development/frontend/src/pages/Dashboard.jsx
   ```

2. **Implement the component:**
   ```jsx
   import React from 'react';
   import { Box, Typography, Grid } from '@mui/material';

   function Dashboard() {
     return (
       <Box>
         <Typography variant="h3" gutterBottom>
           Dashboard
         </Typography>
         <Grid container spacing={3}>
           {/* Dashboard widgets */}
         </Grid>
       </Box>
     );
   }

   export default Dashboard;
   ```

3. **Update App.jsx if needed:**
   ```jsx
   // Already imported, just verify the route exists
   <Route path="/" element={<Dashboard />} />
   ```

4. **Test the route:**
   ```bash
   npm run dev
   # Navigate to http://localhost:3000/
   ```

### Adding a New Component

**Example: Creating a QuestCard component**

1. **Create component file:**
   ```bash
   mkdir -p app_development/frontend/src/components/quests
   touch app_development/frontend/src/components/quests/QuestCard.jsx
   ```

2. **Implement:**
   ```jsx
   import React from 'react';
   import { Card, CardContent, Typography, Box } from '@mui/material';

   function QuestCard({ quest }) {
     return (
       <Card>
         <CardContent>
           <Typography variant="h6">{quest.title}</Typography>
           <Typography variant="body2">{quest.description}</Typography>
         </CardContent>
       </Card>
     );
   }

   export default QuestCard;
   ```

3. **Use in a page:**
   ```jsx
   import QuestCard from '../components/quests/QuestCard';

   function QuestJourney() {
     return (
       <Box>
         {quests.map(quest => (
           <QuestCard key={quest.id} quest={quest} />
         ))}
       </Box>
     );
   }
   ```

### Backend Development (When Started)

**Project Structure (Recommended):**
```
app_development/backend/
├── app/
│   ├── __init__.py           # Flask app factory
│   ├── config.py             # Configuration
│   ├── models/               # Database models
│   │   ├── user.py
│   │   ├── quest.py
│   │   └── task.py
│   ├── routes/               # API routes
│   │   ├── auth.py
│   │   ├── quests.py
│   │   └── tasks.py
│   ├── services/             # Business logic
│   │   ├── quest_service.py
│   │   └── ai_service.py
│   └── utils/                # Utilities
├── tests/                    # Test files
├── requirements.txt          # Python dependencies
└── run.py                    # Application entry point
```

**Running Backend (Future):**
```bash
cd app_development/backend

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run development server
flask run  # or python run.py
```

---

## Common Tasks

### 1. Fix the Broken Build

**Problem:** `package.json` is missing dependencies

**Solution:**
```bash
cd app_development/frontend

# Edit package.json to add dependencies:
```

```json
{
  "name": "questflow-frontend",
  "private": true,
  "version": "0.1.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "react-router-dom": "^6.20.0",
    "@mui/material": "^5.14.20",
    "@mui/icons-material": "^5.14.19",
    "@emotion/react": "^11.11.1",
    "@emotion/styled": "^11.11.0"
  },
  "devDependencies": {
    "@vitejs/plugin-react": "^4.2.1",
    "vite": "^5.0.8"
  }
}
```

```bash
npm install
npm run dev
```

### 2. Implement Missing Pages

**Priority Order:**
1. **Dashboard** - Main landing page (highest priority)
2. **TaskManagement** - Core task functionality
3. **QuestJourney** - Quest visualization
4. **Profile** - User settings

**Quick Placeholder Approach:**

Create `/app_development/frontend/src/pages/Dashboard.jsx`:
```jsx
import React from 'react';
import { Box, Typography, Alert } from '@mui/material';

function Dashboard() {
  return (
    <Box>
      <Typography variant="h3" gutterBottom>
        Dashboard
      </Typography>
      <Alert severity="info">
        Dashboard page under construction. Coming soon!
      </Alert>
    </Box>
  );
}

export default Dashboard;
```

Repeat for TaskManagement.jsx, QuestJourney.jsx, Profile.jsx.

### 3. Connect Frontend to Backend (Future)

**Example: Fetching Quests**

1. **Create API service:**
   ```javascript
   // app_development/frontend/src/services/api.js
   const API_BASE_URL = 'http://localhost:5000/api';

   export async function fetchQuests() {
     const response = await fetch(`${API_BASE_URL}/quests`, {
       headers: {
         'Authorization': `Bearer ${localStorage.getItem('token')}`
       }
     });
     return response.json();
   }
   ```

2. **Use in component:**
   ```jsx
   import { useEffect, useState } from 'react';
   import { fetchQuests } from '../services/api';

   function QuestJourney() {
     const [quests, setQuests] = useState([]);

     useEffect(() => {
       fetchQuests().then(data => setQuests(data.quests));
     }, []);

     return (/* render quests */);
   }
   ```

### 4. Update Theme/Design

**Location:** `/app_development/frontend/src/theme.js`

**Example: Change Primary Color**
```javascript
const theme = createTheme({
  palette: {
    primary: {
      main: '#6366F1',  // Change this value
    },
  },
});
```

**Always reference:** `/design/questflow_ux_ui_design.md` for design system specs.

### 5. Run Tests (When Implemented)

**Frontend:**
```bash
cd app_development/frontend
npm test                    # Run all tests
npm test -- --coverage      # With coverage
```

**Backend:**
```bash
cd app_development/backend
pytest                      # Run all tests
pytest --cov=app            # With coverage
```

---

## Important Context

### What Makes QuestFlow Different

When working on this project, keep in mind:

1. **Target Audience:** Users with ADHD/executive function challenges
   - Reduce cognitive load at every opportunity
   - Minimize steps to complete actions
   - Use clear, simple language
   - Provide immediate feedback

2. **Narrative-First Approach:**
   - Tasks are NOT just tasks - they're "quests" in a story
   - Use gamification language (XP, levels, quests, rewards)
   - Every feature should feel engaging, not just functional

3. **Energy-Based Design:**
   - Features should adapt to user's energy level
   - Low-energy mode: simpler tasks, less cognitive load
   - High-energy mode: complex tasks, creative work

4. **Accessibility is Critical:**
   - WCAG AA compliance minimum
   - Voice commands are a core feature, not a nice-to-have
   - Keyboard navigation must work everywhere
   - Color should never be the only indicator

### Design Principles (from `/design/`)

1. **Intuitive Navigation** - Users find features without tutorials
2. **Cognitive Load Reduction** - Minimize mental effort
3. **Visual Task Management** - Spatial organization of tasks
4. **Engaging Narrative Elements** - Story woven throughout
5. **Executive Function Support** - Friction reduction for task initiation
6. **Clear Progress Indicators** - Always show where users are
7. **Personalization** - Adapt to individual user needs

### Known Issues & Limitations

**Current Blockers:**
1. Missing dependencies prevent app from running
2. 4 pages referenced but not implemented (will cause import errors)
3. No backend = no data persistence
4. No authentication = no user accounts
5. No tests = no safety net for changes

**Technical Debt:**
1. No error boundaries in React
2. No loading states for async operations
3. No API error handling
4. Hardcoded values in components
5. No environment configuration (.env)

**See `UPDATES.md` for comprehensive technical debt inventory.**

### Project History

- **Started:** ~4-6 weeks ago (exact date unknown)
- **Phase 1-2 (Planning):** Completed - extensive research and design
- **Phase 3 (Branding):** Not started
- **Phase 4 (Development):** ~15% complete - frontend only
- **Phase 5 (Deployment):** Not started
- **Phase 6 (Documentation):** Partially complete

**Key Decision:** Selected QuestFlow from 3 concepts based on:
- Strong alignment with founder's skills (game design, storytelling)
- Market gap for ADHD-focused productivity tools
- Balanced technical complexity for timeline

**Resources Available:**
- $2300 in GCP credits (unused)
- 4-6 week development timeline (likely exceeded)

---

## Troubleshooting

### App Won't Start

**Error:** `Cannot find module 'react'` or similar

**Solution:** Fix package.json (see "Fix the Broken Build" above)

---

### Import Errors for Pages

**Error:** `Cannot find module './pages/Dashboard'`

**Solution:** Create missing page files (Dashboard, QuestJourney, TaskManagement, Profile)

---

### Backend Connection Fails

**Error:** `Failed to fetch` or `Network error`

**Solution:**
1. Verify backend is running: `curl http://localhost:5000/api/health`
2. Check CORS configuration in Flask
3. Verify proxy in `vite.config.js`:
   ```javascript
   server: {
     proxy: {
       '/api': 'http://localhost:5000'
     }
   }
   ```

---

### Styling Doesn't Match Design

**Solution:**
1. Check `/design/questflow_ux_ui_design.md` for correct values
2. Verify theme.js matches design system
3. Use MUI theme values instead of hardcoded CSS

---

### MongoDB Connection Issues (Future)

**Solution:**
1. Check MongoDB is running: `mongosh` or check MongoDB Atlas
2. Verify connection string in `.env`
3. Check network access in MongoDB Atlas (whitelist IP)

---

## Resources

### Documentation

**In This Repository:**
- `/UPDATES.md` - Current status, what's working/not working
- `/README.md` - Project overview
- `/design/questflow_ux_ui_design.md` - Complete design system
- `/technical_roadmap/questflow_technical_roadmap.md` - Architecture
- `/implementation_guide/mcp_n8n_implementation.md` - MCP integration
- `/documentation/testing_validation_protocols.md` - Testing strategy

**External:**
- [React Docs](https://react.dev/)
- [Material-UI Docs](https://mui.com/)
- [Vite Docs](https://vitejs.dev/)
- [Flask Docs](https://flask.palletsprojects.com/)
- [MongoDB Docs](https://www.mongodb.com/docs/)

### Design Resources

**Color Palette:** See `/design/questflow_ux_ui_design.md` or `theme.js`
**Typography:** Poppins (headings), Inter (body)
**Icons:** Material Icons (`@mui/icons-material`)
**Spacing:** 8px base unit (Material-UI default)

### Development Tools

**Frontend:**
- React DevTools (browser extension)
- Redux DevTools (when Redux is added)
- Vite HMR (fast refresh built-in)

**Backend:**
- Flask Debug Toolbar (for development)
- MongoDB Compass (database GUI)
- Postman/Insomnia (API testing)

---

## Quick Command Reference

### Frontend Commands

```bash
cd app_development/frontend

# Install dependencies
npm install

# Development
npm run dev          # Start dev server (localhost:3000)
npm run build        # Build for production
npm run preview      # Preview production build

# Linting/Formatting (when configured)
npm run lint         # Run ESLint
npm run format       # Run Prettier
```

### Backend Commands (Future)

```bash
cd app_development/backend

# Setup
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Development
flask run            # Start dev server (localhost:5000)
python run.py        # Alternative start command

# Database
flask db init        # Initialize migrations
flask db migrate     # Create migration
flask db upgrade     # Apply migration

# Testing
pytest               # Run tests
pytest --cov=app     # Run with coverage
```

### Git Commands

```bash
# Status
git status
git log --oneline

# Branching
git checkout -b feature/new-feature
git checkout main

# Committing
git add .
git commit -m "feat: Add new feature"
git push -u origin feature/new-feature

# Updating
git pull origin main
git fetch --all
```

---

## For AI Assistants: Best Practices

### When Helping with QuestFlow

1. **Always check UPDATES.md first** - Understand current state
2. **Reference design system** - Check `/design/` for UI guidelines
3. **Follow conventions** - Use established patterns in existing code
4. **Consider ADHD users** - Simplify, reduce cognitive load
5. **Check technical roadmap** - Verify approach aligns with architecture

### Common Requests & How to Handle

**"Make the app work"**
→ Start with fixing package.json, then create missing pages

**"Add a new feature"**
→ Check if it's in technical roadmap, follow existing patterns, update docs

**"Fix a bug"**
→ Reproduce, identify root cause, fix, add test to prevent regression

**"Improve performance"**
→ Profile first, optimize based on data, maintain readability

**"Deploy the app"**
→ Check if backend exists, create Docker setup, deploy to GCP

### Code Generation Guidelines

**DO:**
- Use existing patterns from codebase
- Follow Material-UI best practices
- Add comments for complex logic
- Use TypeScript types if project migrates
- Consider mobile responsiveness

**DON'T:**
- Introduce new libraries without justification
- Violate design system (colors, spacing, typography)
- Add features not in roadmap without discussion
- Ignore accessibility requirements
- Skip error handling

### When Uncertain

1. **Check existing code** - Look for similar implementations
2. **Reference docs** - Design system, technical roadmap
3. **Ask clarifying questions** - Better than making assumptions
4. **Suggest options** - Present tradeoffs for user to decide
5. **Document decisions** - Update CLAUDE.md if needed

---

## Changelog

**November 17, 2025** - Initial CLAUDE.md creation
- Comprehensive codebase overview
- Development workflows documented
- Common tasks and troubleshooting added
- AI assistant guidelines established

---

## Contributing to This Document

This document should evolve with the project. When making significant changes:

1. **Update the "Last Updated" date** at the top
2. **Add entry to Changelog** describing changes
3. **Keep it accurate** - Reflect current state, not aspirational
4. **Be concise** - Link to other docs for details
5. **Test instructions** - Ensure commands actually work

**This document is for AI assistants, by AI assistants.** Keep it practical and actionable.

---

*For project status and recent updates, see `UPDATES.md`*
*For user-facing documentation, see `README.md`*
*For design specifications, see `/design/questflow_ux_ui_design.md`*
*For technical architecture, see `/technical_roadmap/questflow_technical_roadmap.md`*
