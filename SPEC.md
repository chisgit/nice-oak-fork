# bball-coach Product Spec

## Overview

`bball-coach` is a basketball team management and coaching app for planning practices, tracking player development, managing games, and keeping team operations organized.

## Users

- Head coach
- Assistant coach
- Player
- Parent or guardian
- Team admin

## MVP Goals

- Give coaches one place to manage roster, schedule, practices, and games.
- Make game-day stat tracking fast enough to use from a phone or tablet.
- Help coaches review player progress and make lineup decisions.
- Keep players and families informed without exposing private coaching notes.

## Core Workflows

### Roster Management

- Add, edit, archive, and view players.
- Track jersey number, position, grade/age group, contact info, and availability.
- Store coach-only notes per player.

### Practice Planning

- Create practice plans from timed blocks.
- Add drills, goals, coaching points, and required equipment.
- Reuse previous practice plans.
- Export or print a practice plan.

### Drill Library

- Create drills with name, category, duration, setup, instructions, and focus skills.
- Filter drills by skill area, age level, and intensity.
- Mark favorite drills for quick planning.

### Game Management

- Create games with opponent, date, location, and roster.
- Track live stats: points, rebounds, assists, steals, blocks, turnovers, fouls, and minutes.
- Track shot locations for shot charts.
- Record timeouts, substitutions, and lineup notes.

### Player Development

- Define player goals.
- Track skill ratings and progress notes over time.
- Attach feedback after practices or games.
- Separate coach-only notes from player-facing feedback.

### Team Operations

- Manage schedule for practices, games, and team events.
- Track attendance and availability.
- Send team announcements.
- Share files or links with players and families.

## Analytics

- Player totals and per-game averages.
- Shooting percentage and shot chart summaries.
- Minutes played.
- Turnovers and fouls.
- Lineup performance.
- Attendance trends.

## Permissions

- Coaches can create and edit all team data.
- Assistant coaches can be granted full or limited edit access.
- Players can view schedules, feedback, goals, and selected stats.
- Parents can view schedule, announcements, availability, and player-specific updates.
- Coach-only notes are never visible to players or parents.

## Primary Screens

- Dashboard
- Roster
- Player profile
- Schedule
- Practice planner
- Drill library
- Game setup
- Live game tracker
- Game recap
- Analytics
- Messages or announcements
- Team settings

## MVP Acceptance Criteria

- A coach can create a team and add players.
- A coach can schedule practices and games.
- A coach can build a practice plan with timed drill blocks.
- A coach can track core stats during a game.
- A coach can view a post-game player and team summary.
- A coach can add player goals and progress notes.
- Players and parents only see information allowed by their role.

## Later Features

- Video upload and tagged clips.
- AI-generated practice plans.
- Opponent scouting reports.
- Advanced lineup optimization.
- Wearable or external stat integrations.
- Offline-first game tracking.
- Multi-team organization support.
