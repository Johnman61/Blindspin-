# Blind Spin 0.10.6 — implementation and QA report

## Delivered

**Complete source implementation plus signed debug and release APKs, versionCode 15.** The existing application and its features are retained. This is a presentation redesign, not a rewrite.

The UI now uses deep charcoal surfaces, warm metal accents, layered sleeve cards, raised controls, glass-like panels and a dimensional home turntable. The physical vinyl treatment includes grooves, edge thickness, contact shadows, reflective light and a metallic centre. Motion uses CSS rather than WebGL or a new 3D runtime. Existing cosmetic themes remain usable.

Styling covers Home, modes, setup and genre/song/artist selection, gameplay and reveal, results and review, challenge join/comparison, profile/identity/achievements/themes/stats, friends/lobby/rooms, settings/relay/catalogue tools, loading, and shared dialogs/overlays. All 15 screen files and existing components remain present.

## Scope protection

- **73 source-preservation assertions passed.** Functional TS/TSX from the supplied text bundle compares exactly after stripping only enumerated root presentation classes, two decorative vinyl elements, the stylesheet import and version metadata.
- Library, state, multiplayer, internationalisation, mode and data code hashes are unchanged from the pre-edit project.
- No application dependencies added or replaced; no handlers, props, state models, APIs, clip timing, networking, routing or storage logic rewritten.
- Uploaded stylesheet is preserved exactly; refinements live in `src/arcade.css`.
- Catalogue remains the exact supplied v6 / 5,443-track file, SHA256 `e53e00f81e11197e2082d93a194de3cb3ae45bff0715e0edec277bdc072f397d`.

## Executed checks

| Check | Result |
|---|---|
| Full `npm run build` | Passed all existing build gates, including 639 EN/Pidgin translation keys, focused regression gates and TypeScript; Vite production build passed |
| New source-preservation gate | 73 assertions passed; included in normal build |
| Responsive actual-component suite | 185 assertions passed |
| Viewports | 320, 360, 390, 430 and 768 CSS pixels; 17 scenes at each width; no document horizontal overflow |
| Interaction coverage | Vinyl Play, Continue, answering/reveal/Next, profile tabs, reset/cancel, connection sheet/back and reduced-motion preferences |
| Existing browser UI regression suite | 27 checks passed, including artist packs/search/save/retry, hidden tools and relay settings |
| Three-context room suite | 18 checks passed; real browser WebRTC and public signalling, host + two guests, settings replication, five-round completion and recovery |
| Connection retry suite | 3 failure/retry scenarios passed |
| APK assembly and signature verification | Debug and release passed; versionName 0.10.6 / versionCode 15 |
| APK web-asset comparison | All 13 production web assets byte-identical to `dist` in each APK |
| Release signing identity | Existing certificate preserved: `16024f29638c5275cb90a5e6d227f34ead77dad9f75a31817924f8310fb2ea59` |

Visual review caught and corrected an inherited nested-dialog positioning conflict, so the reset confirmation now overlays the viewport rather than occupying list flow. The final responsive suite asserts fixed full-viewport dialog geometry. Lobby cards also retain horizontal identity/actions and wrap on narrow phones. An initially dim Home capture was a screenshot taken during its entrance animation, not persistent dimming; final captures wait for settling.

Screenshots in `redesign/screenshots/` use actual components with fixture data. Browser harnesses mock track lookup/audio for repeatability. Some room diagnostic logs include browser ICE 701 messages, although data channels and game completion passed.

## Boundaries and remaining device QA

These results are **not** proof of audible playback on a physical phone, Bluetooth/audio focus handling, native vibration/sharing/wake lock, Android hardware Back, real carrier NAT or authenticated TURN relay service. No TURN credentials were invented. Browser “Playing” is not audible proof. Android lint was excluded by the existing packaging script; inherited Vite chunk/dynamic-import warnings and Android META-INF signature-entry warnings remain.

No physical low-end Android GPU/frame-time measurement was possible. The implementation avoids new runtimes and animated shadows/filters, but actual smoothness and sustained play should be tested on the target phones. Responsive inspection and interaction tests cover the listed cases, not every possible mode/network/device state.

Recommended phone acceptance pass: upgrade the release build; exercise every mode and settings preference, audible replay/full-song behavior and background/resume; complete a host/two-guest game across Wi-Fi/mobile; test supplied TURN credentials on separate restrictive networks; check small-screen keyboard/dialog behavior and reduced motion.

## Files

- `BlindSpin-0.10.6-source.zip`: complete source, assets, Android project, lockfile, test tools/evidence and screenshots; excludes dependencies, build caches, APKs and private release keys.
- `BlindSpin-0.10.6-release.apk`: signed upgrade build.
- `BlindSpin-0.10.6-debug.apk`: signed development build, different debug certificate.
- `BlindSpin-0.10.6-SHA256SUMS.txt`: APK and source ZIP hashes.

See `README-SOURCE-0.10.6.md` for setup and signing instructions. Source ZIP cannot reproduce the same release signature without the private key, intentionally not distributed.
