# MEMORY.md — ProofLoop Landing Page (`pl-landing`)

## Product Facts
- **Product Name:** ProofLoop (프루프루프)
- **Live Mobile WebApp URL:** `https://proofloop-one.vercel.app` (verified `HTTP 200`, iframe-embeddable — zero `X-Frame-Options` block!)
- **GitHub Org Target:** `https://github.com/ProofLoop-AI` (configurable via `src/config/links.ts`)
- **Core Value Prop:** 긴 공고·강의자료·포스터를 붙이거나 찍으면, 원문 근거 문장을 정확히 연결해 지금 당장 시작할 15분 실행 계획으로 바꿔 주는 모바일 웹앱.
- **Core Capabilities of the Live WebApp:**
  1. 📷 포스터·화면 사진 스캔 + 글 붙여넣기 + 예시 문서 4종 (공모전·채용·강의·논문)
  2. 📄 원문 근거 문장 하이라이트(`[N번 문장 보기 ›]`) & 원문에 없는 정보는 지어내지 않고 `"원문에 없음 · 담당자 질문 복사"` 분리
  3. 🤖 친근한 3D AI 도우미 (원탭 추천 질문 4개 + 근거 문장 링크 답변)
  4. 🔥 15분 집중 타이머 원형 링 + 완료 시 `+50 XP`·연속 기록·축하 보상

## Reference Library (STRICT READ-ONLY & GITIGNORED)
- `refs/landing-references/MOBILE_LANDING_BENCHMARKS.md`
- `refs/landing-references/live_snapshots/{toss,opal,tiimo,amie,linear,raycast}.md`
- NAS Access Policy: Remote `pj-x99-pr9` has no direct NAS mount; all NAS UX rules are already distilled in `refs/landing-references/MOBILE_LANDING_BENCHMARKS.md`. Any NAS access anywhere is strictly READ-ONLY.

## Verification Checklist Before Done
- `.gitignore` exists and ignores `refs/`, `node_modules/`, `dist/`, `.env*`, `.vercel/`.
- `npm install && npm run build` exits `0`.
- Zero banned dev jargon in `src/**` and `index.html`.
- `README.md` created for open-source public repo presentation.
- Write ≤ 20-line completion handoff to `docs/HANDOFF.md`.
