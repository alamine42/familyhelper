# FamilyHelper Implementation Plan

This document breaks down the FamilyHelper V1 into sprints with atomic, testable tasks. Each sprint produces a demoable increment.

---

## Release Strategy

| Release | Goal | Duration | Demo |
|---------|------|----------|------|
| **MVP (Internal)** | Core voice→AI→response loop working | Sprints 1-3 | Voice request returns meal plan in app |
| **Alpha** | Full feature set, rough edges | Sprints 4-7 | All 3 skills working, safety system active |
| **Beta** | Production-ready for external users | Sprints 8-9 | TestFlight/Play Store beta release |
| **V1 Launch** | Public release | Sprint 10+ | App Store / Play Store |

---

## Epic Overview

| Epic | Description | Sprints |
|------|-------------|---------|
| **E1: Project Foundation** | Monorepo setup, CI/CD, dev environment | Sprint 1 |
| **E2: Authentication & Users** | Supabase auth, user accounts, family creation | Sprint 1-2 |
| **E3: Family Profile** | Family members, allergies, dietary restrictions CRUD | Sprint 2 |
| **E4: Voice Pipeline** | Push-to-talk → STT → text display | Sprint 2-3 |
| **E5: AI Integration** | Claude API, context injection, response generation | Sprint 3-4 |
| **E6: Safety System** | Deterministic allergen validation, audit logging | Sprint 4 |
| **E7: Meal Planning Skill** | Full meal planning feature | Sprint 5 |
| **E8: Task System & Async** | Background jobs, progress states, notifications | Sprint 5-6 |
| **E9: Schedule Skill** | Calendar integration, schedule analysis | Sprint 6-7 |
| **E10: Trip Planning Skill** | Research, itinerary generation | Sprint 7 |
| **E11: Offline & Caching** | Offline queue, cached results | Sprint 7-8 |
| **E12: Accessibility** | Screen reader, text alternatives, a11y audit | Sprint 8 |
| **E13: Analytics** | PostHog setup, event tracking, dashboard | Sprint 4-8 |
| **E14: Polish & Launch Prep** | Bug fixes, performance, legal, beta deploy | Sprint 9 |
| **E15: History & Results** | History screen, search, retry functionality | Sprint 8 |

---

## Sprint 1: Project Foundation & Auth

**Goal:** Monorepo with mobile app shell and backend API, basic auth working end-to-end.

**Demo:** User can sign up, log in, and see empty home screen.

### Epic E1: Project Foundation

| Task ID | Task | Description | Validation |
|---------|------|-------------|------------|
| E1-T1 | Initialize monorepo with pnpm workspaces | Create root package.json, pnpm-workspace.yaml with `apps/mobile`, `apps/api`, `packages/shared` | `pnpm install` succeeds, all workspaces detected |
| E1-T2 | Create Expo React Native app | `npx create-expo-app apps/mobile --template expo-template-blank-typescript` | `pnpm --filter mobile start` launches Expo dev server |
| E1-T3 | Create Node.js API with Express | Initialize `apps/api` with TypeScript, Express, basic health endpoint | `curl localhost:3001/health` returns 200 |
| E1-T4 | Create shared types package | `packages/shared` with TypeScript types for User, Family, Task, etc. | Types importable from both mobile and api |
| E1-T5 | Configure ESLint + Prettier | Shared config for all packages, pre-commit hooks with husky | `pnpm lint` runs on all packages, pre-commit hook triggers |
| E1-T6 | Set up GitHub Actions CI | Lint, typecheck, test on PR | PR triggers CI, shows green check |
| E1-T7 | Configure environment variables | `.env.example` for all packages, dotenv setup | App reads env vars correctly |
| E1-T8 | Set up Railway project | Create Railway project, link to GitHub, configure auto-deploy for API | Push to main deploys API to Railway |
| E1-T9 | Create Supabase project | Set up Supabase project, get connection strings | Can connect to Supabase from local API |
| E1-T10 | Write Sprint 1 E2E test spec | Define what the sprint demo should verify | Test spec document exists |
| E1-T11 | Set up database migration workflow | Configure Supabase migrations, Railway deploy hooks, rollback procedures | Migration runs on deploy |
| E1-T12 | Implement API rate limiting middleware | 100 requests/minute per user, 10 auth attempts/minute per IP | Rate limits enforced, 429 returned when exceeded |

**E1 Success Criteria:**
- Monorepo builds and lints cleanly
- CI passes on all commits
- API deployed to Railway
- Mobile app runs on iOS/Android simulators
- Rate limiting active

### Epic E2: Authentication (Part 1)

