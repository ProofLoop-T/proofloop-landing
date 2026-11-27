# LANDING_SPEC.md — ProofLoop Mobile WebApp Showcase Landing Page

## 1. Objective
Create an ultra-polished, responsive Korean product landing page showcasing the live **ProofLoop** mobile web app (`https://proofloop-one.vercel.app`). It must look like a real consumer product launch on par with Toss, Opal, Tiimo, and Duolingo — clean, fast, interactive, and immediately understandable in 3 seconds on both desktop (`1440px`) and mobile (`390px`).

## 2. Tech Stack & Project Files
- `package.json`: React 19, Vite 6/7, TypeScript 5, Tailwind CSS 4 (`@tailwindcss/vite`), `lucide-react`, `qrcode.react`.
- `vite.config.ts`: `base: './'`, `@vitejs/plugin-react`, `@tailwindcss/vite`.
- `vercel.json`: `{"rewrites":[{"source":"/(.*)","destination":"/index.html"}]}`.
- `.gitignore`: ignores `refs/`, `.env`, `.env.*`, `node_modules/`, `dist/`, `.vercel/`, `.omc/`, `.remember/`, `.serena/`, `.DS_Store`, `*.log`.
- `index.html`: Korean `lang="ko"`, `Pretendard Variable` CDN stylesheet, clean SEO meta/OG tags (`ProofLoop — 긴 문서를 15분 실행 계획으로`).
- `src/config/links.ts`: single source of truth for `WEBAPP_URL`, `GITHUB_ORG_URL`, `WEBAPP_REPO_URL`, `LANDING_REPO_URL`.
- `README.md`: crisp open-source repo README with live demo badge, feature summary, local dev & Vercel deploy commands.

## 3. Section-by-Section Blueprint

### Section 0: Sticky Translucent Navigation (`Navbar.tsx`)
- Max-width `1120px`, `h-16`, `backdrop-blur-md bg-[#F2F4F6]/85`.
- Left: ProofLoop rounded icon badge + bold wordmark `ProofLoop`.
- Center (desktop): `기능 소개` (`#features`), `상황별 예시` (`#examples`), `자주 묻는 질문` (`#faq`).
- Right: GitHub link button + primary pill CTA `웹앱 바로 열기` → `WEBAPP_URL` (`target="_blank" rel="noopener noreferrer"`).

### Section 1: Above-the-Fold Split Hero (`HeroSection.tsx`)
- Desktop: 12-col split (Left 7 cols copy + CTAs + QR card; Right 5 cols interactive iPhone 16 mockup). Mobile: cleanly stacked with hero CTA immediately visible above the fold.
- **Left Column:**
  - Soft pill badge: `✨ 설치·로그인 없이 3초 만에 시작`
  - H1 (`text-[34px] sm:text-[48px] lg:text-[52px] font-extrabold leading-[1.18] tracking-[-0.03em] text-[#191F28]`):
    `긴 공고와 강의자료,`
    `<span class="text-[#1B64DA]">15분 실행 계획</span>으로`
  - Subcopy (`text-[17px] text-[#4E5968] leading-[1.6]`):
    `사진 한 장 찍거나 글을 붙여 넣기만 하세요. 원문 근거 문장을 정확히 짚어, 지금 당장 시작할 15분 행동과 마감 일정을 정리해 드려요.`
  - CTA Row (44px+ height, `active:scale-[0.96]`):
    - Primary `#1B64DA` button: `웹앱 바로 써보기 →` (`WEBAPP_URL`)
    - Secondary `#FFFFFF` soft-shadow button: `3단계 흐름 보기` (`#how-it-works`)
  - **Desktop-to-Mobile QR Card (`#FFFFFF` rounded-[20px] soft-shadow p-3.5 inline-flex items-center gap-4):**
    - Real scannable `<QRCodeSVG value={WEBAPP_URL} size={76} level="M" fgColor="#191F28" bgColor="#FFFFFF" />`
    - Copy: **"스마트폰으로 바로 열기"** / `"카메라를 비추면 설치 없이 웹앱이 열려요"`
- **Right Column — Interactive iPhone 16 Pro Showcase (`PhoneShowcase.tsx`):**
  - Clean segmented toggle above phone: **`미리보기 화면`** vs **`실제 웹앱 체험`** (wait: make **`미리보기 화면`** fast-loading & zero-layout-shift OR **`실제 웹앱 체험`** 1-click switchable! Actually, defaulting to crisp interactive 4-screen preview with a prominent glowing pill tab **`🔴 실제 웹앱 바로 조작하기`** that mounts the live `<iframe src="https://proofloop-one.vercel.app" />` inside the phone bezel guarantees instant 0ms First Contentful Paint AND real live app interaction in 1 tap — AND add an `"앱 새 창으로 열기 ↗"` helper footer below the bezel!).
  - Inside `미리보기 화면`, provide 4 clickable bottom-step pills (`① 사진·글 입력`, `② 원문 근거 카드`, `③ 3D AI 도우미`, `④ 15분 집중 & XP`) showing ultra-faithful Toss×Duolingo mini UI matching our live v2 app!

