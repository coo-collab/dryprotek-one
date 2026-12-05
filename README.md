# DryProTek One

**Operations and control app for a water-damage and restoration company.** Built as a PWA with Grok Build and operated by a team of people and AI bots through the same REST API.

Live app: https://dryprotek-one.grok.me  (login required; no public data in this repository)

> This is a showcase repository: product description, architecture and changelog. It contains no source code, no client or lead data and no credentials.

## What it is

DryProTek One is the single place where a restoration company runs its day: it captures leads, turns them into insurance claims or projects, follows each claim through the insurance process, produces estimates, tracks collections, and keeps the field and office teams talking. Every screen has a matching API endpoint, so AI assistants can work next to the staff with exactly the permissions they are given.

## Modules

| Module | What it does |
|---|---|
| **Leads wizard** | Guided lead intake with hot / warm / cold pre-qualification and human review. A converted lead opens a Claim or a Project with a link back. |
| **Reclamos (Claims)** | List and 4-column drag-and-drop board (Received, Insurance review, Litigation, Closed), loss-type filters (roof, water leak, fire, mold), claim file with tabs and timeline, document checklist per stage, tasks and SLA alerts. |
| **Proyectos (Projects)** | Three project types (Home Improvement, Commercial, Cash restoration), Active / Closed state, simple Home Improvement file. |
| **Estimación** | Estimates connected to the claim, including DryLink estimate requests. |
| **Boletín** | Daily and ad-hoc territory bulletins. |
| **DryLink** | Internal messaging and group video calls between offices, chiefs and assistants. |
| **B2B packs** | Prospect packs for partner outreach (property managers, plumbers, insurance agents). |
| **Chat Mesa** | Team chat with files, voice notes and polls, plus an assistant for the collections team. |
| **Finanzas** | Invoices, payments, balances, aging buckets (0-30, 31-60, 61-90, 90+), and per-channel attribution: leads, booked, invoiced value and conversion by lead source. |
| **RBAC** | Roles per office and franchise, franchise-level visibility, and scoped API keys for bots. |

## Architecture (high level)

- **Built with** Grok Build (prompt-driven app generation), shipped as a **PWA** installable on desktop and phone.
- **REST API** under `/api/v1` with an OpenAPI description, used by the UI and by bots alike.
- **RBAC with bot API keys**: each bot has its own key and role. Bots can read and update, but destructive actions (delete, close a claim) are blocked for them by the server.
- **Postgres branch** persistence (managed Postgres), with an audit log of changes.
- **Additive changes only**: stages, fields and types are added without batch rewrites of existing records.

## How AI bots operate it

DryProTek runs a small team of AI assistants (a COO chief, franchise and collections assistants, an estimating assistant, an info assistant). They authenticate with their own API keys, read leads, claims and finances, add notes and documents, ask the insurance-suggestion endpoint for carrier hints, and report back to the humans. A human approves anything external or irreversible. Work orders for the app itself are written as numbered change orders (LANZ-xx), pasted into Grok Build, tested through the API and the installed PWA, and published only after a PASS and an explicit yes from the founder.

## Changelog of change orders (LANZ)

- **28** Collections assistant screen with its own chat thread for the collections lead.
- **29** Collection chat gains files, voice notes, polls and a fix for duplicate replies.
- **30 / 30b / 30d** Hotfix series that restored sending in the collection chat.
- **30e** Webhook and real voice notes for the collections assistant.
- **31 / 31b** Single consolidated collection chat order, plus recovery of attachments and old messages.
- **32** Collections bot gets read and update access to claims, notes and billing documents without delete rights.
- **33** Read-only "Status" panel for the health of the app.
- **34** Chiefs room wakes every chief, and the franchise chief joins.
- **35** Hotfix for leads and claims that disappeared after a redeploy; persistence verified.
- **36** DryLink estimates no longer auto-reply from the estimating bot.
- **38** Claim stage now saves, and claims can be assigned to an owner.
- **39** Group video calls in the chiefs room.
- **40** Permanent build rules for the generator, so every order follows the same safety rules.
- **41** Lead pre-qualification form (hot / warm / cold plus human review).
- **42** Official claim stage catalog, collection status and milestone dates.
- **43** Structured insurance data on claims: carrier, claim number, policy, adjuster, loss type.
- **44** Claims list plus stage board, filters and saved views.
- **45** Claim file with header, tabs and a timeline.
- **46** Per-stage document checklist with file slots.
- **47** Real collections: invoices, payments, balance and aging by payer, connected to Finanzas.
- **48** Tasks with owner and due date, and in-app delay (SLA) alerts.
- **49** Claims connected to leads, customers, estimates, files, photo documentation and DryLink.
- **50** Removed Admissions, "To assign" and the orange alert, without deleting any data.
- **51** Converted lead can open a Claim or a Project by hand, linked to the lead.
- **52** Franchise-level visibility enforced on the server and in the UI.
- **53** Project types Home Improvement and Commercial, with a simple Home Improvement file.
- **54** Reconnected Finanzas, desk, CRM, portal, search, notifications, files and the OpenAPI after the simplification.
- **55** Full access for the collections and info bots, insurance suggestion parser, real aging, and a signed Direction to Pay document slot.
- **56** Claims redesign: 4-column drag-and-drop board, Open / Closed filter, four loss-type chips.
- **57** Projects redesign: three types, Active / Closed, visual polish.
- **58** "How did they find us?" channel on leads, claims and projects, plus a channel report in Finanzas.

## Sección corta en español

**DryProTek One** es la app de operaciones de una empresa de restauración y daños por agua: leads, reclamos con tablero de 4 columnas, proyectos, estimación, boletín, mensajería, finanzas con aging y atribución por canal, y permisos por rol. Los asistentes de IA la operan por la misma API con llaves propias; lo irreversible lo aprueba una persona. Este repositorio es solo una vitrina: no incluye código, datos de clientes ni llaves.

---
Built by Teodorasky Garcia, Founder Partner & COO of DryProTek, with Grok Build.
