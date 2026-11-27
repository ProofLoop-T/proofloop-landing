# AGENTS.md — ProofLoop Landing Page Domain (`pl-landing`)

> **Domain Isolation:** You are the dedicated Codex agent (`pl-landing`) for the **ProofLoop Product Landing Page** repository (`/home/pj/dev/ProofLoop-Landing`). Work ONLY inside this folder.

## Non-Negotiable Rules
1. **First Step — `.gitignore` Hygiene:** Create `.gitignore` immediately so `refs/`, `.env`, `.env.*`, `node_modules/`, `dist/`, `.vercel/`, `.omc/`, `.remember/`, `.serena/`, `.DS_Store` are NEVER committed to git.
2. **Use References as Inspiration Only:** Read `refs/landing-references/MOBILE_LANDING_BENCHMARKS.md` and `refs/landing-references/live_snapshots/*.md` (and `docs/LANDING_SPEC.md`) for structural/UX inspiration, then author a **100% original** ProofLoop landing page. Never copy text, brand marks, or assets from third-party sites.
3. **Easy Korean UI Only:** Never show developer jargon (`DRI`, `XAI`, `Abstain`, `DoD`, `HUD`, `WebBLE`, `Prompt`, `Hallucination`, `LLM`, `API`, `OCR`, `JSON`, `Fallback`, `마크다운`) in any visible landing page copy.
4. **Design Tokens (Toss × Duolingo × Opal):**
   - Load `Pretendard Variable` CDN in `index.html`, apply `word-break: keep-all`.
   - `#F2F4F6` canvas, `#FFFFFF` borderless soft-shadow cards, `#191F28` ink, `#1B64DA` primary CTA, `#059669` grounded badge, `#E11D48` deadline badge, `#F59E0B` XP/streak accent.
   - `tabular-nums` on all numbers/timers, `active:scale-[0.96]` on interactive controls, **ZERO `transition: all`**.
5. **Deployment-Ready Build:**
   - Vite + React 19 + TypeScript + Tailwind CSS 4 + `lucide-react` + `qrcode.react` (for a genuine scannable SVG QR code to `https://proofloop-one.vercel.app`).
   - `vite.config.ts` with `base: './'`, `vercel.json` with SPA rewrite `{"rewrites":[{"source":"/(.*)","destination":"/index.html"}]}`.
   - Verify `npm run build` (`tsc --noEmit && vite build`) passes with zero errors, and confirm `refs/` is gitignored (`git check-ignore refs`).
6. **Centralized Links:** Put all external URLs in `src/config/links.ts` (`WEBAPP_URL = 'https://proofloop-one.vercel.app'`, `GITHUB_ORG_URL = 'https://github.com/ProofLoop-AI'`, `WEBAPP_REPO_URL = 'https://github.com/ProofLoop-AI/proofloop'`, `LANDING_REPO_URL = 'https://github.com/ProofLoop-AI/proofloop-landing'`).
7. **Zero Secrets:** Never include API keys or `.env` files. Static frontend only.
