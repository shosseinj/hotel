# Hotel reservations with Next.js and Supabase

This is my study copy of **Next.js Hotel Booking** by Othmane Nissoukin. I used the project to follow a reservation from room search through authentication and booking.

The [rooms page](app/rooms/page.jsx) is the starting point for the UI. Compare the [server actions](app/_lib/actions.js) with [Auth.js configuration](auth.js) to see how data changes and user sessions are handled.

## Upstream Attribution

Original project and documentation:

https://github.com/OthmaneNissoukin/nextjs-hotel-booking

Please refer to the upstream repository for the original authorship, license, screenshots, and full setup documentation.

## Installation

Use a supported Node.js release and install the locked dependencies:

```bash
npm ci
cp env.local.sample .env.local
npm run dev
```

Populate `.env.local` with your own Supabase, authentication, mapping, and payment configuration. Never reuse credentials shown in screenshots or upstream examples. The development server is provided by Next.js.

## Local development

Application routes and components are under `app/`; authentication is configured in `auth.js`; reusable database and service code follows the upstream project structure. Use `npm run lint` and `npm run build` before publishing changes. Functional behavior and setup conventions remain those of the attributed upstream application unless a local commit clearly documents a modification.
