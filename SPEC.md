# FamilyHelper Product Specification

## Executive Summary

FamilyHelper is a voice-first AI agent for mainstream families. It productizes what tech-savvy parents are hacking together with Mac Minis, Obsidian, and OpenClaw into an out-of-the-box cloud SaaS.

**Core value proposition:** A family-specialized AI assistant that knows your family (names, ages, allergies, preferences) and helps with logistics—meal planning, scheduling, and trip planning—via natural voice interaction.

---

## Product Vision

### The Problem
Parents on Twitter/X are building DIY "parent helper" AI agents using cobbled-together stacks (Mac Mini + Obsidian + OpenClaw). They're getting value, but the setup is inaccessible to mainstream (non-technical) families.

### The Opportunity
Productize this pattern into a consumer-grade, privacy-conscious AI agent that any family can use out of the box.

### Positioning
**Competition:** ChatGPT, Claude, and other AI chatbots
**Differentiation:**
- Family-specialized context and memory (not generic)
- Voice-first interaction (not chat-first)
- Persistent knowledge of your family (not stateless)
- Privacy-conscious with documented data controls (see Privacy Architecture)

---

## Target User

**Primary persona:** Mainstream parents
- Non-technical—would never set up a Mac Mini AI stack
- Wants AI help with family logistics
- Privacy-conscious (especially regarding kids' data)
- Comfortable with smartphone apps and voice assistants

**V1 users:** Parents only (no teen/child profiles)

---

## Core Interaction Model

### Voice-First, App-Delivered

```
Parent speaks → Agent processes → Push notification → Review in app
```

1. **Voice initiation:** Parent opens app, taps push-to-talk button, speaks request
2. **Async processing:** Agent works on task (may take seconds to minutes)
3. **Notification:** Push notification when complete (with fallback delivery)
4. **Review:** Tap to see detailed results in app

### Example Flow

> **Parent:** [taps mic] "Plan dinners for next week. We have chicken in the freezer and Mia has soccer on Tuesday and Thursday."
>
> **Agent:** "Got it. I'll plan your week with chicken and work around soccer nights."
>
> *[App shows: "Working on your meal plan..." with progress indicator]*
>
> *[2 minutes later, push notification: "Your meal plan is ready"]*
>
> **App shows:** 7-day meal plan with shopping list, noting quick meals on soccer nights

### Why This Model

- **Voice for input:** Fast, natural, hands-free while cooking/driving
- **App for output:** Complex results (meal plans, itineraries) need visual review
- **Async:** Agent can take time to do quality work vs. instant but shallow responses
- **Push-to-talk:** Simpler than wake word detection, more private

### Task States & Progress (Addressing Async UX)

Every request goes through defined states with clear user feedback:

| State | User Sees | Actions Available |
|-------|-----------|-------------------|
| **Recording** | Waveform animation, "Listening..." | Tap to stop |
| **Processing** | Spinner, "Understanding your request..." | Cancel |
| **Working** | Progress card, estimated time, "Planning your meals..." | Cancel, view partial |
| **Complete** | Push notification + in-app card | View result, share |
| **Failed** | Error message with reason | Retry, edit request, contact support |

**Timeout handling:**
- Tasks timeout after 5 minutes with user notification
- Partial results saved and shown where possible
- Retry button with option to simplify request

### Result Delivery (Multi-Channel)

Push notifications are unreliable. We use multiple channels:

1. **Primary:** Push notification (Expo Push)
2. **Fallback 1:** In-app inbox with badge count (polled on app open + background fetch)
3. **Fallback 2:** Email digest (optional, for users who enable it)

If push fails, user sees result on next app open via inbox polling.

---

## V1 Skill Areas

### 1. Grocery & Meal Planning

**What it does:**
- Generates weekly meal ideas based on family preferences, dietary restrictions, what's in stock
- Creates consolidated shopping lists
- Considers schedule constraints (quick meals on busy nights)

**V1 scope:**
- Meal ideas + shopping lists (NOT full recipes—add in V2)
- Respects allergies and dietary restrictions (deterministic safety system)
- Export list to notes/reminders app

**Example prompts:**
- "Plan meals for the week"
- "We're having guests Saturday, suggest something impressive but not too hard"
- "What can I make with salmon, rice, and broccoli?"

### 2. Family Scheduling

**What it does:**
- Coordinates family calendars
- Suggests activity times that work for everyone
- Sends reminders

**V1 scope:**
- Import from Google/Apple Calendar (read-only)
- Identify conflicts and free windows
- Generate shareable schedule summaries
- Output-only (doesn't write to calendars in V1)

**Example prompts:**
- "When can we all do a family dinner this week?"
- "Find a 2-hour window for a dentist appointment for Jake"
- "What's our schedule looking like for the weekend?"

### 3. Trip & Event Planning

**What it does:**
- Researches destinations based on family constraints
- Compares options (hotels, activities)
- Builds itineraries

**V1 scope:**
- Research and recommendations
- Generates detailed itineraries as documents
- Output-only (doesn't book anything)

**Example prompts:**
- "Plan a spring break trip somewhere warm, budget $5k, kid-friendly"
- "What should we do for Emma's 10th birthday?"
- "Find hiking spots within 2 hours of home"

---

## Family Knowledge Base

### What We Store (V1)

Structured family profile collected during onboarding:

| Field | Example | Purpose |
|-------|---------|---------|
| Family members | Mom (Sarah), Dad (Mike), Mia (12), Jake (8) | Personalization |
| Dietary restrictions | Vegetarian (Sarah), No shellfish (Jake) | Meal planning |
| Allergies (critical) | Peanut allergy (Jake) | Safety hard-blocks |
| Preferences | Likes: Italian, Mexican. Dislikes: Spicy | Recommendations |

### How Context Grows

**Combination approach:**
1. **Light onboarding:** 5-minute setup wizard captures basics
2. **Conversational learning:** Agent remembers from interactions ("Jake has soccer Tuesdays" → stored)
3. **Optional integrations:** Connect calendars to infer schedules

---

## Privacy Architecture

> **Note:** We are "privacy-conscious" not "privacy-first." Full privacy-first would require on-device AI, which isn't feasible for V1. We are transparent about what data flows where.

### Data Flow Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                         USER'S DEVICE                                │
│  ┌─────────────┐                                                     │
│  │ Voice Input │──────────────────────────────────────┐              │
│  └─────────────┘                                      │              │
│         │                                             │              │
│         ▼                                             │              │
│  ┌─────────────────┐     ┌─────────────────┐          │              │
│  │ Local Cache     │     │ Offline Queue   │          │              │
│  │ (past results)  │     │ (pending reqs)  │          │              │
│  └─────────────────┘     └─────────────────┘          │              │
└───────────────────────────────────────────────────────│──────────────┘
                                                        │
                                                        ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      OUR BACKEND (Railway/Supabase)                  │
│  ┌─────────────────┐     ┌─────────────────┐     ┌────────────────┐ │
│  │ Auth & Users    │     │ Family Profiles │     │ Audit Logs     │ │
│  │ (Supabase Auth) │     │ (encrypted PG)  │     │ (immutable)    │ │
│  └─────────────────┘     └─────────────────┘     └────────────────┘ │
│                                 │                                    │
│                                 │ Context (with PII)                 │
│                                 ▼                                    │
│                    ┌─────────────────────────┐                       │
│                    │ LLM Request Builder     │                       │
│                    │ - Adds family context   │                       │
│                    │ - NO unnecessary PII    │                       │
│                    └───────────┬─────────────┘                       │
└────────────────────────────────│─────────────────────────────────────┘
                                 │
                    ┌────────────┴────────────┐
                    ▼                         ▼
        ┌─────────────────┐       ┌─────────────────┐
        │  Deepgram STT   │       │  Anthropic API  │
        │  (audio → text) │       │  (Claude)       │
        └─────────────────┘       └─────────────────┘
                                          │
                                          ▼
                              ┌─────────────────────┐
                              │ Deterministic       │
                              │ Safety Validator    │
                              │ (allergen checking) │
                              └─────────────────────┘
                                          │
                                          ▼
                              ┌─────────────────────┐
                              │  ElevenLabs TTS     │
                              │  (text → audio)     │
                              └─────────────────────┘
```

### What Data Goes Where

| Data Type | Storage | Third-Party Exposure | Retention |
|-----------|---------|---------------------|-----------|
| Voice audio | Never stored | Deepgram (transient, not trained) | Discarded after transcription |
| Transcribed text | Our database | Anthropic (per their API terms) | 90 days, then deleted |
| Family profile | Our database (encrypted) | Included in LLM prompts | Until user deletes |
| Conversation history | Our database | None (summaries only to LLM) | 90 days |
| Allergen data | Our database | Included in LLM prompts | Until user deletes |

### Third-Party Data Commitments

| Provider | DPA Status | Training Policy | Notes |
|----------|------------|-----------------|-------|
| **Anthropic** | Enterprise DPA required | API data not used for training | Must use paid API tier |
| **Deepgram** | Enterprise DPA available | Does not train on customer audio | Standard terms sufficient |
| **ElevenLabs** | Enterprise plan needed | Does not retain audio | Must verify enterprise terms |
| **Supabase** | SOC2, HIPAA-ready | Infrastructure only | No data access |

**V1 requirement:** Sign DPAs with Anthropic and verify terms with Deepgram/ElevenLabs before launch.

### Privacy Controls (User-Facing)

- **View all data:** User can see everything stored about their family
- **Edit/delete:** Remove any stored information
- **Export:** Download all data (GDPR compliance)
- **Account deletion:** Full purge with confirmation

### Honest Privacy Statement

> "FamilyHelper processes your requests using AI services from Anthropic, Deepgram, and ElevenLabs. Your family information is shared with these services to provide personalized responses. We have data processing agreements ensuring your data is not used to train AI models. All data is encrypted and you can delete it anytime."

---

## Safety Architecture

### Deterministic Allergen Safety (Critical System)

> **Design principle:** Never rely solely on LLM output for allergen safety. LLMs hallucinate. Use deterministic validation.

#### Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                     MEAL SUGGESTION FLOW                             │
│                                                                      │
│  ┌─────────────┐     ┌─────────────────┐     ┌────────────────────┐ │
│  │ User Request│────▶│ Claude generates│────▶│ SAFETY VALIDATOR   │ │
│  │             │     │ meal suggestions│     │ (deterministic)    │ │
│  └─────────────┘     └─────────────────┘     └─────────┬──────────┘ │
│                                                        │            │
│                              ┌─────────────────────────┼────────────┤
│                              │                         │            │
│                              ▼                         ▼            │
│                    ┌─────────────────┐     ┌─────────────────┐     │
│                    │ PASS: No        │     │ FAIL: Contains  │     │
│                    │ allergens found │     │ known allergen  │     │
│                    └────────┬────────┘     └────────┬────────┘     │
│                             │                       │               │
│                             ▼                       ▼               │
│                    ┌─────────────────┐     ┌─────────────────┐     │
│                    │ Show to user    │     │ BLOCK + regenerate│    │
│                    │                 │     │ with explicit     │    │
│                    │                 │     │ exclusion         │    │
│                    └─────────────────┘     └─────────────────┘     │
└─────────────────────────────────────────────────────────────────────┘
```

#### Allergen Database

Maintain a structured database of:
- **Common allergens:** Peanuts, tree nuts, shellfish, dairy, eggs, wheat, soy, fish, sesame
- **Allergen aliases:** "groundnut" = peanut, "prawns" = shellfish
- **Cross-contamination risks:** Tree nuts flagged for peanut allergies
- **Ingredient mappings:** Common foods → allergens they contain

#### Validation Rules

```typescript
interface AllergenCheck {
  mealSuggestion: string;
  familyAllergens: Allergy[];

  // Returns: { safe: boolean, violations: string[], warnings: string[] }
}

// Rule engine (NOT LLM-based):
// 1. Extract ingredients from suggestion (keyword matching + structured parsing)
// 2. Check each ingredient against allergen database
// 3. Check aliases and cross-contamination
// 4. Return violations (hard block) and warnings (user confirmation needed)
```

#### Layered Response

| Severity | Family Profile | System Behavior |
|----------|----------------|-----------------|
| **Critical allergy** | Peanut allergy (Jake) | HARD BLOCK: Never show meals containing peanuts. Regenerate. |
| **Cross-reactive** | Peanut allergy → tree nuts | WARNING: "This contains almonds. Jake has a peanut allergy—some people react to tree nuts too. Include this meal?" |
| **Dietary restriction** | Vegetarian (Sarah) | SOFT FILTER: Exclude by default, but user can override |

#### Testing Requirements

- **Unit tests:** Every allergen in database has test cases
- **Integration tests:** LLM outputs are validated against known-bad suggestions
- **Regression tests:** Historical violations are re-checked on every deploy
- **Red team testing:** Before launch, deliberately try to get allergen violations through

### Per-Category Disclaimers

- **Health/safety topics:** Clear disclaimers ("Not a substitute for medical advice")
- **Logistics:** No disclaimers needed (meal plans, schedules, trip ideas)

### Audit Trail

Every safety-related decision is logged:

```typescript
interface SafetyAuditLog {
  id: string;
  familyId: string;
  timestamp: Date;
  requestId: string;
  action: 'blocked' | 'warning_shown' | 'user_confirmed' | 'user_rejected';
  allergen: string;
  mealSuggestion: string;
  reason: string;
}
```

Logs are immutable and retained for 2 years for liability protection.

---

## User Experience

### Onboarding (First Launch)

1. **Account creation:** Email/password or Sign in with Apple/Google
2. **Family basics:** "Tell us about your family" — add members, ages
3. **Dietary info:** Restrictions, allergies, preferences (with severity levels)
4. **Calendar connect:** Optional Google/Apple Calendar integration
5. **First task:** Guided first voice request

Target: Complete in under 5 minutes

### Main App Screens

#### Home
- Push-to-talk button (prominent)
- **Active tasks section:** Shows in-progress requests with status
- Recent results feed (cards for completed tasks)
- Quick actions ("Plan meals," "Check schedule," "Plan trip")

#### Inbox (New)
- All completed and pending results
- Badge count for unread items
- Serves as fallback when push notifications fail

#### Family Profile
- View/edit family members
- Manage dietary restrictions and allergies (with severity)
- Preference settings
- **Privacy controls:** View/export/delete data

#### Results Detail
- Full output from agent (meal plan, itinerary, etc.)
- **Allergen indicators:** Visual badges for any flagged items
- Share/export options
- Feedback ("This was helpful" / "This missed the mark")

#### History
- Past requests and results
- Search/filter
- Retry failed requests

### Accessibility (V1 Requirements)

Voice-first doesn't mean voice-only. Accessibility requirements:

| Feature | Implementation |
|---------|----------------|
| **Screen reader support** | Full VoiceOver/TalkBack compatibility |
| **Text alternatives** | All TTS responses also shown as text |
| **Captions** | Visual transcript of voice interactions |
| **High contrast** | Support system accessibility settings |
| **Motor accessibility** | Large tap targets, no time-limited interactions |
| **Non-voice fallback** | Text input always available as alternative |

### Offline / Degraded Mode

| Scenario | Behavior |
|----------|----------|
| **Fully offline** | Show cached past results, queue new requests, display "Offline" banner |
| **Slow connection** | Show progress, extend timeouts, warn user |
| **API failure** | Graceful error, retry with backoff, notify user |

Queued requests sync when connection returns. User sees pending items in Inbox.

---

## Technical Architecture

### Recommended Stack

Given solo founder + full-stack background + need for speed:

**Frontend:**
- **React Native** (Expo) — Cross-platform mobile, good for solo dev
- TypeScript for type safety

**Backend:**
- **Node.js** with TypeScript — Same language as frontend, faster development
- **PostgreSQL** — Relational data (family profiles, history)
- **Redis** — Session management, rate limiting, job queues

**Infrastructure:**
- **Railway** — Simple deployment, scales automatically
- **Supabase** — Postgres + auth + realtime (faster than building from scratch)

**AI/Voice:**
- **Anthropic Claude API** — Primary LLM (Claude 3.5 Sonnet for cost/quality balance)
- **Deepgram** — Speech-to-text (better latency than Whisper)
- **ElevenLabs** — Text-to-speech for voice responses

**Background Jobs:**
- **BullMQ** (Redis-backed) — For async task processing

**Push Notifications:**
- **Expo Push Notifications** — Primary delivery
- **Polling fallback** — Background fetch for inbox sync

**Analytics:**
- **PostHog** or **Mixpanel** — Event tracking (self-hosted PostHog for privacy)

### Architecture Diagram

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   Mobile App    │────▶│    API Server   │────▶│   Claude API    │
│  (React Native) │◀────│    (Node.js)    │◀────│   (Anthropic)   │
└─────────────────┘     └─────────────────┘     └─────────────────┘
        │                       │                        │
        │                       │                        ▼
        │                       │               ┌─────────────────┐
        │                       │               │ Safety Validator│
        │                       │               │ (deterministic) │
        │                       │               └─────────────────┘
        │                       ▼
        │               ┌─────────────────┐
        │               │    Supabase     │
        │               │  (Postgres +    │
        │               │   Auth + RT)    │
        │               └─────────────────┘
        │                       │
        │                       ▼
        │               ┌─────────────────┐
        │               │  Redis + BullMQ │
        │               │  (job queue)    │
        │               └─────────────────┘
        │
        ▼
┌─────────────────┐
│  Speech APIs    │
│ (Deepgram/11L)  │
└─────────────────┘
```

### Voice Pipeline

```
User speaks → Deepgram STT → Text to Claude → Safety Validator →
    │                                              │
    │                                              ▼
    │                                    [If passes safety]
    │                                              │
    │                                              ▼
    │                              ElevenLabs TTS → Audio playback
    │
    └──────────────────────────────────────────────────────────────
                                    │
                                    ▼
                           [If complex task]
                                    │
                                    ▼
                    Background job (BullMQ) → Push notification + Inbox
```

---

## Data Model

```typescript
// Core entities

interface User {
  id: string;
  email: string;
  familyId: string;
  role: 'owner' | 'member';  // Owner can delete family, manage members
  createdAt: Date;
  lastActiveAt: Date;
  notificationPreferences: NotificationPrefs;
}

interface Family {
  id: string;
  name: string;
  createdAt: Date;
  settings: FamilySettings;
  ownerId: string;  // User who created the family
}

interface FamilyMember {
  id: string;
  familyId: string;
  name: string;
  role: 'parent' | 'child' | 'other';
  birthDate?: Date;
  dietaryRestrictions: DietaryRestriction[];
  allergies: Allergy[];
  preferences: Record<string, string>;
  createdBy: string;  // User ID
  updatedAt: Date;
}

interface DietaryRestriction {
  type: string;  // 'vegetarian', 'vegan', 'kosher', etc.
  strictness: 'strict' | 'flexible';
  notes?: string;
}

interface Allergy {
  allergen: string;
  severity: 'critical' | 'moderate' | 'mild';
  crossReactive: string[];  // Related allergens to warn about
  notes?: string;
  verifiedAt?: Date;  // When user last confirmed this
}

interface Task {
  id: string;
  familyId: string;
  userId: string;
  type: 'meal_plan' | 'schedule' | 'trip_plan' | 'general';
  status: 'recording' | 'processing' | 'working' | 'complete' | 'failed';
  inputText: string;
  inputAudioRef?: string;  // Reference only, audio not stored
  result?: TaskResult;
  error?: TaskError;
  createdAt: Date;
  completedAt?: Date;
  readAt?: Date;  // For inbox badge count
}

interface TaskResult {
  type: 'meal_plan' | 'schedule' | 'trip_plan' | 'general';
  content: Record<string, any>;
  safetyChecks: SafetyCheckResult[];
  createdAt: Date;
}

interface TaskError {
  code: string;
  message: string;
  retryable: boolean;
}

interface SafetyAuditLog {
  id: string;
  familyId: string;
  taskId: string;
  timestamp: Date;
  action: 'blocked' | 'warning_shown' | 'user_confirmed' | 'user_rejected';
  allergen: string;
  details: Record<string, any>;
}

interface AnalyticsEvent {
  id: string;
  userId: string;
  familyId: string;
  event: string;
  properties: Record<string, any>;
  timestamp: Date;
}
```

---

## Analytics & Instrumentation

### Event Taxonomy

Define upfront to ensure all metrics can be measured:

| Event | Properties | Purpose |
|-------|------------|---------|
| `user_signed_up` | auth_method, referral_source | Track acquisition |
| `onboarding_step_completed` | step_name, duration_ms | Optimize onboarding |
| `onboarding_completed` | total_duration_ms, members_added, allergies_added | Measure completion |
| `voice_request_started` | skill_type | Track feature usage |
| `voice_request_completed` | skill_type, duration_ms, result_type | Measure success |
| `voice_request_failed` | skill_type, error_code | Debug issues |
| `voice_request_cancelled` | skill_type, stage | Understand abandonment |
| `result_viewed` | task_id, time_to_view_ms | Measure engagement |
| `result_shared` | task_id, share_method | Track sharing |
| `feedback_given` | task_id, rating, text | Measure satisfaction |
| `safety_block_triggered` | allergen, action | Monitor safety system |
| `app_opened` | source (notification, direct, etc.) | Understand usage patterns |
| `subscription_started` | tier, trial | Track conversion |
| `subscription_cancelled` | tier, reason | Track churn |

### Implementation

- **PostHog** (self-hosted on Railway) for privacy
- Events sent from both client and server
- Dashboard built during Phase 2 to track KPIs
- Weekly review of metrics starting in beta

---

## Business Model

### SaaS Subscription

| Tier | Price | Limits |
|------|-------|--------|
| Free | $0/mo | 10 requests/month, 1 family member |
| Family | $9.99/mo | Unlimited requests, unlimited members |
| Annual | $99/yr | Same as Family, 2 months free |

### Future Revenue Streams (Post-V1)

- **Transaction fees:** When deep integrations enable booking/ordering
- **Premium skills:** Marketplace with paid skills from partners
- **Family+ tier:** Multiple families (grandparents, nanny) at higher price

---

## Go-to-Market

### Phase 1: Seed Users (Pre-launch)
- Recruit 20-50 families from Twitter/X AI-parent community
- Private beta with direct feedback channel (Discord/Slack)
- Iterate based on real usage

### Phase 2: Public Launch
- Product Hunt launch
- Content: "How we built an AI family assistant" (dev blog)
- Encourage beta users to share (word-of-mouth)

### Phase 3: Growth
- SEO content around family planning topics
- Partnerships with parenting influencers
- App Store optimization

---

## Success Metrics

### V1 Goals

| Metric | Target | Why |
|--------|--------|-----|
| Beta signups | 100 families | Validate demand |
| Weekly active | 50%+ of signups | Product is sticky |
| Requests/family/week | 5+ | Real usage, not novelty |
| NPS | 40+ | Users would recommend |

### Key User Behaviors to Track

- Time from signup to first voice request
- Request completion rate (started vs. completed)
- Return rate (used again within 7 days)
- Skill usage distribution (which skills get used most)

---

## Product Name Brainstorm

The working title "FamilyHelper" is descriptive but generic. Alternatives to consider:

| Name | Pros | Cons |
|------|------|------|
| **Hearth** | Warm, home-focused, short | May be taken |
| **Famly** (no 'i') | Memorable, app-like | Confusing spelling |
| **Hometeam** | Collaborative feel | Sports connotation |
| **Nestie** | Friendly, approachable | Cutesy |
| **Sunday** | Evokes family time | Not descriptive |
| **Kin** | Short, meaningful | Very common word |
| **Fam.ai** | Clear, modern | .ai domains are $ |
| **Parentwise** | Clear positioning | Long |

**Recommendation:** Check availability for **Hearth**, **Kin**, or **Sunday**. They're warm, short, and memorable.

---

## V1 Scope Summary

### In Scope
- [x] Mobile app (iOS + Android via React Native)
- [x] Voice input (push-to-talk)
- [x] Voice output (TTS responses) with text alternatives
- [x] Family profile (members, allergies, restrictions)
- [x] Meal ideas + shopping lists
- [x] Schedule analysis + suggestions
- [x] Trip/event research + itineraries
- [x] Push notifications with inbox fallback
- [x] Task progress states and failure handling
- [x] Deterministic allergen safety system
- [x] Basic export (copy, share)
- [x] Privacy controls (view/edit/delete/export data)
- [x] Offline mode (view cached results, queue requests)
- [x] Accessibility (screen reader, text alternatives, high contrast)
- [x] Analytics instrumentation

### Out of Scope (Future)
- [ ] Teen/child profiles with parental controls
- [ ] Voice recognition (speaker identification)
- [ ] Full recipes (V2)
- [ ] Deep integrations (place orders, book reservations)
- [ ] Calendar write access
- [ ] Third-party skills marketplace
- [ ] Web app
- [ ] Wake word detection

---

## Risk Mitigation

| Risk | Mitigation |
|------|------------|
| **Safety liability** (bad advice harms family) | Deterministic allergen validation, audit logs, disclaimers, legal review |
| **Privacy concerns** | Transparent data flow documentation, DPAs with vendors, user controls |
| **Big tech competition** (Apple/Google ship similar) | Move fast, build community, differentiate on family specialization |
| **Solo founder burnout** | Aggressive scoping, use managed services, ship MVP fast |
| **Voice quality issues** | Use proven APIs (Deepgram, ElevenLabs), degrade gracefully to text |
| **Low adoption** | Validate with beta users before scaling |
| **Push notification unreliability** | Multi-channel delivery (push + inbox + optional email) |
| **Network failures** | Offline queue, cached results, graceful degradation |

---

## Development Phases

### Phase 1: Foundation (Weeks 1-3)
- Project setup (React Native, Node.js, Supabase)
- Auth flow (signup, login) with individual user accounts
- Basic voice pipeline (push-to-talk → STT → text)
- Family profile CRUD with allergen data model
- Offline caching infrastructure
- **Analytics setup (PostHog, event schema)**

### Phase 2: Core Skills (Weeks 4-6)
- Claude integration with family context
- **Deterministic safety validator (allergen checking)**
- Meal planning skill
- Schedule analysis skill
- Result display UI with progress states
- **Inbox with badge counts**
- **Analytics dashboard for KPIs**

### Phase 3: Polish & Safety (Weeks 7-8)
- Safety system hardening + red team testing
- Push notifications with fallback delivery
- Trip planning skill
- History/results management
- **Accessibility audit and fixes**
- Testing with real families

### Phase 4: Beta Launch (Week 9+)
- **Sign DPAs with Anthropic, verify Deepgram/ElevenLabs terms**
- **Legal review of privacy policy and disclaimers**
- Deploy to TestFlight / Google Play beta
- Recruit beta users
- Gather feedback, iterate
- Prepare for public launch

---

## Open Questions

1. **Name decision:** Need to validate domain/app store availability for top candidates
2. **Pricing validation:** Is $9.99/mo right for mainstream families? Test in beta.
3. **Calendar integration depth:** Google and Apple have different APIs—start with Google (larger market share)
4. **Voice persona:** Should the agent have a name/personality, or be neutral?
5. ~~**Offline support:**~~ Decided: Yes, view cached results + queue requests (resolved)

---

## Appendix: Competitive Landscape

| Product | Strengths | Weaknesses vs. FamilyHelper |
|---------|-----------|----------------------------|
| **ChatGPT/Claude** | Powerful AI, broad knowledge | Not family-specialized, no persistent context, not voice-first |
| **Alexa/Siri** | Voice-first, home presence | Weak agentic capability, privacy concerns |
| **Cozi/FamilyWall** | Family-focused, calendar/lists | No AI, manual input only |
| **Meal planning apps** | Deep in one domain | Single-purpose, no agent intelligence |

**FamilyHelper's position:** The family-specialized, voice-first AI agent with persistent context and transparent privacy practices.

---

*Spec version: 1.1*
*Last updated: 2026-03-01*
*Changes: Incorporated Codex design review feedback (privacy architecture, deterministic safety, async UX, multi-user model, analytics, accessibility, offline mode)*
