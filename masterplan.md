# Campus Safety Network

## One sentence

A real-time campus walking network where students can walk together, report hazards with photos, automatically notify the correct authority through EAISIER, and dynamically reroute everyone away from danger using a safety-aware routing engine.

---

# Core Concept

Traditional navigation optimizes for speed.

This application optimizes for **safety**.

When a student reports an incident:

1. The report is sent to the correct authority through EAISIER.
2. The incident is converted into a geographic danger zone.
3. Active student routes are checked against the danger zone.
4. Valhalla routing recalculates safer paths.
5. Nearby students receive real-time route updates.

---

# Tech Stack

## Frontend

- Next.js
- TypeScript
- TailwindCSS
- shadcn/ui
- MapLibre GL JS or Mapbox GL JS for map rendering

## Backend

- Supabase
    - Authentication
    - PostgreSQL database
    - Realtime subscriptions
    - Storage for images

## Routing

Use **Valhalla Routing Engine**.

Purpose:

- Generate walking routes
- Support custom routing costs
- Avoid reported danger zones
- Recalculate routes dynamically

## External Services

- Google OAuth for student login
- EAISIER API for authority reporting
- OpenStreetMap data through Valhalla

---

# System Architecture

```
Student
   |
   |
Create Walk / Report Incident
   |
   |
Supabase Backend
   |
   |
   +----------------+
   |                |
   ↓                ↓

EAISIER          Safety Engine
(authorities)         |
                      |
                      ↓
                 Valhalla Routing
                      |
                      ↓
              New Safe Route
                      |
                      ↓
             Supabase Realtime
                      |
                      ↓
              Other Students
```

---

# Team Responsibilities

## Person 1 — Backend / Integration Lead

Own:

- Repository setup
- Database schema
- Supabase configuration
- API endpoints
- Deployment
- Integration between systems

Tasks:

- Create database tables
- Create realtime channels
- Manage environment variables
- Merge other branches

---

## Person 2 — Valhalla Routing Engineer

Own the core technical feature.

Tasks:

- Setup Valhalla locally or through hosted instance
- Generate walking routes
- Convert incidents into danger polygons
- Implement safety-aware routing

Routing flow:

```
User start
    +
Destination
    |
    ↓

Valhalla route request

    +
    
Danger polygons

    |
    ↓

Safe route
```

Example:

Normal routing:

```
cost = distance + time
```

Safety routing:

```
cost =
distance
+
time
+
incident_penalty
```

The goal is for reported unsafe areas to become expensive and automatically avoided.

---

## Person 3 — Incident Reporting + EAISIER Integration

Own:

- Report creation
- Photo upload
- Incident database
- Authority submission

Report fields:

- Image
- Description
- Category
- Location
- Timestamp

Categories:

- Harassment
- Suspicious activity
- Medical emergency
- Unsafe infrastructure
- Lighting issue
- Other

When submitted:

1. Save incident.
2. Upload photo.
3. Send report to EAISIER.
4. Trigger realtime incident event.

---

## Person 4 — Matching + Realtime Walking Groups

Own:

- Create walking trips
- Match students
- Track active walks

Matching algorithm:

Input:

```
User A:
start
destination
departure time


User B:
start
destination
departure time
```

Match if:

- route overlap > threshold
- departure time within range

Output:

- walking group
- meetup location
- shared route

---

## Person 5 — Frontend / Product Design

Own:

- User interface
- Map experience
- Demo polish

Pages:

Landing page

Features:
- Login
- Safety explanation
- Start walking button

Dashboard:

Contains:
- Live map
- Current route
- Walking group
- Incident markers

Report page:

- Camera/photo upload
- Description
- Submit button

Admin dashboard:

- Live incidents
- Active routes
- Reroutes

---

# Database Schema

## Users

```
id
name
email
avatar
created_at
```

---

## Trips

```
id
user_id
start_lat
start_lng
destination_lat
destination_lng
route_geometry
departure_time
status
```

---

## Walking Groups

```
id
created_at
```

---

## Group Members

```
id
group_id
user_id
```

---

## Incidents

```
id
user_id
category
description
image_url
latitude
longitude
severity
created_at
status
```

---

## Danger Zones

```
id
incident_id
polygon_geometry
radius
expires_at
```

---

## Route Updates

```
id
user_id
incident_id
new_route_geometry
created_at
```

---

# Realtime Events

Supabase channels:

```
incident_created

route_updated

group_joined

location_updated
```

---

# AI Features (Optional)

Only implement after MVP.

## AI Incident Understanding

Input:

> "There are people fighting near the library."

Output:

```
category:
violence

severity:
high

summary:
Potential physical altercation near library entrance
```

---

## Duplicate Report Detection

Combine:

```
Report 1:
"Broken glass outside engineering"

Report 2:
"Glass everywhere near engineering"
```

Into:

```
Single incident:
Broken glass near engineering
Reports: 2
```

---

## Risk Prediction

Estimate:

- danger radius
- expiration time

Example:

```
Active for:
45 minutes

Radius:
150 meters
```

---

# Demo Flow

1. Student A logs in.

2. Student A creates a walk.

3. Students B and C join through matching.

4. All users appear on live map.

5. Student B reports:

"Suspicious activity near library."

Uploads photo.

6. Report is sent to EAISIER.

7. Backend creates danger polygon.

8. Valhalla receives:

```
start:
student location

destination:
destination

avoid:
danger polygon
```

9. Valhalla returns safer route.

10. Supabase broadcasts:

```
route_updated
```

11. Other students see:

> "Your route changed due to a reported safety issue."

12. Admin dashboard shows incident and affected routes.

---

# Development Priorities

## Must Have

1. Authentication
2. Map display
3. Walking group creation
4. Incident reporting
5. EAISIER submission
6. Valhalla route generation
7. Dynamic reroute demo

## Nice To Have

- AI classification
- Push notifications
- Heat maps
- Risk prediction
- Historical safety analysis

---

# Success Criteria

The final demo should prove:

A single student's report can immediately improve safety for everyone nearby.

The core innovation is not reporting. Authorities already receive reports.

The innovation is turning community reports into a live routing signal that changes how people move through campus.