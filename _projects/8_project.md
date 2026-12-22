---
layout: page
title: SkillHub
description: Claude Code Skill을 한국어로 찾고 바로 써 보는 웹 서비스 (1인, 2026.10 ~)
importance: 1
category: personal
---

<code>2026.10 ~ 현재</code> · 1인 · 설계하고 AI 코딩 도구를 활용해 구현 · 2026.11 공개 · [skillhub.skillhub-lab.workers.dev](https://skillhub.skillhub-lab.workers.dev)

#### 문제

같은 기능의 Skill이 대여섯 개씩 생겨 고르기 어렵습니다. 개발 전 설문의 복수 선택 문항에서 응답자 36명 중 14명이 "비슷한 Skill이 많아 고르기 어렵다"를 골랐습니다.

#### 구현

- React · TypeScript · Vite 화면과 Cloudflare Workers API, D1 DB로 구성했습니다.
- Google 로그인 토큰을 Worker가 검증한 뒤 후기 · 질문 · 신고를 저장합니다.
- 새 버전은 직접 확인한 뒤 공개하도록 배포 단계를 나눴습니다.

#### 결과

2026년 11월 첫 공개 때 Skill 53개 → 12월 1일 110개

**기술** React · TypeScript · Vite · Cloudflare Workers · D1 · Firebase 인증 · Claude Code · Codex
