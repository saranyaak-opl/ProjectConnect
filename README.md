# ProjectConnect

A discovery and lead-generation platform for the construction and home design industry in Kerala. ProjectConnect connects homeowners, including NRIs, with verified architects, contractors, interior designers, and landscaping teams through visual project showcases and direct inquiries.

> **Status:** Phase 0 (demand validation). No application code yet.
> "ProjectConnect" is a working name and can be changed.

## Why this exists

Finding a trustworthy architect or contractor in Kerala usually depends on referrals and social media. Homeowners, especially NRIs building from abroad, struggle to compare professionals and verify credibility. Professionals, especially outside the big cities, struggle to reach qualified leads. ProjectConnect addresses both sides.

## Who it is for

- **Homeowners and NRIs** planning to build, renovate, or design a residential or commercial property in Kerala.
- **Service professionals:** architects, construction contractors, interior designers, and landscaping teams.
- **Platform admins:** the internal team handling verification, moderation, and analytics.

## Phase 1 scope

**In scope**

- Professional profiles, portfolio posts (photos, videos, renders, floor plans), and collaborator tagging
- Project feed and company search, with filters for district, budget, style, and verified status
- Direct inquiries and requirement broadcast (capped at 5 professionals, open for 7 days)
- Lead inbox with contact unlock using credits
- Reviews tied to real projects or inquiries
- Saved collections for homeowners, and NRI intake fields
- Admin verification, moderation, and per-district analytics
- Phone OTP login, notifications (in-app, WhatsApp, email), Malayalam and English, DPDP consent

**Out of scope (later phases)**

- Labor and Mistry (foreman) dispatch, attendance, wage ledger, Athidhi/Aadhaar checks
- Payments, milestone escrow, and invoicing
- Cost estimator and remote site tracking

## Roadmap

| Phase | Focus |
|---|---|
| 0 | Validate demand through surveys and interviews |
| 1 | Define and design: final PRD, user flows, data model, wireframes |
| 2 | Build the Phase 1 MVP |
| 3 | Seed supply and run a pilot in one or two districts |
| 4 | Measure results and make a go/no-go decision |
| 5 | Labor platform: gig booking, Mistry crews, compliance, wage ledger |
| 6 | Connect both platforms, add milestones, escrow, and payments |

## Tech stack

To be decided during the design phase. Open choices:

- Mobile-first web app (PWA) or native apps
- Backend and database
- Media storage and CDN for photos and video
- WhatsApp Business API provider for notifications
- Hosting

## Getting started

Setup instructions will be added once the stack is chosen. Planned sections:

1. Prerequisites
2. Installation
3. Environment variables
4. Running locally
5. Running tests

## Repository structure

Planned layout (to be updated as the code is added):

```
projectconnect/
├── docs/            # PRD, questionnaires, wireframes, research
├── apps/            # Web app and any mobile apps
├── services/        # Backend services and APIs
├── infra/           # Deployment and infrastructure configuration
└── README.md
```

## Documentation

- Product Requirements Document, Phase 1 (v2.0)
- Manpower gap questionnaire for architects
- Homeowner and NRI questionnaire

Add links to these files in `docs/` once they are stored in the repository.

## Data protection

The platform will hold personal data and verification documents, so it is designed around India's Digital Personal Data Protection Act, 2023: consent at sign-up, restricted access to documents, and a deletion process.

## Contributing

Contribution guidelines (branching, code style, pull requests) will be added when development starts.

## License and contact

License: to be decided.
Contact: Onepixlab
