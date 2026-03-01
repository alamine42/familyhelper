# FamilyHelper Product Specification

## Executive Summary

FamilyHelper is a voice-first AI agent for mainstream families. It productizes what tech-savvy parents are hacking together with Mac Minis, Obsidian, and OpenClaw into an out-of-the-box cloud SaaS.

**Core value proposition:** A family-specialized AI assistant that knows your family (names, ages, allergies, preferences) and helps with logistics—meal planning, scheduling, and trip planning—via natural voice interaction.

---

## Product Vision

### The Problem
Parents on Twitter/X are building DIY "parent helper" AI agents using cobbled-together stacks (Mac Mini + Obsidian + OpenClaw). They're getting value, but the setup is inaccessible to mainstream (non-technical) families.

### The Opportunity
Productize this pattern into a consumer-grade, privacy-first AI agent that any family can use out of the box.

### Positioning
**Competition:** ChatGPT, Claude, and other AI chatbots
**Differentiation:**
- Family-specialized context and memory (not generic)
- Voice-first interaction (not chat-first)
- Persistent knowledge of your family (not stateless)
- Privacy-first (minimal data retention, never train on family data)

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
3. **Notification:** Push notification when complete
4. **Review:** Tap to see detailed results in app

### Example Flow

> **Parent:** [taps mic] "Plan dinners for next week. We have chicken in the freezer and Mia has soccer on Tuesday and Thursday."
>
> **Agent:** "Got it. I'll plan your week with chicken and work around soccer nights."
>
> *[2 minutes later, push notification: "Your meal plan is ready"]*
>
> **App shows:** 7-day meal plan with shopping list, noting quick meals on soccer nights

### Why This Model

- **Voice for input:** Fast, natural, hands-free while cooking/driving
- **App for output:** Complex results (meal plans, itineraries) need visual review
- **Async:** Agent can take time to do quality work vs. instant but shallow responses
- **Push-to-talk:** Simpler than wake word detection, more private

---

## V1 Skill Areas

### 1. Grocery & Meal Planning

**What it does:**
- Generates weekly meal ideas based on family preferences, dietary restrictions, what's in stock
- Creates consolidated shopping lists
- Considers schedule constraints (quick meals on busy nights)

**V1 scope:**
- Meal ideas + shopping lists (NOT full recipes—add in V2)
- Respects allergies and dietary restrictions (hard blocks)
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

### Privacy Commitments

- **Minimal retention:** Store only what's needed for agent to function
- **No training:** Family data never used to train AI models
- **User controls:** View, edit, and delete all stored information
- **Encryption:** All data encrypted at rest and in transit

---

## Safety Architecture

### Layered Allergen Safety

Family safety is the top concern. For allergens and dietary restrictions:

| Layer | Behavior | Example |
|-------|----------|---------|
| **Hard block** | NEVER suggest items with critical allergens | Peanut allergy → no peanut-containing meals ever |
| **Warning** | Flag related items prominently | Tree nut warning when peanut allergy exists |
| **Confirmation** | Require explicit OK for edge cases | "This contains coconut (tree nut). Jake has a peanut allergy—should I include it?" |

### Per-Category Disclaimers

- **Health/safety topics:** Clear disclaimers ("Not a substitute for medical advice")
- **Logistics:** No disclaimers needed (meal plans, schedules, trip ideas)

### Design Principles

- Fail safe: When uncertain about safety, ask rather than assume
- Prominent display: Allergen warnings are visually distinct, not fine print
- Audit trail: Log safety-critical decisions for review

---

## User Experience

### Onboarding (First Launch)

1. **Account creation:** Email/password or Sign in with Apple/Google
2. **Family basics:** "Tell us about your family" — add members, ages
3. **Dietary info:** Restrictions, allergies, preferences
4. **Calendar connect:** Optional Google/Apple Calendar integration
5. **First task:** Guided first voice request

Target: Complete in under 5 minutes

### Main App Screens

#### Home
- Push-to-talk button (prominent)
- Recent results feed (cards for completed tasks)
- Quick actions ("Plan meals," "Check schedule," "Plan trip")

#### Family Profile
- View/edit family members
- Manage dietary restrictions and allergies
- Preference settings

#### Results Detail
- Full output from agent (meal plan, itinerary, etc.)
- Share/export options
- Feedback ("This was helpful" / "This missed the mark")

#### History
- Past requests and results
- Search/filter

### User Switching (Parents Only V1)

Since V1 is parents-only with no voice recognition:
- Single family account
- If multiple parents, shared login OR manual profile switch in settings
- Keep it simple—most families will have one primary user anyway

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
- **Redis** — Session management, rate limiting

