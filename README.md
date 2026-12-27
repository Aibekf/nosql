# Fitness Club and Tracker — NoSQL Data Model (Assignment 3)

MongoDB data modeling deliverables for Advanced Databases.

**Authors:**
- Zhenisbekuly Aibek, SE2522
- Makhanbetali Yerassyl, SE2522

## Repository Structure

```text
.
├── docs/
│   └── a3/
│       ├── erd.png
│       └── crd.png
├── data/
│   └── samples/
│       ├── members.json
│       ├── trainers.json
│       ├── plans.json
│       ├── workouts.json
│       └── daily_activity.json
└── README.md
```

## Diagrams

- `docs/a3/erd.png` — Conceptual Entity-Relationship Diagram (7 entities, 8 relationships)
- `docs/a3/crd.png` — MongoDB Collection Relationship Diagram (arrows point from the referencing collection to the referenced one; embedded subdocuments and arrays are shown inside each collection)

## Sample Collections

- `members` — Embedded `membership` subdocument and `enrolledPlanIds` references
- `trainers` — Trainer profiles and specialties
- `plans` — Extended reference to `trainer` and embedded `exercises` array
- `workouts` — Extended reference to `trainer`, `planId`, and `participantIds` references
- `daily_activity` — Daily bucket pattern with computed `summary` and `entries` array   
