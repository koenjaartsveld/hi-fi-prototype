# Jammed — High-Fidelity Prototype

Repository for the Jammed high-fidelity prototype.

Jammed is a routine-aware travel assistant concept. It helps users anticipate disruptions to their usual journeys and compare alternative ways to travel, including estimated journey time, cost, and operational CO₂ emissions.

## Source baseline

The project was exported from Figma Make (Stage1) and committed to this repository.

- `index.html` contains the prototype UI, styling, and client-side behaviour.
- `package.json`, `pnpm-lock.yaml`, and `vite.config.ts` provide the Vite/React project configuration.
- `.figma/` contains the Figma Make helper scripts and configuration. Preserve this directory structure when working with the project.
- `Stage1.zip` is retained as an untouched copy of the original export.

There is no separate `src/` directory in this export; the application is currently contained in the root `index.html`.

## Current status

The extracted project files and Figma Make configuration have been checked in GitHub. The original ZIP is also retained.

**Build verification has not yet been performed.** No claim is made that the project currently builds or that its integrations are live.

## Prototype limitations

The prototype uses illustrative/sample journey data. Calendar and transport-provider integrations, live routing, GPS navigation, and live location tracking are not implemented as live services.

## Development approach

Use the existing Figma Make export as the baseline. Preserve the current design and intended interactions unless a change is explicitly agreed. Verify changes incrementally and document any limitations.
