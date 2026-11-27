# VIDEO_EMBED_SPEC.md — Integrate Real iPhone Demo Video & ProofLoop-T Links on Landing Page

> **Write Scope (`pl-landing-video` in `/home/pj/dev/ProofLoop-Landing`):**
> `src/config/links.ts`, `src/components/PhoneShowcase.tsx`, `src/components/HeroSection.tsx`, `README.md`, `docs/HANDOFF.md`.

## 1. Update GitHub Organization Links (`ProofLoop-AI` → `ProofLoop-T`)
- In `src/config/links.ts`:
  - `GITHUB_ORG_URL = 'https://github.com/ProofLoop-T'`
  - `WEBAPP_REPO_URL = 'https://github.com/ProofLoop-T/proofloop'`
  - `LANDING_REPO_URL = 'https://github.com/ProofLoop-T/proofloop-landing'`
- Update `README.md` to reference `https://github.com/ProofLoop-T` and `https://proofloop-landing.vercel.app`.

## 2. Sensory, Native-Feeling iPhone 16 Pro Video Showcase (`PhoneShowcase.tsx`)
- The recorded real iPhone screen demo video lives at `public/demo/proofloop-iphone-demo.mp4` (served at `./demo/proofloop-iphone-demo.mp4`) with poster `./demo/proofloop-poster.jpg`.
- Upgrade the Hero iPhone 16 Pro Bezel (`PhoneShowcase.tsx`) into a **sleek 2-mode sensory showcase**:
  - **Mode 1 (Default — `"🎬 실제 시연 영상"`):**
    - Renders `<video src="./demo/proofloop-iphone-demo.mp4" poster="./demo/proofloop-poster.jpg" autoPlay loop muted playsInline />` filling the rounded inner iPhone screen (`aspect-[390/844]`, `object-cover`) flush inside the realistic titanium bezel + Dynamic Island notch + subtle glass reflection!
    - Floating minimal translucent glass pill overlay at the bottom of the phone screen (`backdrop-blur-md bg-[#191F28]/70 text-white rounded-full px-3 py-1.5`):
      - Play/Pause toggle button (`min-h-11 min-w-11` hit area or sleek 36px/44px pill)
      - **Sound ON / OFF toggle** (`🔇 소리 켜기` ↔ `🔊 소리 끄기`) so visitors can hear the Korean voiceover right inside the landing page!
      - Subtle animated progress bar along the bottom edge of the phone screen showing playback progress.
  - **Mode 2 (`"👆 직접 만져보기"`):**
    - 1-tap toggle switches smoothly into the real interactive live `<iframe src="https://proofloop-one.vercel.app" />` right inside the SAME iPhone 16 Pro bezel (with `"새 창으로 크게 열기 ↗"` link below)!
- Keep zero `transition-all`, zero banned developer jargon, crisp Pretendard typography, and `npm run build` passing cleanly!