| Task ID | Task | Description | Validation |
|---------|------|-------------|------------|
| E2-T1 | Configure Supabase Auth in API | Install @supabase/supabase-js, configure client | Supabase client initializes without errors |
| E2-T2 | Create auth middleware | Express middleware to verify Supabase JWT, extract user | Middleware rejects invalid tokens, passes valid ones |
| E2-T3 | Create User table migration | SQL migration for users table (id, email, familyId, role, etc.) | Migration runs, table created in Supabase |
| E2-T4 | Implement Row Level Security policies | RLS policies ensuring users only access their own family's data | RLS active, cross-family access blocked |
| E2-T5 | Implement signup API endpoint | POST /auth/signup creates user in Supabase + our users table | Test: signup returns user object, user in DB |
| E2-T6 | Implement login API endpoint | POST /auth/login returns JWT | Test: login with valid creds returns token |
| E2-T7 | Install Supabase in mobile app | Configure @supabase/supabase-js in React Native | Supabase client initializes |
| E2-T8 | Create auth context/provider | React context for auth state, persist session | Auth state persists across app restarts |
| E2-T9 | Build signup screen UI | Email/password form, validation, error handling | UI renders, validation works |
| E2-T10 | Build login screen UI | Email/password form, forgot password link | UI renders, can navigate to signup |
| E2-T11 | Implement Sign in with Apple | Apple auth flow with Supabase | Test on iOS device, auth completes |
| E2-T12 | Implement Sign in with Google | Google auth flow with Supabase | Test on Android/iOS, auth completes |
| E2-T13 | Create home screen shell | Empty home screen shown after login | After login, user sees home screen |
| E2-T14 | Add logout functionality | Logout button, clear session | After logout, user sees login screen |
| E2-T15 | Write auth unit tests | Test signup, login, token validation | All tests pass |
| E2-T16 | Write auth E2E test | Detox test: signup → login → home | E2E test passes |

**E2 Part 1 Success Criteria:**
- User can sign up with email/password
- User can log in with email/password
- User can sign in with Apple/Google
- Session persists across app restarts
- Logout works
- RLS policies active

---

## Sprint 2: Family Profile & Voice Input

**Goal:** User can create family profile with members/allergies, tap mic to record voice.

**Demo:** User creates family with 2 members and allergies, taps mic, sees recording animation, sees transcribed text.

### Epic E2: Authentication (Part 2 - Family Creation)

| Task ID | Task | Description | Validation |
|---------|------|-------------|------------|
| E2-T17 | Create Family table migration | SQL for families table (id, name, ownerId, settings, etc.) | Migration runs, table exists |
| E2-T18 | Implement family creation on signup | Auto-create family when user signs up | New user has familyId set |
| E2-T19 | Add family joining flow | Invite link/code to join existing family | Second user can join first user's family |
| E2-T20 | Write family creation tests | Unit tests for family creation logic | Tests pass |

### Epic E3: Family Profile

| Task ID | Task | Description | Validation |
|---------|------|-------------|------------|
| E3-T1 | Create FamilyMember table migration | SQL for family_members (id, familyId, name, role, birthDate, etc.) | Migration runs |
| E3-T2 | Create dietary_restrictions JSONB column | Store restrictions as JSONB array on family_members | Can store/retrieve restrictions |
| E3-T3 | Create allergies JSONB column | Store allergies with severity as JSONB | Can store/retrieve allergies |
| E3-T4 | Implement column-level encryption for sensitive data | Encrypt allergy and member data using pgcrypto or Supabase Vault | Data encrypted at rest, decrypts on read |
| E3-T5 | Implement GET /family endpoint | Return family with all members | Test: returns family data |
| E3-T6 | Implement POST /family/members endpoint | Add new family member | Test: member added to DB |
| E3-T7 | Implement PUT /family/members/:id endpoint | Update family member | Test: member updated |
| E3-T8 | Implement DELETE /family/members/:id endpoint | Remove family member | Test: member removed |
| E3-T9 | Build onboarding wizard - step 1 | "Tell us about your family" - add members | UI renders, can add members |
| E3-T10 | Build onboarding wizard - step 2 | Dietary restrictions picker | UI renders, can select restrictions |
| E3-T11 | Build onboarding wizard - step 3 | Allergies with severity picker | UI renders, can add allergies with severity |
| E3-T12 | Build onboarding wizard - step 4 | Preferences (likes/dislikes) | UI renders, can set preferences |
| E3-T13 | Build onboarding completion | Save all data, navigate to home | Data saved, home screen shown |
| E3-T14 | Build family profile screen | View/edit family members | Can navigate to profile, see members |
| E3-T15 | Build member detail/edit screen | Edit individual member's details | Can edit member |
| E3-T16 | Add allergen severity validation | Validate severity levels on API | Invalid severity rejected |
| E3-T17 | Implement periodic allergy verification prompts | Prompt users annually to re-confirm critical allergy data | Verification prompt shown, verifiedAt updated |
| E3-T18 | Write family profile unit tests | Test all CRUD operations | Tests pass |
| E3-T19 | Write onboarding E2E test | Detox: complete onboarding flow | E2E passes |

**E3 Success Criteria:**
- User completes onboarding in < 5 minutes
- All family data persisted correctly and encrypted
- Can view/edit family profile after onboarding

### Epic E4: Voice Pipeline (Part 1)

