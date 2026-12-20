# SECOND SELF — District 01

**Owner:** Black Fox AI Systems  
**Original build:** V0.1, December 8, 2026  
**Handoff assembled:** December 20, 2026  
**Status:** Recovered playable frontend and original specifications; backend source not recovered.

## 1. Mission

ChatGPT is where you think. SECOND SELF is where you meet.

Build an original social virtual world for ChatGPT users, where people establish a persistent identity, meet others, explore shared spaces and personalize their own apartments. The intended public identity provider is Sign in with ChatGPT (SIWC), subject to official approval. This is an independent project, not an official OpenAI product or partnership.

## 2. Start here — instructions for any AI agent

Read this README, `GAME(1).md`, `PUNK_RECORDS_KNOWLEDGE.md`, and `punk_research_profile.json`. Inspect the original HTML before modifying anything. Preserve the existing visual identity and working game loop. Do not restart the project or substitute a generic social network. Distinguish recovered code, documented intent, and independently tested behavior. Do not claim backend, authentication, deployment or multiplayer success without evidence. Ask for the original repository if needed; if unavailable, explicitly label any new backend as a reconstruction.

## 3. Files and execution

| File | Purpose |
|---|---|
| `SECOND_SELF_Playable_Preview.html` | Original HTML/CSS/JavaScript Canvas frontend; includes solo offline fallback |
| `GAME(1).md` | Original product contract, architecture and V0.2 gates |
| `PUNK_RECORDS_KNOWLEDGE.md` | Original research, candidate technologies and decisions |
| `punk_research_profile.json` | Proposed research queries and promotion gates; not an installed integration |
| `README.md` | This consolidated handoff |

Extract the ZIP. Open the HTML in a modern browser, enter a local display name and select **Enter local development lab**. The frontend attempts the local development API and can fall back to a solo preview. No ChatGPT credentials are required. Alternatively serve the directory with `python -m http.server 8000` and open the HTML at localhost:8000; this is a static server, not the multiplayer backend. No external frontend runtime dependencies are required. Browser execution was not retested during this packaging pass.

## 4. Recovered implementation

The HTML contains an original 2.5D isometric Canvas world, responsive layout, 16×16 grid, collision rules, BFS pathfinding, click/tap and keyboard movement, three rooms (The Plaza / The Commons, Afterglow café, private apartment), resident list, room chat interface, mute/report controls, a welcome quest, virtual credits and furniture placement. Starting solo balance is 120 credits; welcome quest reward is 30; plant costs 20, sofa 45, lamp 30. The interface explicitly disables ChatGPT sign-in and labels offline mode as solo. These are source-inspection findings, not a fresh end-to-end test.

Core loop: arrive → explore → meet → earn credits → decorate → return.

## 5. Architecture and boundaries

Original architecture decision: standard-library Python HTTP server + SQLite, plain JavaScript and Canvas, server-authoritative grid movement, collision and wallet. Polling is transitional. The recovered frontend calls `/api/dev/join`, `/api/state` and `/api/action` using JSON and a bearer token. Inspect the actual client payloads before implementing any server contract. The original Python server, SQLite schema/database and tests are not in this archive. No real-money economy in V0.1. Offline state is not proof of durable multiplayer persistence.

Future candidates: Phaser, Colyseus, WebSocket rooms, fixed ticks, interpolation, spatial interest, persistent accounts and room instances. Benchmark before migration. Preserve world schema independently from renderer. Verify dependency licenses and use original art.

## 6. Social identity and ChatGPT integration

Public identity is intended to be exclusively verified ChatGPT identity. Local development names are isolated placeholders. A shareable ChatGPT profile link may be optional and self-declared until verified access exists. Never equate a public profile link with authentication. Do not assume access to private conversations, memory, Dots, account plan or API allowances. Do not collect ChatGPT passwords or tokens outside approved flows.

Proposed V0.2 social profile: display name, avatar, optional biography and public profile link, interests, apartment visibility and consent-based friends. This is a proposed extension, not recovered implementation. Require privacy settings, blocking/reporting, retention and deletion controls, moderation escalation and an age policy before public release.

Historical reference URLs (not revalidated during packaging):
- https://developers.openai.com/siwc/website
- https://developers.openai.com/siwc/request-client-id
- https://openai.com/policies/sign-in-with-chatgpt-terms/
- https://help.openai.com/en/articles/20001539-shareable-profiles-in-chatgpt

## 7. Continuation roadmap

1. **Recovery:** obtain original backend and tests if available; establish baseline; smoke-test offline frontend and document results.
2. **V0.2 Identity:** approved SIWC client, registered callback, issuer/audience/signature/expiry/state/nonce/PKCE verification as applicable, secure sessions and no public dev routes. Add profiles, avatar customization, consent-based friends and invitations; move/remove furniture.
3. **Multiplayer acceptance:** two independent browser clients, authoritative movement and wallet, reconnect and furniture persistence, malformed input/rate-limit tests and load benchmarks.
4. **V0.3 Living World:** richer original art, public rooms, moderation, accessibility and cross-device tests.
5. **V0.4 Creation:** user-generated spaces and experiences with moderation and permissions.
6. **V0.5 Civilization:** community systems and virtual economy; real-money features require separate legal and safety review.

Validate first-session quest completion, session length, return intent, real-player concurrency and room creation conversion in a consenting pilot. No validated demand, production release, official OpenAI approval or acquisition interest is established by this package.

## 8. Definition of done for the next agent

Provide a file inventory, baseline test results, a gap report, a minimal implementation plan, changes with tests, and updated documentation. Keep secrets out of the repository. Do not enable public registration until identity, privacy, moderation and security gates pass. No new AI features until budget, behavior policy and evaluations exist. No public distribution license was recovered; confirm ownership and licensing before publication.

## 9. Provenance

Four original files were recovered from the user's file library and preserved byte-for-byte. This README is newly authored. The original server source and test suite were not available in the recovered files. This is a continuation package, not a claim of a complete production repository.
