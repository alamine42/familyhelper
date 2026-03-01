## E1-T1: Initialize monorepo with pnpm workspaces

type: task
priority: P0
labels: sprint-1, foundation, setup
parent: familyhelper-tt0

Create root package.json, pnpm-workspace.yaml with `apps/mobile`, `apps/api`, `packages/shared`

**Validation:** `pnpm install` succeeds, all workspaces detected

---

## E1-T2: Create Expo React Native app

type: task
priority: P0
labels: sprint-1, foundation, mobile
parent: familyhelper-tt0

`npx create-expo-app apps/mobile --template expo-template-blank-typescript`

**Validation:** `pnpm --filter mobile start` launches Expo dev server

---

## E1-T3: Create Node.js API with Express

type: task
priority: P0
labels: sprint-1, foundation, api
parent: familyhelper-tt0

Initialize `apps/api` with TypeScript, Express, basic health endpoint

**Validation:** `curl localhost:3001/health` returns 200

---

## E1-T4: Create shared types package

type: task
priority: P0
labels: sprint-1, foundation, types
parent: familyhelper-tt0

`packages/shared` with TypeScript types for User, Family, Task, etc.

**Validation:** Types importable from both mobile and api

---

## E1-T5: Configure ESLint + Prettier

type: task
priority: P1
labels: sprint-1, foundation, tooling
parent: familyhelper-tt0

Shared config for all packages, pre-commit hooks with husky

**Validation:** `pnpm lint` runs on all packages, pre-commit hook triggers

---

## E1-T6: Set up GitHub Actions CI

type: task
priority: P1
labels: sprint-1, foundation, ci
parent: familyhelper-tt0

Lint, typecheck, test on PR

**Validation:** PR triggers CI, shows green check

---

## E1-T7: Configure environment variables

type: task
priority: P0
labels: sprint-1, foundation, config
parent: familyhelper-tt0

`.env.example` for all packages, dotenv setup

**Validation:** App reads env vars correctly

---

## E1-T8: Set up Railway project

type: task
priority: P0
labels: sprint-1, foundation, deploy
parent: familyhelper-tt0

Create Railway project, link to GitHub, configure auto-deploy for API

**Validation:** Push to main deploys API to Railway

---

## E1-T9: Create Supabase project

type: task
priority: P0
labels: sprint-1, foundation, db
parent: familyhelper-tt0

Set up Supabase project, get connection strings

**Validation:** Can connect to Supabase from local API

---

## E1-T10: Write Sprint 1 E2E test spec

type: task
priority: P2
labels: sprint-1, foundation, testing
parent: familyhelper-tt0

Define what the sprint demo should verify

**Validation:** Test spec document exists

---

## E1-T11: Set up database migration workflow

type: task
priority: P0
labels: sprint-1, foundation, db
parent: familyhelper-tt0

Configure Supabase migrations, Railway deploy hooks, rollback procedures

**Validation:** Migration runs on deploy

---

## E1-T12: Implement API rate limiting middleware

type: task
priority: P0
labels: sprint-1, foundation, security
parent: familyhelper-tt0

100 requests/minute per user, 10 auth attempts/minute per IP

**Validation:** Rate limits enforced, 429 returned when exceeded

---

## E2-T1: Configure Supabase Auth in API

type: task
priority: P0
labels: sprint-1, auth, api
parent: familyhelper-1tx

Install @supabase/supabase-js, configure client

**Validation:** Supabase client initializes without errors

---

## E2-T2: Create auth middleware

type: task
priority: P0
labels: sprint-1, auth, api
parent: familyhelper-1tx

Express middleware to verify Supabase JWT, extract user

**Validation:** Middleware rejects invalid tokens, passes valid ones

---

## E2-T3: Create User table migration

type: task
priority: P0
labels: sprint-1, auth, db
parent: familyhelper-1tx

SQL migration for users table (id, email, familyId, role, etc.)

**Validation:** Migration runs, table created in Supabase

---

## E2-T4: Implement Row Level Security policies

type: task
priority: P0
labels: sprint-1, auth, security
parent: familyhelper-1tx

RLS policies ensuring users only access their own family's data

**Validation:** RLS active, cross-family access blocked

---

## E2-T5: Implement signup API endpoint

type: task
priority: P0
labels: sprint-1, auth, api
parent: familyhelper-1tx

POST /auth/signup creates user in Supabase + our users table

**Validation:** Test: signup returns user object, user in DB

---

## E2-T6: Implement login API endpoint

type: task
priority: P0
labels: sprint-1, auth, api
parent: familyhelper-1tx

POST /auth/login returns JWT

**Validation:** Test: login with valid creds returns token

---

## E2-T7: Install Supabase in mobile app

type: task
priority: P0
labels: sprint-1, auth, mobile
parent: familyhelper-1tx

Configure @supabase/supabase-js in React Native

**Validation:** Supabase client initializes

---

## E2-T8: Create auth context/provider

type: task
priority: P0
labels: sprint-1, auth, mobile
parent: familyhelper-1tx

React context for auth state, persist session

**Validation:** Auth state persists across app restarts

---

## E2-T9: Build signup screen UI

type: task
priority: P0
labels: sprint-1, auth, mobile, ui
parent: familyhelper-1tx

Email/password form, validation, error handling

**Validation:** UI renders, validation works

---

## E2-T10: Build login screen UI

type: task
priority: P0
labels: sprint-1, auth, mobile, ui
parent: familyhelper-1tx

Email/password form, forgot password link

**Validation:** UI renders, can navigate to signup

---

## E2-T11: Implement Sign in with Apple

type: task
priority: P1
labels: sprint-1, auth, mobile
parent: familyhelper-1tx

Apple auth flow with Supabase

**Validation:** Test on iOS device, auth completes

---

## E2-T12: Implement Sign in with Google

type: task
priority: P1
labels: sprint-1, auth, mobile
parent: familyhelper-1tx

Google auth flow with Supabase

**Validation:** Test on Android/iOS, auth completes

---

## E2-T13: Create home screen shell

type: task
priority: P0
labels: sprint-1, auth, mobile, ui
parent: familyhelper-1tx

Empty home screen shown after login

**Validation:** After login, user sees home screen

---

## E2-T14: Add logout functionality

type: task
priority: P0
labels: sprint-1, auth, mobile
parent: familyhelper-1tx

Logout button, clear session

**Validation:** After logout, user sees login screen

---

## E2-T15: Write auth unit tests

type: task
priority: P1
labels: sprint-1, auth, testing
parent: familyhelper-1tx

Test signup, login, token validation

**Validation:** All tests pass

---

## E2-T16: Write auth E2E test

type: task
priority: P1
labels: sprint-1, auth, testing
parent: familyhelper-1tx

Detox test: signup → login → home

**Validation:** E2E test passes