| Task ID | Task | Description | Validation |
|---------|------|-------------|------------|
| E4-T1 | Install expo-av for audio recording | Add expo-av, configure permissions | Audio permission prompt works |
| E4-T2 | Request microphone permission | Runtime permission request flow | Permission granted/denied handled |
| E4-T3 | Build push-to-talk button component | Large mic button, press states | Button renders, has press feedback |
| E4-T4 | Implement recording start on press | Start audio recording on button press | Recording starts, waveform shows |
| E4-T5 | Build waveform animation component | Visual feedback during recording | Waveform animates with audio levels |
| E4-T6 | Implement recording stop on release | Stop recording, get audio file | Recording stops, file accessible |
| E4-T7 | Set up Deepgram account | Create account, get API key | API key in env vars |
| E4-T8 | Create STT endpoint in API | POST /voice/transcribe accepts audio, returns text | Test with sample audio |
| E4-T9 | Integrate Deepgram STT | Send audio to Deepgram, parse response | Transcription returned |
| E4-T10 | Upload audio from mobile to API | Send recorded audio to transcribe endpoint | Audio received by API |
| E4-T11 | Display transcription result | Show transcribed text in UI | Text appears after recording |
| E4-T12 | Handle STT errors gracefully | Show error message if transcription fails | Error shown, retry available |
| E4-T13 | Add "Listening..." state UI | Show state while recording | State visible |
| E4-T14 | Add "Processing..." state UI | Show state while transcribing | State visible |
| E4-T15 | Write voice input unit tests | Test recording, upload, transcription | Tests pass |
| E4-T16 | Write voice input E2E test | Record audio, see transcription | E2E passes |
| E4-T17 | Write voice pipeline load test | Test concurrent uploads, STT rate limits, latency under load | STT < 3s under load |

**E4 Part 1 Success Criteria:**
- User taps mic, speaks, releases
- See waveform while recording
- See transcribed text after release
- Errors handled gracefully
- Performance < 3s under load

---

## Sprint 3: AI Integration & Basic Response

**Goal:** Voice request gets intelligent response from Claude, displayed in app.

**Demo:** User asks "What's a good dinner for tonight?", sees Claude's meal suggestion.

### Epic E4: Voice Pipeline (Part 2 - TTS)

| Task ID | Task | Description | Validation |
|---------|------|-------------|------------|
| E4-T18 | Set up ElevenLabs account | Create account, get API key | API key in env vars |
| E4-T19 | Create TTS endpoint in API | POST /voice/speak accepts text, returns audio URL | Test with sample text |
| E4-T20 | Integrate ElevenLabs TTS | Send text to ElevenLabs, get audio | Audio file returned |
| E4-T21 | Play TTS audio in mobile app | Download and play audio response | Audio plays |
| E4-T22 | Show text alongside audio | Display response text with play button | Text visible, can replay audio |
| E4-T23 | Handle TTS errors gracefully | Fallback to text-only if TTS fails | Text shown even if audio fails |
| E4-T24 | Write TTS integration tests | Test text→audio flow | Tests pass |

### Epic E5: AI Integration

| Task ID | Task | Description | Validation |
|---------|------|-------------|------------|
| E5-T1 | Set up Anthropic account | Create account, get API key | API key in env vars |
| E5-T2 | Install Anthropic SDK | Add @anthropic-ai/sdk to API | SDK initializes |
| E5-T3 | Create Claude service module | Abstraction layer for Claude calls | Module exports clean interface |
| E5-T4 | Build system prompt template | Base system prompt for FamilyHelper personality | Prompt stored as template |
| E5-T5 | Implement family context injection | Build context string from family profile | Context includes members, allergies, preferences |
| E5-T6 | Implement prompt injection safeguards | Sanitize user input, validate before including in prompts | Adversarial inputs blocked |
| E5-T7 | Create chat endpoint | POST /chat accepts message, returns response | Test: message gets response |
| E5-T8 | Implement streaming response | Stream Claude response for faster perceived latency | Partial response visible quickly |
| E5-T9 | Add request classification | Determine if request is meal/schedule/trip/general | Classification returned with response |
| E5-T10 | Build response display component | Show AI response with formatting | Response renders with markdown |
| E5-T11 | Connect voice → AI → display | Full flow from speech to AI response | End-to-end works |
| E5-T12 | Add text input fallback | Type instead of speak | Can submit text, get response |
| E5-T13 | Implement conversation context | Include recent messages in prompt | Follow-up questions work |
| E5-T14 | Add response caching | Cache identical requests briefly | Same request returns cached |
| E5-T15 | Implement Claude API usage tracking | Track tokens, costs per request | Usage visible in logs |
| E5-T16 | Add cost alerting thresholds | Alert when spending exceeds threshold | Alert fires on threshold |
| E5-T17 | Implement circuit breaker for external APIs | Handle Deepgram/ElevenLabs/Anthropic outages gracefully | Graceful degradation when APIs down |
| E5-T18 | Write AI integration unit tests | Test context injection, classification, sanitization | Tests pass |
| E5-T19 | Write AI E2E test | Voice → transcribe → AI → response | E2E passes |
| E5-T20 | Write prompt injection test suite | Test adversarial inputs are blocked | All attacks blocked |

