# RoPort

An unofficial rebrand + modification of the Rubiks-Head Roblox WebPort. Original code and engine integration by [Rubiks-Head](https://github.com/Rubiks-Head/Roblox-Webport). The original license remains in LICENSE. Not affiliated with Roblox Corporation.

## Disclaimer

This is a clone + remake + rebrand, but ≠ a direct copy that I am claiming as mine.

This also requires a VPS.

I sell good VPS for cheap via. bitcoin, dm me on discord @oncecherished.

## Setup

The original configuration, runtime and commands are unchanged. Node.js 18+ is specified by the upstream package. HTTPS and the original WebTransport/QUIC setup are required. The engine is not bundled in this source archive. See the original core documentation and configuration example for runtime prerequisites.

Existing commands: `npm start`, `npm run build`, `npm run sync`, `npm run fetch-engine`. The original direct player route `/play?id=<gameId>` remains unchanged.

## RoPort changes

- Redesigned landing page and player branding.
- Place ID or Roblox game URL input, with validation.
- Device-local recent place history with a clear button.
- Fixed landing script module declaration for existing top-level await.

## Security

This upstream project uses sensitive account session credentials. Do not share them or expose a server configured with a personal account to the public. This fork does not add credential collection or logging. Live gameplay and upstream compatibility have not been verified.
