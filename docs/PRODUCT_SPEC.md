# GATHER — Product Specification

## Product
GATHER is a social planning platform that helps people discover experiences, create gatherings, invite people and coordinate plans together. It starts with a focused local pilot and is designed to expand city by city.

## Target users
- People organising birthdays, hangouts and outings
- Friend groups and families coordinating shared plans
- Local event organisers and venues
- People exploring activities in a new city

## MVP outcomes
A user can register, complete a profile, discover published activities, create a gathering, invite others using a shareable link, RSVP, suggest options, vote and track a simple shared budget.

## MVP modules
1. Authentication and profile management
2. Activity discovery with search, category, date and location filters
3. Event detail pages with organiser, venue, schedule and capacity
4. Gathering creation: title, description, date, place, visibility and participant limit
5. Invitation links with revocation and expiry
6. Membership and RSVP states: invited, going, maybe, declined
7. Suggestions and one-person-one-vote polls
8. Shared budget ledger with contributions and expense entries (no payment custody)
9. Reports and admin moderation
10. Responsive installable web experience

## Core data model
User, Profile, City, Place, Event, Gathering, GatheringMember, Invitation, Poll, PollOption, Vote, Budget, BudgetEntry, Report, ModerationAction.

## Access and security
Use PostgreSQL with row-level security. Private gatherings are visible only to the owner and members. Invitation tokens must be random, hashed at rest, revocable and optionally expiring. Validate all input server-side. Apply rate limits to authentication, invitations, event submissions and reports. Never store payment-card details.

## Suggested stack
Next.js App Router, TypeScript, Tailwind CSS, Supabase Auth/Postgres/Storage/Realtime, MapLibre for maps, Resend for email, Vitest and Playwright.

## Non-goals for MVP
No in-app payments, public direct messaging, ticket resale, complex recommendation AI or native mobile apps.

## Acceptance criteria
- A new user can complete the core journey on a phone.
- A gathering owner can invite people and manage membership.
- A participant can RSVP and vote.
- Private data is inaccessible to non-members through direct API calls.
- Budget totals are calculated from ledger entries, not user-supplied totals.
- Critical user journeys have automated tests.
- Seed/demo listings are visibly labelled and never represented as verified real events.

## Success measures
Track completed gatherings, invitation acceptance, RSVP completion and repeat organisers. Prioritise completed gatherings over raw registrations.
