# ProofLoop Landing Handoff

- Updated GitHub destinations to the ProofLoop-T organization and repositories.
- Updated the README with the organization, repository, and deployed landing page links.
- Reworked the hero phone into a video-first showcase with playback, sound, and progress controls.
- Added a segmented switch to the live app, with a larger external open link.
- Added an interactive four-screen preview when the demo video cannot load.
- Demo media paths: `public/demo/proofloop-iphone-demo.mp4` and `public/demo/proofloop-poster.jpg`.
- Verification: `npm run build` — passed (TypeScript and Vite production build).
- Verification: `git check-ignore refs` — passed (`refs`).
- Owner decisions: kept the existing single-file page architecture in `src/main.tsx`. Demo media files are not present in the repository; the built-in screen preview appears when the video cannot load.
