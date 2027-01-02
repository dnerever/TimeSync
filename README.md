# TimeSync

A web app for finding a time that works for two people without giving up your calendar. You mark when you're free on a week grid, then share it as a link or a QR code. Whoever opens it sees your open times in their own time zone. If they have marked their own availability too, they see the times you both have free.

There are no accounts and no database. Your availability is saved in your browser, and a shared link carries it after the `#`, which browsers don't send to the server.

![A shared link open in TimeSync, listing the times both people are free with an Add to calendar button next to each](docs/images/overlap.png)

## What works now

- Mark free time by dragging on a week grid, with the keyboard, or with presets such as mornings and evenings. A range can be 1 to 4 weeks, in 15-minute steps.
- Share as a link or QR code, or save the QR code as an image.
- Open a shared link to see the times converted to your time zone.
- Compare a shared link with your own availability and list the overlaps of 30 minutes or more.
- Save an overlap as an `.ics` file to add to a calendar app.

A shared link is a snapshot. It can't be updated or revoked, so you send a new one when your plans change.

Calendar import, offline support and a privacy page are planned but not on `main` yet. There is no hosted version yet.

## Run it locally

You need Node.js 24 or newer.

```bash
npm ci
npm run dev
```

Then open the address Vite prints, usually `http://localhost:5173`.

## Tests and checks

```bash
npm test
npm run typecheck
npm run format:check
npm run build
```

The tests use Node's built-in test runner. They cover the share format, time zones and daylight saving changes, overlap calculation, `.ics` output, and QR code generation. There are no browser tests yet.

## How it's organized

- [`packages/core`](packages/core): the logic, in plain TypeScript with no UI. This includes the share format, grid, overlap and `.ics` code.
- [`apps/web`](apps/web): the web app, built with React, TanStack Router and Vite.
- [`docs/PLAN.md`](docs/PLAN.md): the design decisions, payload format and milestones.

Availability is packed into a compressed binary format so the QR code stays small enough to scan from a phone screen. The format has a version number, so links already shared can keep working if it changes.
