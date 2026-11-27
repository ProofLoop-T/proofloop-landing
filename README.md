# ProofLoop Landing

> **ProofLoop** 모바일 웹앱([proofloop-one.vercel.app](https://proofloop-one.vercel.app))을 소개하는 반응형 한국어 제품 랜딩 페이지

[![Live Landing Page](https://img.shields.io/badge/Landing-Live-059669?style=for-the-badge)](https://proofloop-landing.vercel.app)
[![Live WebApp](https://img.shields.io/badge/WebApp-Try%20Now-1B64DA?style=for-the-badge)](https://proofloop-one.vercel.app)
[![GitHub Org](https://img.shields.io/badge/Org-ProofLoop--T-191F28?style=for-the-badge&logo=github)](https://github.com/ProofLoop-T)

[GitHub 조직 (`ProofLoop-T`)](https://github.com/ProofLoop-T) · [모바일 웹앱 저장소 (`proofloop`)](https://github.com/ProofLoop-T/proofloop) · [랜딩 페이지 저장소 (`proofloop-landing`)](https://github.com/ProofLoop-T/proofloop-landing)

---

## 주요 구성 · Highlights

- **iPhone 16 Pro 인터랙티브 쇼케이스:** 실제 촬영한 **74.7초 한국어 음성 시연 영상**(`public/demo/proofloop-iphone-demo.mp4`) 자동 재생 + 재생/일시정지·소리 ON/OFF·진행 바 컨트롤 + **1탭 `직접 만져보기` 라이브 웹앱(`iframe`) 전환**
- **데스크톱 → 모바일 QR 핸드오프:** 스캔 즉시 설치·로그인 없이 스마트폰에서 `https://proofloop-one.vercel.app` 실행
- **Before / After & 벤토 기능 그리드:** 원문 근거 직결, 빠진 정보 질문 복사, 사진 스캔, 3D AI 도우미, 15분 집중 타이머 & XP 보상을 직관적으로 소개
- **4가지 상황별 예시 탭 & 아코디언 FAQ:** 공모전·채용·대학 강의·논문 사례 미리보기와 자주 묻는 질문

---

## Hackathon Origin & Build Workflow

**Codex Community Hackathon – Seoul** (`2026-11-27`, 연세대학교 · `14:00~16:30` 2시간 30분 스프린트)에서 ProofLoop 웹앱과 함께 병렬 구축된 공식 제품 소개 페이지입니다.

- **AGY Orchestrator:** 랜딩 레퍼런스 리서치(비공개 `.gitignore` 처리), 기획·스펙 문서 작성 및 Vercel 배포 검증 담당
- **Codex Sub-Agent (`GPT-6-Luna`):** 랜딩 페이지 전체 UI·인터랙션·영상 플레이어·설정 코드를 100% 구현

---

## 로컬 실행 & 빌드 · Local Development

```bash
npm install
npm run dev
```

프로덕션 빌드 확인:

```bash
npm run build
npm run preview
```

## Vercel 배포 · Deployment

저장소를 Vercel에 연결하면 Vite 설정(`npm run build`, 출력 `dist`)으로 즉시 배포됩니다. `vercel.json`에서 `/assets/` 및 `/demo/` 정적 에셋(MP4 시연 영상 포함)을 SPA 리라이트에서 제외해 스트리밍이 정상 동작합니다.