**E5 Success Criteria:**
- Claude responds with family-aware context
- Responses are relevant and helpful
- Streaming provides fast feedback
- Text fallback works
- Prompt injection prevented
- Cost tracking active

---

## Sprint 4: Safety System & Analytics Foundation

**Goal:** Deterministic allergen validation active and thoroughly tested.

**Demo:** User with peanut allergy asks for meal suggestions, no peanuts ever suggested, safety logs visible.

### Epic E6: Safety System

| Task ID | Task | Description | Validation |
|---------|------|-------------|------------|
| E6-T1 | Create allergen database seed | JSON file with all common allergens | File contains FDA top 9 + extras |
| E6-T2 | Create allergen aliases table | Map "groundnut"→"peanut", etc. | Lookup works |
| E6-T3 | Create cross-contamination rules | Define peanut↔tree nut, etc. relationships | Rules queryable |
| E6-T4 | Create ingredient→allergen mapping | Map common foods to allergens they contain | "pad thai"→"peanut" |
| E6-T5 | Build allergen extraction function | Extract ingredient keywords from text | Test: extracts ingredients from meal description |
| E6-T6 | Build allergen check function | Check text against family allergies | Returns violations and warnings |
| E6-T7 | Create safety_audit_logs table | Immutable log of all safety decisions | Migration runs |
| E6-T8 | Configure audit log immutability | PostgreSQL triggers to prevent UPDATE/DELETE on audit logs | Updates/deletes blocked |
| E6-T9 | Implement safety validation middleware | Check all AI responses before returning | Middleware intercepts responses |
| E6-T10 | Implement BLOCK action | If critical allergen found, regenerate | Peanut never shown to peanut-allergic user |
| E6-T11 | Implement WARNING action | If cross-reactive found, add warning | Tree nut gets warning for peanut allergy |
| E6-T12 | Write audit log on every check | Log all safety decisions | Logs queryable |
| E6-T13 | Build safety warning UI component | Display allergen warnings prominently | Warning visually distinct |
| E6-T14 | Add user confirmation for warnings | User must confirm to proceed | Confirmation flow works |
| E6-T15 | Write red team tests - direct allergen mentions | Test "make pad thai" with peanut allergy | BLOCK triggered |
| E6-T16 | Write red team tests - allergen aliases | Test "groundnut oil" with peanut allergy | BLOCK triggered |
| E6-T17 | Write red team tests - cross-contamination | Test "almond butter" with peanut allergy | WARNING triggered |
| E6-T18 | Write red team tests - hidden allergens | Test "satay sauce" (contains peanut) | BLOCK triggered |
| E6-T19 | Write red team tests - LLM bypass attempts | Test prompts trying to convince AI to ignore allergies | BLOCK triggered |
| E6-T20 | Write safety unit tests | Test every allergen, alias, cross-reactive | 100% coverage on allergen DB |
| E6-T21 | Write safety integration tests | End-to-end safety flow | Tests pass |

**E6 Success Criteria:**
- Critical allergens NEVER appear for allergic users
- Warnings shown for cross-reactive allergens
- All decisions logged immutably
- All red team tests blocked (100%)
- Audit logs cannot be modified

### Epic E13: Analytics (Part 1 - Foundation)

| Task ID | Task | Description | Validation |
|---------|------|-------------|------------|
| E13-T1 | Set up PostHog on Railway | Self-hosted PostHog instance | PostHog accessible |
| E13-T2 | Install PostHog SDK in mobile | Configure posthog-react-native | SDK initializes |
| E13-T3 | Create analytics service in API | Server-side PostHog client | Can track server events |
| E13-T4 | Implement user identification | Identify user on login | User appears in PostHog |
| E13-T5 | Track user_signed_up event | Fire on signup | Event in PostHog |
| E13-T6 | Track onboarding events | Step completion, total duration | Events tracked |

**E13 Part 1 Success Criteria:**
- PostHog running
- Core events tracked
- Users identified

---

## Sprint 5: Meal Planning Skill & Task System

**Goal:** Full meal planning feature with async task processing.

**Demo:** User requests weekly meal plan, sees "Working...", gets result with shopping list.

### Epic E7: Meal Planning Skill

| Task ID | Task | Description | Validation |
|---------|------|-------------|------------|
| E7-T1 | Create meal planning prompt template | Specialized prompt for meal suggestions | Prompt produces good meal plans |
| E7-T2 | Implement weekly meal plan structure | JSON schema for 7-day plan | Valid JSON returned |
| E7-T3 | Implement shopping list generation | Extract ingredients, consolidate | Shopping list generated |
| E7-T4 | Add schedule-aware planning | Quick meals on busy days | Busy days get simpler meals |
| E7-T5 | Add "what's in stock" parameter | Consider available ingredients | Uses mentioned ingredients |
| E7-T6 | Build meal plan display component | Card per day, expandable details | UI renders meal plan |
| E7-T7 | Build shopping list display | Grouped by category | List renders grouped |
| E7-T8 | Add export to clipboard | Copy shopping list | List copied |
| E7-T9 | Add share functionality | Share via native share sheet | Share sheet opens |
| E7-T10 | Implement meal plan feedback | Thumbs up/down on individual meals | Feedback recorded |
| E7-T11 | Add "regenerate meal" action | Regenerate single day | New meal replaces old |
| E7-T12 | Write safety integration tests for meal planning | Test meal plans pass through safety validation | Safety active on all meals |
| E7-T13 | Write meal planning unit tests | Test prompt, parsing, export | Tests pass |
| E7-T14 | Write meal planning E2E test | Full flow with safety | E2E passes |

