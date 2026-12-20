# SECOND SELF — GAME.md
## Product contract
ChatGPT account is the exclusive identity provider for the intended public social virtual world. Local development accounts are isolated placeholders, never a production alternative. No real-money economy in V0.1. A public ChatGPT profile link, if added, will be optional and self-declared until a verified API exists. Do not conflate profile visibility and identity authorization. No access to chat histories, memory, Dots or plan allowances is assumed.

## Core loop
Arrive → walk → explore → meet → earn credits → personalize apartment → return. V0.1 verifies the loop with three rooms, one bounded quest and three furniture objects. Original 2.5D isometric design with muted green, cream, lime accents. No copying Habbo/Second Life assets. The plaza is a small map, not a seamless open world.

## Architecture decision
FORGE vertical slice: standard-library Python HTTP/SQLite + Canvas + plain JavaScript. Zero external runtime dependencies, no CDN, no package downloads, works on a local Windows system with Python. Grid map and BFS, server authoritative one-cell move, collision and wallet. Polling is deliberately transitional. Move to Phaser and Colyseus after transport and product-loop benchmarks, rather than assuming latest library APIs without validation. Keep the world schema separate from rendering. Future scale: fixed ticks, WebSocket rooms, server authoritative movement, spatial interest, persistent account data, horizontal room instances and observability.

## V0.2 acceptance gates
- Approved SIWC client with exact registered callback; issuer, audience, signature, expiry, state, nonce and PKCE verification, session hardening and no dev routes in public builds.
- Two actual independent networked browser clients; reconnect without losing furniture; malformed and rate-limited actions; load test before expansion.
- Avatar customization, first room decoration loop, move/remove furniture, invitation and consent-based friends.
- Privacy/retention review, blocking/reporting, moderation escalation, accessibility and age policy. Report logs alone are not moderation.
- Original art pipeline, richer world, cross-device manual tests, no unlicensed assets. No AI features until budget, behavior policy and evaluations exist.
