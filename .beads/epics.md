## E1: Project Foundation

type: epic
priority: P0
labels: sprint-1, foundation

Monorepo setup, CI/CD, dev environment.

**Success Criteria:**
- Monorepo builds and lints cleanly
- CI passes on all commits
- API deployed to Railway
- Mobile app runs on iOS/Android simulators
- Rate limiting active

---

## E2: Authentication & Users

type: epic
priority: P0
labels: sprint-1, sprint-2, auth

Supabase auth, user accounts, family creation.

**Success Criteria:**
- User can sign up/login with email/password
- User can sign in with Apple/Google
- Session persists across app restarts
- RLS policies active

---

## E3: Family Profile

type: epic
priority: P0
labels: sprint-2, family

Family members, allergies, dietary restrictions CRUD.

**Success Criteria:**
- User completes onboarding in < 5 minutes
- All family data persisted correctly and encrypted
- Can view/edit family profile after onboarding

---

## E4: Voice Pipeline

type: epic
priority: P0
labels: sprint-2, sprint-3, voice

Push-to-talk → STT → text display → TTS.

**Success Criteria:**
- User taps mic, speaks, releases, sees transcription
- TTS plays response audio
- Performance < 3s under load
- Errors handled gracefully

---

## E5: AI Integration

type: epic
priority: P0
labels: sprint-3, sprint-4, ai

Claude API, context injection, response generation.

**Success Criteria:**
- Claude responds with family-aware context
- Streaming provides fast feedback
- Prompt injection prevented
- Cost tracking active

---

## E6: Safety System

type: epic
priority: P0
labels: sprint-4, safety, critical

Deterministic allergen validation, audit logging.

**Success Criteria:**
- Critical allergens NEVER appear for allergic users
- All red team tests blocked (100%)
- Audit logs immutable

---

## E7: Meal Planning Skill

type: epic
priority: P1
labels: sprint-5, skill, meal

Full meal planning feature with safety integration.

**Success Criteria:**
- Week of meals generated with variety
- Shopping list consolidated
- Safety system active on all meals

---

## E8: Task System & Async

type: epic
priority: P0
labels: sprint-5, sprint-6, async

Background jobs, progress states, notifications.

**Success Criteria:**
- Tasks process in background
- Progress visible in real-time
- Push notifications work
- Worker crashes recovered

---

## E9: Schedule Skill

type: epic
priority: P1
labels: sprint-6, sprint-7, skill, schedule

Calendar integration, schedule analysis.

**Success Criteria:**
- Google Calendar connects
- Free times correctly identified
- Token refresh handled

---

## E10: Trip Planning Skill

type: epic
priority: P1
labels: sprint-7, skill, trip

Research, itinerary generation.

**Success Criteria:**
- Destinations respect constraints
- Itinerary renders correctly
- Budget awareness works

---

## E11: Offline & Caching

type: epic
priority: P1
labels: sprint-7, sprint-8, offline

Offline queue, cached results.

**Success Criteria:**
- Cached results viewable offline
- Requests queued offline, processed on reconnect
- Local storage encrypted

---

## E12: Accessibility

type: epic
priority: P1
labels: sprint-8, a11y

Screen reader, text alternatives, a11y audit.

**Success Criteria:**
- VoiceOver/TalkBack full navigation
- Text alternatives for all audio
- Accessibility audit passes

---

## E13: Analytics

type: epic
priority: P1
labels: sprint-4, sprint-6, sprint-8, analytics

PostHog setup, event tracking, dashboard.

**Success Criteria:**
- All defined events tracked
- User journey visible
- Dashboard shows KPIs

---

## E14: Polish & Launch Prep

type: epic
priority: P0
labels: sprint-9, launch

Bug fixes, performance, legal, beta deploy.

**Success Criteria:**
- Performance targets met
- Legal requirements satisfied
- Security review passed (OWASP)
- App store builds submitted

---

## E15: History & Results

type: epic
priority: P1
labels: sprint-8, history

History screen, search, retry functionality.

**Success Criteria:**
- History renders with pagination
- Search and filter work
- Retry failed requests works
