---
layout: page
title: 스마트 빌딩 LLM 침입 탐지
description: 빌딩 자동화(HVAC) 환경의 LLM 기반 침입 탐지 모델 (한국소프트웨어감정평가학회 논문지, 제1저자)
img: assets/img/research/fig7-hvac.png
importance: 5
category: research
related_publications: true
---

<code>2024.12 게재</code> · 제1저자(5인) · KCI

빌딩 자동화 시스템(HVAC)의 보안 취약성에 대응하는 스마트 빌딩 특화 LLM 침입 탐지 모델을 제안했습니다. HVAC 정상·공격 데이터셋을 만들고 ATT&CK for ICS 기반 공격을 반영했으며, LLaMA 3 8B를 미세조정해 정확도 90%를 얻었습니다. 도메인 지식이 없는 기본 모델보다 높은 결과입니다.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/research/fig7-hvac.png" title="HVAC 제어 구성" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    HVAC 제어 구성: PLC · 냉각탑 · 칠러 · 댐퍼/밸브 센서 연동
</div>

{% cite ann2024smartbuilding %}