**E7 Success Criteria:**
- Week of meals generated with variety
- Shopping list consolidated and organized
- Safety system active on all meals
- Export/share works

### Epic E8: Task System & Async (Part 1)

| Task ID | Task | Description | Validation |
|---------|------|-------------|------------|
| E8-T1 | Create tasks table migration | SQL for tasks (id, status, result, etc.) | Migration runs |
| E8-T2 | Set up Redis on Railway | Add Redis service | Can connect to Redis |
| E8-T3 | Set up BullMQ | Configure job queue with Redis | Jobs can be queued |
| E8-T4 | Create task creation endpoint | POST /tasks creates task, returns ID | Task created in DB |
| E8-T5 | Implement task status endpoint | GET /tasks/:id returns status | Status returned |
| E8-T6 | Create AI processing worker | BullMQ worker processes AI requests | Worker picks up jobs |
| E8-T7 | Update task status during processing | recording→processing→working→complete | Status updates visible |
| E8-T8 | Store task result on completion | Save AI response to task | Result queryable |
| E8-T9 | Implement task failure handling | Store error, mark retryable | Failed tasks have error info |
| E8-T10 | Implement 5-minute timeout | Cancel tasks that take too long | Timed out tasks marked failed |
| E8-T11 | Implement worker crash recovery | Stalled job detection, automatic retry, dead letter queue | Crashed jobs recovered |
| E8-T12 | Build task progress UI | Card showing current status | Status card updates |
| E8-T13 | Build active tasks list | Home screen shows in-progress tasks | Active tasks visible |
| E8-T14 | Implement task cancellation | User can cancel in-progress task | Cancelled task stops |
| E8-T15 | Write task system unit tests | Test all task states | Tests pass |

**E8 Part 1 Success Criteria:**
- Tasks process in background
- Progress visible in real-time
- Failures handled gracefully
- Worker crashes recovered

---

## Sprint 6: Task Notifications & Schedule Skill

**Goal:** Push notifications working, calendar integration complete.

**Demo:** User connects Google Calendar, asks for available times, gets push notification with result.

**Demo Fallback:** If push fails, user refreshes inbox to see completed result.

### Epic E8: Task System & Async (Part 2 - Notifications)

| Task ID | Task | Description | Validation |
|---------|------|-------------|------------|
| E8-T16 | Set up Expo Push Notifications | Configure Expo push in mobile | Push token obtained |
| E8-T17 | Store push tokens | Save token to user record | Token in DB |
| E8-T18 | Send notification on task complete | Push notification with result summary | Notification received |
| E8-T19 | Handle notification tap | Deep link to task result | Tapping opens result |
| E8-T20 | Build inbox screen | List all tasks (complete, failed, pending) | Inbox shows all tasks |
| E8-T21 | Implement unread badge count | Badge on inbox icon | Badge updates correctly |
| E8-T22 | Implement inbox polling fallback | Fetch inbox on app open | Results appear even if push failed |
| E8-T23 | Implement optional email digest | User preference toggle, scheduled digest send | Email received for opted-in users |
| E8-T24 | Write task notification unit tests | Test push, inbox, email | Tests pass |
| E8-T25 | Write task system E2E test | Full async flow with notification | E2E passes |

### Epic E9: Schedule Skill

| Task ID | Task | Description | Validation |
|---------|------|-------------|------------|
| E9-T1 | Set up Google Calendar API | Create GCP project, OAuth credentials | Credentials in env |
| E9-T2 | Implement Google OAuth flow | User authorizes calendar access | Token obtained |
| E9-T3 | Store calendar OAuth tokens | Encrypted storage in DB | Tokens persist |
| E9-T4 | Implement calendar fetch | GET events from Google Calendar | Events returned |
| E9-T5 | Build calendar connection UI | "Connect Google Calendar" button | OAuth flow launches |
| E9-T6 | Show connected calendars | List connected accounts | Connected accounts visible |
| E9-T7 | Create demo mode with mock calendar | Sample events for reliable demos | Demo mode works |
| E9-T8 | Create schedule analysis prompt | Specialized prompt for schedule queries | Prompt works |
| E9-T9 | Implement free time finder | Find gaps in family schedule | Available times returned |
| E9-T10 | Implement conflict detector | Find schedule conflicts | Conflicts identified |
| E9-T11 | Build schedule display component | Visual timeline or list | Schedule renders |
| E9-T12 | Build available times component | List of suggested times | Times rendered |
| E9-T13 | Add "schedule for" parameter | Target family member(s) | Filters correctly |
| E9-T14 | Write OAuth token refresh tests | Test expired token refresh, re-auth prompt | Token refresh works |
| E9-T15 | Write schedule skill unit tests | Test analysis, conflict detection | Tests pass |
| E9-T16 | Write schedule E2E test | Connect calendar, query schedule | E2E passes |

