# HYWAIZ — Highway Roadside & Emergency Assistance

**We Prioritise Your Driving Comfort.** Wherever the highway takes you, HYWAIZ is there to help.

A web platform by [Ashutosh](https://github.com/ashu27may2004-max) built with Next.js 14 (App Router), TypeScript, Tailwind CSS, Framer Motion and React Three Fiber.

> [!IMPORTANT]
> **Project showcase · Demo only**  
> This page cannot take bookings, process payments or dispatch emergency services. The application source code is private. The setup instructions below require a separate copy of the application.

![HYWAIZ concept map showing a service partner on the way to a driver](https://raw.githubusercontent.com/ashu27may2004-max/ashu27may2004-max/main/hywaiz-preview.svg)

*Concept preview of the driver’s tracking screen.*

[Features](#features) · [Demo walkthrough](#demo-walkthrough) · [Integrations](#integrations-and-demo-behaviour) · [Setup](#local-setup) · [Architecture](#architecture) · [Launch checklist](#production-checklist)

## Features

| Area | What the platform does |
| --- | --- |
| **Roadside assistance** | Drivers sign in with an OTP, share GPS coordinates or enter a location, select a vehicle and describe the problem. They can upload photos or videos, review the summary and complete the ₹150 booking step to receive a booking ID. Demo payments charge nothing. |
| **Live tracking** | A Leaflet map shows the partner’s GPS position with a smoothly moving vehicle marker. Drivers can follow the route, distance, ETA and eight-stage timeline, or call, chat and cancel. |
| **Operations** · `/admin` | Staff review statistics, verify requests and partners, assign or reassign the nearest partner, override statuses, add notes and record refunds. The dashboard includes an emergency desk, network map and complaint tickets with live replies. |
| **Service partners** · `/partner` | Partners register with ID, set availability and accept or reject jobs. Before leaving, they can review photos and recommended tools. During a job, they can navigate, share GPS, update progress and upload completion photos. |
| **Emergency coordination** · `/emergency` | The design includes a direct 112 call option, a short request form without login, alerts to nearby verified hospitals, provider-confirmed ambulance tracking and direct calling. The demo does not arrange real emergency care. |
| **Public website** | Generated highway artwork, an optional 3D drive, a service catalogue with 3D illustrations, a road-themed How It Works guide, user guide, About and Nearby Hospitals. Customer Care includes FAQs, tickets, WhatsApp and chat. |

## Built with

<img width="164" src="https://raw.githubusercontent.com/ashu27may2004-max/ashu27may2004-max/main/stack/typescript.svg" alt="TypeScript"> <img width="164" src="https://raw.githubusercontent.com/ashu27may2004-max/ashu27may2004-max/main/stack/nextdotjs.svg" alt="Next.js"> <img width="164" src="https://raw.githubusercontent.com/ashu27may2004-max/ashu27may2004-max/main/stack/react.svg" alt="React"> <img width="164" src="https://raw.githubusercontent.com/ashu27may2004-max/ashu27may2004-max/main/stack/tailwindcss.svg" alt="Tailwind CSS"><br>
<img width="164" src="https://raw.githubusercontent.com/ashu27may2004-max/ashu27may2004-max/main/stack/leaflet.svg" alt="Leaflet"> <img width="164" src="https://raw.githubusercontent.com/ashu27may2004-max/ashu27may2004-max/main/stack/threedotjs.svg" alt="Three.js"> <img width="164" src="https://raw.githubusercontent.com/ashu27may2004-max/ashu27may2004-max/main/stack/nodedotjs.svg" alt="Node.js"> <img width="164" src="https://raw.githubusercontent.com/ashu27may2004-max/ashu27may2004-max/main/stack/prisma.svg" alt="Prisma">

React Leaflet handles maps, while Three.js, React Three Fiber and Drei render the vehicles. The demo stores requests in JSON. A separate Prisma schema models the data for PostgreSQL.

## Demo walkthrough

1. **Customer** — Open `/request`, add the location, vehicle and issue, then confirm the simulated payment. No money changes hands.
2. **Operations** — Open **Requests**, choose **Mark verified** and assign a partner.
3. **Partner** — Accept the job and select **Start journey**. On a laptop, **Simulate drive to customer** moves the marker on the customer’s map.
4. **Completion** — Select **Reached**, **Start service** and **Completed**. Completion photos are optional.

**Emergency simulation** — In a test environment, open `/emergency` without signing in. At the operations desk, use **Handle now** and **Provider confirmed** to explore the simulated workflow. **Simulate ambulance movement** is optional. Do not place a real emergency call during testing.

## Integrations and demo behaviour

Simulations carry a **DEMO** label. The table describes the application’s integration points and their behaviour when providers are unavailable or unconfigured.

| Capability | Application behaviour | Demo or fallback |
| --- | --- | --- |
| OTP authentication | HMAC-hashed codes, five-minute expiry, five attempts, 30-second resend cooldown, rate limits, signed HTTP-only JWT session via jose and role-based access | Code shown in a **Demo mode** box |
| SMS OTP | MSG91 | On-screen demo OTP when no messaging provider is configured |
| Email OTP | Resend | On-screen demo OTP when no messaging provider is configured |
| Payments | Razorpay Orders API and Checkout with server-side signature verification before confirmation | Recorded as `provider: demo`, with no charge. Disabled when Razorpay keys are present or `DEMO_MODE=false` |
| Maps | Leaflet, OpenStreetMap tiles without an API key, pin selection, animated markers and vehicle heading | Same map interface |
| Routing and ETA | OSRM-compatible server provides road routes and travel times | Labelled straight-line distance without an ETA |
| GPS | Browser Geolocation on customer request and `watchPosition` for partners on active jobs | Labelled drive and ambulance simulations |
| Uploads | Type and size validation, UUID filenames, signed-in access and optional private Supabase Storage | Local files in `data/uploads/` |
| Hospitals | The directory lists verified providers | Sample hospitals labelled **Demo data** with non-dialable placeholder numbers |
| Emergency dispatch | The workflow alerts nearby verified providers. Operations must record provider confirmation before showing **Ambulance confirmed** | Simulation only in this demo |
| Calling | `tel:` links for 112, support, partners, hospitals and ambulances | Configurable placeholder support number. Call links can still open a real dialler. |

## Local setup

<details>
<summary><strong>Quick start, manual installation and demo accounts</strong></summary>

### Quick start

Use Node.js LTS and test data only. From the extracted **private application folder**, run the following command.

```bash
node demo.mjs
```

Open `http://127.0.0.1:3000`. See `START-HERE.txt` in the application package for details. Chat connects to the operations inbox. A person handles replies.

### Manual setup

```bash
npm install
cp .env.example .env.local
npm run dev
```

Open `http://localhost:3000`. The default development setup displays **DEMO MODE**.

### Demo accounts

These are sample identities for the local demo only. When no SMS or email provider is configured, the OTP appears on screen in the **Demo mode** box.

| Role | Local test login | Destination |
| --- | --- | --- |
| Customer | A test email or valid Indian mobile format, e.g. `9876543210` | `/my-requests` |
| Operations / customer care | `9000000001` via `ADMIN_PHONES` | `/admin` |
| Seeded service partner | `9000000002` | `/partner` |

The application creates and seeds `data/db.json` on first run. Deleting this file resets local demo records. Uploads are stored separately in `data/uploads/`.

</details>

<details>
<summary><strong>Environment variables and provider configuration</strong></summary>

See `.env.example` in the private application. Only configuration names are listed here. Keep live credentials and personal contact details out of this repository.

| Variable | Purpose |
| --- | --- |
| `AUTH_SECRET` | Production secret of at least 32 characters for signing sessions and hashing OTPs |
| `DEMO_MODE` | Enables demo fallbacks when true. Defaults to on in development and off in production. Set to `false` for production. |
| `ADMIN_PHONES` | Comma-separated list of 10-digit numbers assigned the operations role |
| `NEXT_PUBLIC_SUPPORT_PHONE`, `NEXT_PUBLIC_SUPPORT_WHATSAPP` | Public support contacts |
| `MSG91_AUTH_KEY`, `MSG91_TEMPLATE_ID` | SMS OTP integration and registered DLT template for India |
| `RESEND_API_KEY`, `OTP_EMAIL_FROM` | Email OTP delivery |
| `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`, `NEXT_PUBLIC_RAZORPAY_KEY_ID` | Razorpay payment configuration |
| `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `SUPABASE_BUCKET` | Private upload storage. Use a private bucket. |
| `ROUTING_URL` | OSRM-compatible routing server for road distances and ETAs |
| `NEXT_PUBLIC_TILE_URL` | Production map tile provider for higher traffic |
| `DATABASE_URL` | PostgreSQL connection for Prisma |

</details>

## Architecture

### Booking lifecycle

```mermaid
flowchart TD
    A[Awaiting payment] -->|Payment verified| B[Received]
    B -->|Customer care calls| C[Verified]
    C --> D[Assigned]
    D -->|Partner rejects| C
    D -->|Partner accepts| E[Accepted]
    E --> F[On the way]
    F --> G[Reached]
    G --> H[In progress]
    H --> I[Completed]
```

A booking may also end as `cancelled`. The server enforces transitions by role. Partners only see the customer’s phone number after accepting a job.

<details>
<summary><strong>Application structure and API responsibilities</strong></summary>

| Path | Responsibility |
| --- | --- |
| `src/app/(site)/` | Shared footer, home, services, about, customer care, hospitals, login, request wizard, `track/[id]`, my requests, emergency and emergency detail pages, privacy and terms |
| `src/app/admin/` | Operations dashboard for the admin role |
| `src/app/partner/` | Partner dashboard and `/join` registration |
| `src/app/api/` | OTP authentication, bookings and cancellation, payment orders, verification and demo payments, partner registration, profile and location, admin overview, partners, emergency requests, hospitals, uploads, files, support tickets and chat |
| `src/components/three/` | Procedural trucks, ambulance, van and car, hero scene, login turntable, mini ambulance and service illustrations |
| `src/components/map/` | Leaflet map and animated vehicle markers |
| `src/components/home/`, `booking/`, `ui/` | Homepage, booking steps and shared interface components |
| `src/lib/` | Types, catalogue, geolocation, routing, authentication, OTPs, payments, storage and JSON data access |
| `prisma/schema.prisma` | PostgreSQL data model |

</details>

### 3D and performance

- The vehicles use original procedural geometry. In-scene Lightformers provide reflections without external model or HDR downloads.
- The app lazy-loads canvases with `ssr: false` and pauses the hero when it leaves the viewport.
- All ten service illustrations share one WebGL canvas through Drei’s `<View>` components.
- The app caps device pixel ratio and freezes animation when visitors prefer reduced motion.

## Production checklist

<details>
<summary><strong>Remaining work before launch</strong></summary>

- [ ] **Branding** — Replace the placeholder at `public/brand/hywaiz-logo.svg` or update `LOGO_SRC` in `src/lib/config.ts`.
- [ ] **Persistent data** — Replace the local JSON store in `src/lib/db.ts`, which does not persist on serverless deployments. Prepare PostgreSQL or Supabase, review the Prisma schema, run `npx prisma db push` against the intended development database and migrate `read` and `mutate` or the route handlers to Prisma. Remove demo seed data from `src/lib/seed.ts`.
- [ ] **Live updates** — Replace 3–5 second tracking polls with Supabase Realtime or WebSockets as usage grows.
- [ ] **Rate limits** — Move per-instance limits to a shared store such as Redis or Upstash.
- [ ] **Payments** — Add a Razorpay `payment.captured` webhook as a backup and connect **Mark refunded** to the Razorpay Refunds API.
- [ ] **Call privacy** — Integrate number masking or an IVR provider such as Exotel to protect driver and partner phone numbers.
- [ ] **Emergency partners** — Formalise hospital and ambulance agreements, verify providers and enable direct confirmations through a provider app or IVR.
- [ ] **Legal review** — Review the draft Privacy Policy and Terms, including the DPDP Act 2023, booking refunds and medical coordination disclaimers.
- [ ] **Deployment** — Disable demo mode, configure a strong `AUTH_SECRET` and deploy to Vercel after the launch checks are complete.

</details>

[Back to Ashutosh’s profile](https://github.com/ashu27may2004-max)