**Infrastructure:**
- **Vercel** or **Railway** — Simple deployment, scales automatically
- **Supabase** — Postgres + auth + realtime (faster than building from scratch)

**AI/Voice:**
- **Anthropic Claude API** — Primary LLM (Claude 3.5 Sonnet for cost/quality balance)
- **Deepgram** or **OpenAI Whisper API** — Speech-to-text
- **ElevenLabs** or **OpenAI TTS** — Text-to-speech for voice responses

**Push Notifications:**
- **Expo Push Notifications** — Works with Expo React Native

### Architecture Diagram

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   Mobile App    │────▶│    API Server   │────▶│   Claude API    │
│  (React Native) │◀────│    (Node.js)    │◀────│   (Anthropic)   │
└─────────────────┘     └─────────────────┘     └─────────────────┘
        │                       │
        │                       ▼
        │               ┌─────────────────┐
        │               │    Supabase     │
        │               │  (Postgres +    │
        │               │   Auth + RT)    │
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
User speaks → Deepgram STT → Text to Claude → Claude response → ElevenLabs TTS → Audio playback
                                    │
                                    ▼
                           [If complex task]
                                    │
                                    ▼
                    Background job → Push notification when complete
```

---

## Data Model (Simplified)

```typescript
// Core entities

interface Family {
  id: string;
  name: string;
  createdAt: Date;
  settings: FamilySettings;
}

interface FamilyMember {
  id: string;
  familyId: string;
  name: string;
  role: 'parent' | 'child' | 'other';
  birthDate?: Date;
  dietaryRestrictions: string[];
  allergies: Allergy[];
  preferences: Record<string, string>;
}

interface Allergy {
  allergen: string;
  severity: 'critical' | 'moderate' | 'mild';
  notes?: string;
}

interface Conversation {
  id: string;
  familyId: string;
  userId: string;
  startedAt: Date;
  messages: Message[];
  status: 'active' | 'completed';
  result?: TaskResult;
}

interface TaskResult {
  type: 'meal_plan' | 'schedule' | 'trip_plan' | 'general';
  content: Record<string, any>;
  createdAt: Date;
}
```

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
- [x] Voice output (TTS responses)
- [x] Family profile (members, allergies, restrictions)
- [x] Meal ideas + shopping lists
- [x] Schedule analysis + suggestions
- [x] Trip/event research + itineraries
- [x] Push notifications for completed tasks
- [x] Basic export (copy, share)
- [x] Privacy controls (view/edit/delete data)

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
| **Safety liability** (bad advice harms family) | Layered allergen safety, disclaimers, audit logs |
| **Big tech competition** (Apple/Google ship similar) | Move fast, build community, differentiate on privacy |
| **Solo founder burnout** | Aggressive scoping, use managed services, ship MVP fast |
| **Voice quality issues** | Use proven APIs (Deepgram, ElevenLabs), degrade gracefully to text |
| **Low adoption** | Validate with beta users before scaling |

---

## Development Phases

### Phase 1: Foundation (Weeks 1-3)
- Project setup (React Native, Node.js, Supabase)
- Auth flow (signup, login)
- Basic voice pipeline (push-to-talk → STT → text)
- Family profile CRUD

### Phase 2: Core Skills (Weeks 4-6)
- Claude integration with family context
- Meal planning skill
- Schedule analysis skill
- Result display UI

### Phase 3: Polish & Safety (Weeks 7-8)
- Allergen safety system
- Push notifications
- Trip planning skill
- History/results management
- Testing with real families

### Phase 4: Beta Launch (Week 9+)
- Deploy to TestFlight / Google Play beta
- Recruit beta users
- Gather feedback, iterate
- Prepare for public launch

---

## Open Questions

1. **Name decision:** Need to validate domain/app store availability for top candidates
2. **Pricing validation:** Is $9.99/mo right for mainstream families? Test in beta.
3. **Calendar integration depth:** Google and Apple have different APIs—start with one?
4. **Voice persona:** Should the agent have a name/personality, or be neutral?
5. **Offline support:** Should basic features work without internet?

---

## Appendix: Competitive Landscape

| Product | Strengths | Weaknesses vs. FamilyHelper |
|---------|-----------|----------------------------|
| **ChatGPT/Claude** | Powerful AI, broad knowledge | Not family-specialized, no persistent context, not voice-first |
| **Alexa/Siri** | Voice-first, home presence | Weak agentic capability, privacy concerns |
| **Cozi/FamilyWall** | Family-focused, calendar/lists | No AI, manual input only |
| **Meal planning apps** | Deep in one domain | Single-purpose, no agent intelligence |

**FamilyHelper's position:** The family-specialized, voice-first AI agent with persistent context and privacy-first design.

---

*Spec version: 1.0*
*Last updated: 2026-03-01*
