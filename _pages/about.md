---
layout: about
title: 소개
permalink: /
subtitle: OT/ICS 네트워크 침입 탐지 · 대규모 언어 모델(LLM) 적용

hero:
  kicker: 공학석사 · 단국대학교 대학원 인공지능융합학과 (2026.08)
  name: 안석현
  name_alt: Seokhyun Ann
  role: OT/ICS 네트워크 침입 탐지 · 대규모 언어 모델(LLM) 적용
  lead: 운영 중인 설비에서 데이터를 안전하게 수집하는 일부터, 공격 데이터가 부족한 환경을 위한 시뮬레이터와 합성 데이터 구축, LLM이 내놓는 판단 근거의 검증까지 다뤄 왔습니다.
  image: /assets/img/research/fig5-watertreatment.png
  image_w: 1347
  image_h: 896
  caption: 직접 설계·구현한 수처리 공정 시뮬레이터 — HMI 2대 · PLC 3대, Modbus/TCP
  links:
    - label: 이력서
      url: /cv/
    - label: 논문
      url: /publications/
    - label: 프로젝트
      url: /projects/
    - label: GitHub
      url: https://github.com/Seok-Hyun-Ann
    - label: English
      url: /en/
  stats:
    - value: 5편
      label: 제1저자 논문 (SCIE 1 · IEEE 국제학술대회 1) · 특허 출원 1건
    - value: 0.500 → 0.995
      label: 합성 공격 데이터로 높인 공격 재현율
    - value: 2건
      label: ICT 챌린지 2026 특별상 · ITRC 최우수상
    - value: 4년 3개월
      label: 연구실 연구 경력 (국책과제 iBEEMS 3년 10개월)

labels:
  news: 소식
  papers: 대표 논문

selected_papers: true
social: true

announcements:
  enabled: true
  scrollable: false
  limit: 5

latest_posts:
  enabled: false
---

## 주요 성과

- **운영 중인 건물에서 한 달간 무중단 수집** 세 차례 단계적 테스트로 영향을 측정한 뒤, 운영 지장 없이 약 한 달간 데이터를 수집하고 실시간 탐지 파이프라인을 적용했습니다. (국책과제 iBEEMS)
- **수처리 공정 시뮬레이터 직접 설계·구현** HMI 2대 · PLC 3대, Modbus/TCP 환경에서 공격 시나리오 7개의 패킷과 공정 로그를 수집했습니다. (사이버안보연구)
- **합성 공격 데이터로 재현율 0.500 → 0.995** 생성 과정에 설비·공격 지식을 반영해 공격 재현율을 끌어올렸습니다. (MDPI _Electronics_, SCIE, 제1저자)
- **정확도 100% 모델의 근거 점수는 32.9점** LLM 8종이 생성한 판단 근거를 실제 통신 기록과 대조해, 분류는 맞혀도 근거는 틀릴 수 있음을 확인했습니다. (석사학위논문)
{: .wins}

## 관심 분야

- OT/ICS 보안
- 네트워크 침입 탐지
- Modbus/TCP
- LLM 미세조정 (QLoRA)
- 판단 근거 품질 평가
- 합성 데이터
{: .tags}
