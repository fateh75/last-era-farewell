# The Last Era Farewell

A Next.js starter rebuild based on the supplied screen recording. It recreates the dark black-and-gold organizer console, PIN gate, pass issuing, printable QR passes, guest register, gate scanner, and valid / already-used / revoked states.

## Run locally

1. Install Node.js 20 or newer.
2. In this folder run `npm install`.
3. Run `npm run dev` and open http://localhost:3000.

First-run demo PIN: **2468**. Change it in Settings.

## Deploy to Vercel

1. Create a GitHub repository and upload this project folder.
2. Import that repository at https://vercel.com/new.
3. Keep the default Next.js build settings and deploy.

## Important data/security note

This first runnable version is a browser-local starter: passes and the PIN are stored in localStorage on the device/browser that creates them. This is useful for a local demo, but it is **not yet a shared multi-device production system**. A browser PIN is not secure authentication, and localStorage data is not a server backup. Before using it for a live event with multiple gate devices, connect a Supabase database and server-side organizer authentication, then enforce one-time admission in a server-side transaction. Do not put a Supabase service-role key in browser code.

## Features included

- Organizer PIN gate (initial PIN 2468)
- Change PIN in Settings
- Create guest passes with unique IDs and QR codes
- Print / save pass using the browser print dialog
- Searchable guest register
- Revoke a pass
- Scan QR codes using a device camera (HTTPS required for camera access in production)
- Manual pass-ID lookup
- Confirm admission once; subsequent checks show ALREADY USED
- Revoked passes show REVOKED
- Responsive desktop and mobile layout

## Notes from the reference recording

The recording showed the product name “The Last Era Farewell”, organizer PIN access, a New Pass form, register table, gate scanner, and three admission outcomes: VALID · ADMITTED, ALREADY USED, and REVOKED. This project reproduces those visible workflows; it does not contain the original Emergent source code or hidden server logic.