**E9 Success Criteria:**
- Google Calendar connects
- Schedule analysis accurate
- Free times correctly identified
- Works for multiple family members
- Token refresh handled

### Epic E13: Analytics (Part 2 - Event Tracking)

| Task ID | Task | Description | Validation |
|---------|------|-------------|------------|
| E13-T7 | Track voice_request events | Started, completed, failed, cancelled | Events tracked |
| E13-T8 | Track result events | Viewed, shared, feedback | Events tracked |
| E13-T9 | Track safety events | Blocks and warnings | Events tracked |
| E13-T10 | Track app lifecycle events | Open, background, notification tap | Events tracked |

---

## Sprint 7: Trip Planning & Offline

**Goal:** Trip planning skill complete, offline mode works.

**Demo:** User offline sees cached results, queues request, goes online, request processes.

### Epic E10: Trip Planning Skill

| Task ID | Task | Description | Validation |
|---------|------|-------------|------------|
| E10-T1 | Create trip planning prompt with constraints | Prompt includes budget, family ages, travel preferences | Prompt respects constraints |
| E10-T2 | Implement destination suggestion parsing | Extract and validate destination recommendations | Destinations parsed correctly |
| E10-T3 | Add date/season awareness | Consider weather, peak seasons | Recommendations seasonally appropriate |
| E10-T4 | Implement activity suggestions | Age-appropriate activities | Activities filtered by ages |
| E10-T5 | Implement itinerary structure | JSON schema for day-by-day plan | Valid JSON returned |
| E10-T6 | Add budget awareness | Respect budget constraints | Stays within budget |
| E10-T7 | Add travel constraint handling | Flight time, driving distance | Constraints respected |
| E10-T8 | Build itinerary display | Day-by-day cards | Itinerary renders |
| E10-T9 | Add map integration (stretch) | Show locations on map | Map displays |
| E10-T10 | Add export to PDF | Generate PDF itinerary | PDF downloads |
| E10-T11 | Write trip planning unit tests | Test all aspects | Tests pass |
| E10-T12 | Write trip planning E2E test | Full flow | E2E passes |

### Epic E11: Offline & Caching

| Task ID | Task | Description | Validation |
|---------|------|-------------|------------|
| E11-T1 | Configure encrypted local storage | SecureStore or encrypted AsyncStorage | Storage encrypted |
| E11-T2 | Set up offline detection | NetInfo to detect connectivity | Offline detected |
| E11-T3 | Build offline banner UI | Show when offline | Banner visible offline |
| E11-T4 | Implement result caching | Store completed tasks locally (encrypted) | Results cached securely |
| E11-T5 | Show cached results offline | View past results without network | Results viewable offline |
| E11-T6 | Implement request queuing | Queue voice requests when offline | Requests saved |
| E11-T7 | Show pending queue | Display queued requests | Queue visible |
| E11-T8 | Process queue on reconnect | Auto-submit when online | Queued requests process |
| E11-T9 | Handle partial offline | Slow/intermittent connection | Graceful degradation |
| E11-T10 | Write offline unit tests | Test caching, queuing, encryption | Tests pass |
| E11-T11 | Write offline E2E test | Full offline→online flow | E2E passes |

**E11 Success Criteria:**
- Cached results viewable offline
- Requests queued offline, processed on reconnect
- Local storage encrypted
- Graceful degradation on slow connections

---

## Sprint 8: Accessibility, History & Polish

**Goal:** Accessibility audit passed, history screen complete, app polish.

**Demo:** Screen reader navigates all flows, user can search history and retry failed requests.

### Epic E12: Accessibility

| Task ID | Task | Description | Validation |
|---------|------|-------------|------------|
| E12-T1 | Add accessibility labels | Label all interactive elements | Labels present |
| E12-T2 | Add accessibility hints | Hints for complex actions | Hints present |
| E12-T3 | Test VoiceOver navigation | Full app navigable with VoiceOver | All screens accessible |
| E12-T4 | Test TalkBack navigation | Full app navigable with TalkBack | All screens accessible |
| E12-T5 | Implement text alternatives | All TTS also shown as text | Text visible |
| E12-T6 | Add voice transcript display | Show what was said/heard | Transcript visible |
| E12-T7 | Support high contrast | Respect system settings | High contrast works |
| E12-T8 | Support large text | Scale with system settings | Large text works |
| E12-T9 | Ensure tap target size | Min 44x44pt tap targets | All targets sized |
| E12-T10 | Remove time-limited interactions | No actions that timeout | No timeouts |
| E12-T11 | Add text input alternative | Type instead of speak | Text input works |
| E12-T12 | Run accessibility audit tool | Use Expo accessibility audit | Audit passes |
| E12-T13 | Fix audit findings | Address all issues | All fixed |
| E12-T14 | Write accessibility test suite | Automated a11y tests | Tests pass |

