---
layout: about
title: about
permalink: /
subtitle: OT/ICS 네트워크 침입 탐지 · 대규모 언어 모델(LLM) 적용 &nbsp;|&nbsp; <a href='/en/'>English</a>

profile:
  align: right
  image_circular: false
  more_info: >
    <p>안석현 (Seokhyun Ann)</p>
    <p>공학석사 · 단국대학교 대학원</p>
    <p>인공지능융합학과 (2026.08)</p>

selected_papers: true # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: true # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
---

산업제어시스템(OT/ICS) 네트워크의 침입 탐지를 연구합니다. 운영 중인 설비에서 데이터를 안전하게 수집하는 일부터, 공격 데이터가 부족한 환경을 위한 시뮬레이터와 합성 데이터 구축, 대규모 언어 모델(LLM)이 내놓는 판단 근거의 검증까지 다뤄 왔습니다.

단국대학교 Computer Security & OS Lab에서 학부연구생과 석사과정으로 4년 3개월(2022.05 ~ 2026.08) 연구했고, 국책과제 iBEEMS에 3년 10개월 참여해 OT 네트워크 보안을 맡았습니다.

| 논문 | 수상 | 특허 | 연구 경력 |
| :--- | :--- | :--- | :--- |
| 제1저자 5편 (SCIE 1 · IEEE 국제학술대회 1 · 국내 학술지 2 · 석사학위논문) | ICT 챌린지 2026 특별상 AWS상 · ITRC 학생창의자율과제 최우수상 | 출원 1건 (공동 발명자) | 연구실 2022.05 ~ 2026.08 · 국책과제 iBEEMS 3년 10개월 |

#### 주요 성과

- 운영 중인 건물의 OT 네트워크에서 세 차례 단계적 테스트로 영향을 측정해, 약 한 달간 운영 지장 없이 데이터를 수집하고 실시간 탐지 파이프라인을 적용했습니다.
- 수처리 공정 시뮬레이터를 직접 설계·구현(HMI 2대 · PLC 3대, Modbus/TCP)해 공격 시나리오 7개의 패킷과 공정 로그를 수집했습니다.
- 합성 공격 데이터에 설비·공격 지식을 반영해 공격 재현율을 0.500에서 0.995로 높였습니다. (MDPI _Electronics_, SCIE, 제1저자)
- LLM 8종이 생성한 판단 근거를 실제 통신 기록과 대조해, 분류 정확도 100%인 한 모델의 근거 점수가 100점 만점에 32.9점에 그친다는 것을 확인했습니다. (석사학위논문)

#### 관심 분야

OT/ICS 보안 · 네트워크 침입 탐지 · Modbus/TCP · LLM 미세조정(QLoRA) · 판단 근거 품질 평가 · 합성 데이터