### Section 2: 3-Second Before / After Contrast (`BeforeAfterSection.tsx`)
- 2 side-by-side borderless `#FFFFFF` `rounded-[28px]` soft-shadow cards:
  - **Before (`이전의 막막함`):** `공고문·단톡방·PDF 12페이지를 읽다 마감과 주의 조건을 놓치고, 결국 시작도 못 한 채 30분이 지나가요.` (3 muted symptom chips)
  - **After (`ProofLoop와 함께라면`):** `문서 속 근거 문장을 바로 연결해 주고, 빠진 정보는 질문 문구까지 만들어 줘서 15분 만에 첫 행동을 끝내요.` (3 `#059669` grounded outcome chips)

### Section 3: Asymmetric Bento Feature Grid (`BentoFeatures.tsx`, `id="features"`)
- 6-col desktop grid (`grid-cols-1 md:grid-cols-6 gap-5`):
  1. **Card 1 (`md:col-span-4`):** **원문 근거 직결 & 정직한 확인** — mini UI showing highlighted exact quote `"발표 영상은 1분 30초 이내 제출"` + clickable-look `[2번 문장 보기 ›]` badge + amber pill `"원문에 없음 · 담당자 질문 복사"`.
  2. **Card 2 (`md:col-span-2`):** **📷 사진·포스터 바로 스캔** — clean camera corner viewfinder graphic showing instant text capture from posters & screenshots.
  3. **Card 3 (`md:col-span-2`):** **🤖 친근한 3D AI 도우미** — playful blue-orb friendly character illustration + 3 floating 1-tap question chips (`"가장 급한 마감은?"`, `"빠진 정보 있어?"`, `"15분 먼저 할 일?"`).
  4. **Card 4 (`md:col-span-4`):** **🔥 15분 집중 타이머 & 연속 기록** — visual SVG circular countdown ring (`15:00` `tabular-nums`), `+50 XP` amber pill, `🔥 3일 연속` badge, and progress bar showing how small 15-min wins beat procrastination.

### Section 4: Interactive 4-Scenario Use Cases (`UseCaseTabs.tsx`, `id="examples"`)
- 4 tactile pill tabs: `🏆 공모전·해커톤` · `💼 채용·지원서` · `🎓 대학 강의·과제` · `📑 논문·보고서`
- Clicking each tab smoothly updates a split preview card showing:
  - Left: Realistic messy Korean source excerpt (3 lines)
  - Right: Extracted ProofLoop Focus Card (deadline badge + concrete 15-min action + exact quote highlight + `"웹앱에서 직접 해보기 →"` CTA)

### Section 5: 3-Step Flow (`HowItWorks.tsx`, `id="how-it-works"`)
- 3 clean numbered cards (`01`, `02`, `03` in `tabular-nums`):
  - `01 붙이거나 찍기` — 긴 공고·강의자료 붙여넣기, 또는 포스터 사진 스캔
  - `02 근거와 마감 확인` — 원문 몇 번째 문장에서 나왔는지 확인하고 빠진 점 체크
  - `03 15분 타이머로 완료` — 한 가지 행동에 집중해 끝내고 XP와 연속 기록 쌓기

### Section 6: Interactive Accordion FAQ (`FaqSection.tsx`, `id="faq"`)
- 5 clean collapsible cards (zero jargon, friendly Korean):
  1. `앱을 따로 설치하거나 회원가입을 해야 하나요?`
  2. `AI가 문서에 없는 내용을 지어내면 어떡하죠?`
  3. `포스터 사진이나 화면 캡처도 정리할 수 있나요?`
  4. `모바일과 PC 모두에서 사용할 수 있나요?`
  5. `무료인가요? 오픈소스로 공개되어 있나요?`

### Section 7: Final High-Contrast CTA Banner & Footer (`FooterCta.tsx`)
- Full-width dark rounded card (`bg-[#191F28] text-white rounded-[32px] p-8 sm:p-12`) featuring:
  - Headline: `"읽기만 하다 끝나는 하루 대신,\n지금 15분 첫 행동을 시작하세요"`
  - Primary CTA (`웹앱 바로 열기 →` → `WEBAPP_URL`) + Secondary link (`GitHub 오픈소스 보기`)
  - Clean white rounded QR badge (`<QRCodeSVG />`) for desktop visitors
- Clean footer below: `ProofLoop` · `Open Source (MIT)` · Links to WebApp, GitHub Org (`ProofLoop-AI`), WebApp Repo, Landing Repo.

## 4. Verification Before Finishing
1. Run `npm install && npm run build` — must exit `0`.
2. Run `git check-ignore refs` — confirm `refs/` is ignored.
3. Grep `src/` and `index.html` for banned jargon (`DRI|XAI|Abstain|DoD|HUD|WebBLE|Hallucination|LLM|API|OCR|JSON|Fallback|마크다운`) and `transition-all` / `transition: all` — must be `0` matches in visible copy / CSS.
4. Write ≤ 20-line summary to `docs/HANDOFF.md`.