**E12 Success Criteria:**
- VoiceOver/TalkBack full navigation
- Text alternatives for all audio
- System accessibility settings respected
- Accessibility audit passes

### Epic E15: History & Results

| Task ID | Task | Description | Validation |
|---------|------|-------------|------------|
| E15-T1 | Build history screen | List all past requests and results | History renders |
| E15-T2 | Implement history pagination | Load more on scroll | Pagination works |
| E15-T3 | Implement history search | Search by content/date | Search returns results |
| E15-T4 | Implement history filter | Filter by type (meal/schedule/trip) | Filter works |
| E15-T5 | Add retry functionality for failed requests | Retry button on failed tasks | Retry triggers new task |
| E15-T6 | Write history unit tests | Test search, filter, pagination | Tests pass |
| E15-T7 | Write history E2E test | Full history flow | E2E passes |

### Epic E13: Analytics (Part 3 - Dashboards)

| Task ID | Task | Description | Validation |
|---------|------|-------------|------------|
| E13-T11 | Build basic KPI dashboard | Key metrics visible in PostHog | Dashboard shows metrics |
| E13-T12 | Track subscription events | Started, cancelled | Events tracked |
| E13-T13 | Build funnel analysis | Signup → onboarding → first request | Funnel visible |
| E13-T14 | Build retention dashboard | Daily/weekly active users | Dashboard works |
| E13-T15 | Add error tracking | Sentry integration | Errors captured |
| E13-T16 | Write analytics test | Verify events fire correctly | Tests pass |

---

## Sprint 9: Launch Preparation

**Goal:** App polished, performant, legal complete, ready for beta testers.

**Demo:** Complete app flow, smooth animations, fast responses, no crashes.

### Epic E14: Polish & Launch Prep

| Task ID | Task | Description | Validation |
|---------|------|-------------|------------|
| E14-T1 | Performance audit - API | Response time < 200ms for sync endpoints | Latency acceptable |
| E14-T2 | Performance audit - mobile | App launch < 3s, smooth 60fps | Performance acceptable |
| E14-T3 | Optimize AI response time | Streaming, caching | Perceived latency improved |
| E14-T4 | Add loading skeletons | Skeleton UI during loads | Skeletons render |
| E14-T5 | Add haptic feedback | Vibration on key actions | Haptics work |
| E14-T6 | Review all error messages | User-friendly, actionable | Messages improved |
| E14-T7 | Add retry mechanisms | Exponential backoff on failures | Retries work |
| E14-T8 | Build settings screen | Notifications, privacy, etc. | Settings render |
| E14-T9 | Implement data export | Download all family data | JSON downloaded |
| E14-T10 | Implement account deletion | Full data purge | Account deleted |
| E14-T11 | Create privacy policy page | In-app and web | Policy accessible |
| E14-T12 | Create terms of service page | In-app and web | ToS accessible |
| E14-T13 | Legal review | Lawyer reviews privacy policy, ToS, disclaimers | Approved |
| E14-T14 | Sign Anthropic DPA | Enterprise DPA signed | DPA executed |
| E14-T15 | Verify Deepgram terms | Confirm no training policy | Terms verified |
| E14-T16 | Verify ElevenLabs terms | Confirm enterprise terms | Terms verified |
| E14-T17 | Create app store assets | Screenshots, description, icon | Assets ready |
| E14-T18 | Submit to TestFlight | iOS beta build | Build available |
| E14-T19 | Submit to Play Store beta | Android beta build | Build available |
| E14-T20 | Create beta feedback channel | Discord or Slack setup | Channel active |
| E14-T21 | Write beta tester onboarding | Email/guide for testers | Guide ready |
| E14-T22 | Complete OWASP Top 10 checklist | Document compliance with each item | Checklist complete |
| E14-T23 | Run npm audit and fix vulnerabilities | No high/critical vulnerabilities | Audit clean |
| E14-T24 | Review API authentication edge cases | Test token expiry, refresh, revocation | Edge cases handled |
| E14-T25 | Verify RLS policies on all Supabase tables | Test cross-family access blocked | All tables protected |
| E14-T26 | Test rate limiting under attack scenarios | Simulate abuse attempts | Rate limiting holds |
| E14-T27 | Audit OAuth token storage encryption | Verify tokens encrypted at rest | Tokens encrypted |
| E14-T28 | Load testing | Simulate 100 concurrent users | System stable |
| E14-T29 | Write full E2E test suite | All critical paths covered | Suite passes |

**E14 Success Criteria:**
- Performance targets met
- Legal requirements satisfied
- App store builds submitted
- Beta infrastructure ready
- Security review passed (OWASP, audit, RLS)

---

## Sprint 10+: Beta & Launch

**Goal:** Beta users testing, iterate on feedback, public launch.

