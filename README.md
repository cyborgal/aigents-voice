
# AIGents Voice

A self-service AI voice platform that helps mortgage loan officers manage leads, automate outreach, handle inbound and outbound calls, and track customer interactions from one centralized dashboard.

Built with Next.js, TypeScript, Tailwind CSS, and Supabase.

**Live app:** https://aigents-voice.vercel.app  
**Interactive demo:** https://aigents-voice.vercel.app/demo

## Overview

AIGents Voice makes it easy for mortgage professionals to configure and manage AI-powered calling agents without technical expertise.

The platform brings together lead management, calling activity, agent configuration, and performance insights in a streamlined workspace.

### Key features

- **AI voice agents:** Configure agents for inbound and outbound customer conversations.
- **Lead management:** View, organize, and initiate outreach to eligible leads.
- **Call history:** Track conversations, call outcomes, and available summaries.
- **Business settings:** Manage agent preferences, business information, and calling availability.
- **Analytics dashboard:** Monitor calling activity, lead engagement, and operational performance.
- **Secure workspaces:** Account authentication and tenant-isolated data access.
- **Interactive demo:** Explore the platform without creating an account.

## Current status

The application includes:

- User registration, authentication, and session management
- Secure, tenant-isolated workspaces
- Persistent onboarding and agent configuration
- Agent activation and status management
- Protected call initiation APIs
- Lead management and call history
- Conversation summaries and call details
- Business settings and calling preferences
- Responsive dashboard and interactive demo

The platform supports both demonstration and live operating modes.

New workspaces begin in demo mode, allowing users to explore the interface and simulated calling features. Authorized workspaces can be configured for live integrations through secure backend services.

Some features, including billing, transcript retrieval, recording access, and expanded analytics, are planned for future releases.

## Local development

### Requirements

- Node.js 22.13+ (Node.js 24 recommended)
- npm

### Installation

```sh
npm ci
cp .env.example .env.local
npm run dev
```

Open http://localhost:3000.

The interactive demo is available at http://localhost:3000/demo without an account.

### Environment configuration

Configure the required variables in `.env.local`.

| Variable | Purpose |
| --- | --- |
| `NEXT_PUBLIC_APP_URL` | Canonical application URL |
| `NEXT_PUBLIC_SUPABASE_URL` | Database service URL |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Public authentication/database key |
| `SUPABASE_SECRET_KEY` | Server-only database credentials |
| `VOICE_MODE` | Demo or live operating mode |
| `VOICE_API_TOKEN` | Secure backend API authentication |
| `VOICE_ACTIVATE_URL` | Agent activation service endpoint |
| `VOICE_CALL_URL` | Call initiation service endpoint |
| `VOICE_HISTORY_URL` | Call history and usage service endpoint |
| `VOICE_SETTINGS_URL` | Agent and business settings endpoint |
| `VOICE_TEST_ALLOWLIST` | Approved test destinations |

Never commit `.env.local`, API tokens, service credentials, or customer information.

The `.env.example` file contains variable names only.

## Architecture

AIGents Voice uses a modular architecture that separates the user-facing application from its underlying voice and automation services.

### Frontend

- Next.js App Router
- TypeScript
- Tailwind CSS
- Responsive, component-based interface

### Authentication and data

- Secure user authentication and session management
- Tenant-isolated relational database
- Row-level security policies
- Server-side authorization and input validation

### Voice services

The application communicates with backend services through authenticated API endpoints.

These services handle agent activation, call initiation, conversation events, and operational data synchronization.

The integration layer is designed to support evolving voice infrastructure without requiring major changes to the application interface.

See [integration documentation](docs/integrations.md) for development contracts.

## Security and access control

Security measures include:

- Authenticated API access
- Tenant ownership verification
- Row-level database security
- Server-side credential management
- Input validation and request origin checks
- Calling consent and eligibility checks
- Rate limiting and duplicate-request protection
- Restricted calling permissions during testing
- Masked phone numbers in stored call records

Sensitive operations are performed server-side. Client applications do not have direct access to privileged credentials or protected backend functionality.

## Database

Database schema and migrations are maintained in `supabase/migrations/`.

For initial setup, apply:

```text
supabase/migrations/202611080001_initial.sql
```

See [database documentation](docs/database.md) for schema details and verification procedures.

The current MVP associates each authenticated user with one business workspace.

Protected data is accessible only through authorized application workflows.

## Voice integration

Voice functionality is accessed through a dedicated backend integration layer.

The application supports:

- Agent registration and activation
- Secure outbound call initiation
- Configurable calling windows
- Lead-specific calling actions
- Conversation activity synchronization
- Call history and available summaries
- Usage and performance reporting

Live calling requires appropriate authorization, valid recipient information, and compliance with configured calling restrictions.

The integration layer is maintained in `src/lib/voice.ts`.

## Deployment

The application is deployed on Vercel and supports standard Next.js deployment workflows.

```sh
npx vercel login
npx vercel link --project aigents-voice
npx vercel deploy --prod --yes
```

Configure production environment variables securely through the deployment platform.

Ensure the public application URL and authentication redirect settings match the production domain.

Never expose server-only credentials through public environment variables.

## Testing and validation

Run the following commands to validate the application:

```sh
npm test
npm run typecheck
npm run build
```

For local integration testing in demo mode:

```sh
node --env-file=.env.local scripts/smoke-test.mjs
```

Automated tests cover:

- Authentication and session handling
- Input validation
- Tenant isolation
- Calling permissions and restrictions
- Timezone-aware calling windows
- Rate limiting and idempotency
- Error handling
- Demo/live environment separation

Additional production verification is required for features dependent on external services.

## Roadmap

- Expanded inbound and outbound voice capabilities
- Self-service agent customization
- Advanced conversation analytics
- Recording and transcript management
- Automated follow-up workflows
- Flexible calling campaigns and scheduling
- Usage-based billing
- Additional CRM and business integrations

---

**AIGents Voice** — AI-powered conversations, simplified.