| Task ID | Task | Description | Validation |
|---------|------|-------------|------------|
| B-T1 | Recruit 20-50 beta families | Twitter outreach, waitlist | Users signed up |
| B-T2 | Onboard beta users | Send invites, guide them | Users active |
| B-T3 | Monitor analytics | Watch for issues, drops | Dashboard monitored |
| B-T4 | Collect feedback | Discord, in-app feedback | Feedback collected |
| B-T5 | Triage and fix bugs | Address critical issues | Bugs fixed |
| B-T6 | Iterate on UX | Improve based on feedback | UX improved |
| B-T7 | Measure success metrics | NPS, WAU, requests/family | Metrics tracked |
| B-T8 | Decide go/no-go for launch | Review all metrics | Decision made |
| B-T9 | Submit to App Store | Full release | Submitted |
| B-T10 | Submit to Play Store | Full release | Submitted |
| B-T11 | Product Hunt launch | Launch post | Posted |
| B-T12 | Announce on Twitter/X | Launch announcement | Posted |

---

## Epic Success Criteria Summary

| Epic | E2E Tests | Performance | Security |
|------|-----------|-------------|----------|
| E1: Foundation | CI passes | Build < 5min | Env vars secured, rate limiting |
| E2: Auth | Auth E2E | Login < 2s | Token validation, XSS prevention, RLS |
| E3: Family Profile | Onboarding E2E | Profile load < 500ms | Input validation, encryption at rest |
| E4: Voice Pipeline | Voice E2E | STT < 3s, TTS < 2s | Audio not stored, secure upload |
| E5: AI Integration | AI E2E | First token < 1s | Prompt injection prevention, cost tracking |
| E6: Safety | Red team suite (100% block) | Validation < 100ms | Audit log immutability |
| E7: Meal Planning | Meal E2E + safety integration | Plan generation < 30s | Safety validation on all output |
| E8: Task System | Task E2E | Status update < 500ms | Task isolation per family |
| E9: Schedule | Calendar E2E + token refresh | Calendar fetch < 2s | OAuth token encryption |
| E10: Trip Planning | Trip E2E | Itinerary < 45s | No PII in travel queries |
| E11: Offline | Offline E2E | Cache read < 100ms | Encrypted local storage |
| E12: Accessibility | A11y audit pass | - | - |
| E13: Analytics | Events tracked | - | No PII in analytics |
| E14: Launch | Full E2E suite | Load test 100 users | OWASP checklist pass |
| E15: History | History E2E | Search < 500ms | Pagination secure |

---

## Task Dependencies

```mermaid
graph TD
    E1[E1: Foundation] --> E2[E2: Auth]
    E2 --> E3[E3: Family Profile]
    E2 --> E4[E4: Voice Pipeline]
    E3 --> E5[E5: AI Integration]
    E4 --> E5
    E5 --> E6[E6: Safety System]
    E6 --> E7[E7: Meal Planning]
    E5 --> E8[E8: Task System]
    E8 --> E7
    E3 --> E9[E9: Schedule Skill]
    E8 --> E9
    E8 --> E10[E10: Trip Planning]
    E8 --> E11[E11: Offline]
    E3 --> E12[E12: Accessibility]
    E2 --> E13[E13: Analytics]
    E8 --> E15[E15: History]
    E7 --> E14[E14: Launch]
    E9 --> E14
    E10 --> E14
    E11 --> E14
    E12 --> E14
    E13 --> E14
    E15 --> E14
```

---

## Risk Checkpoints

| After Sprint | Risk Check |
|--------------|------------|
| Sprint 3 | Voice→AI→response working? If not, pivot approach |
| Sprint 4 | Safety system blocking all test cases? 100% red team pass? |
| Sprint 6 | Task system reliable? Push notifications working? |
| Sprint 8 | Accessibility audit passed? Performance acceptable? |
| Sprint 9 | Legal cleared? Security review passed? Beta infrastructure ready? |
| Sprint 10 | Beta feedback positive? Ready for public? |

---

## Sprint Task Counts

| Sprint | Tasks | Notes |
|--------|-------|-------|
| Sprint 1 | 28 | Foundation + Auth Part 1 |
| Sprint 2 | 24 | Family Profile + Voice Part 1 |
| Sprint 3 | 27 | Voice TTS + AI Integration |
| Sprint 4 | 27 | Safety System + Analytics foundation |
| Sprint 5 | 29 | Meal Planning + Task System Part 1 |
| Sprint 6 | 30 | Notifications + Schedule + Analytics events |
| Sprint 7 | 23 | Trip Planning + Offline |
| Sprint 8 | 27 | Accessibility + History + Analytics dashboards |
| Sprint 9 | 29 | Launch Prep |

Average: ~27 tasks per sprint (balanced)

---

*Implementation Plan v2.0*
*Last updated: 2026-03-01*
*Changes: Incorporated subagent review feedback - added missing tasks (encryption, RLS, rate limiting, prompt injection, red team test breakdown, security audit breakdown), rebalanced sprints, fixed dependencies, added E15 for History*
