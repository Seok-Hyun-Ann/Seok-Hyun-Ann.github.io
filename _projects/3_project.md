---
layout: page
title: 도메인 지식 주입형 합성 데이터
description: LLM 기반 ICS 침입 탐지를 위한 합성 공격 데이터 생성 (MDPI Electronics, SCIE)
img: assets/img/research/fig1-icssim.png
importance: 3
category: research
related_publications: true
---

<code>2026.01 게재</code> · 제1저자(6인) · 연구 설계 · 데이터 구축 · 구현 · 초고 집필 · _Electronics_ Editor's Choice

#### 문제

설비 제어망은 공격 기록이 적고 유형별로 편중되어 있어 탐지 모델을 학습시키기 어렵습니다.

#### 한 일

- 스마트 공장 시뮬레이터(ICSSIM)로 병입 공정을 구축하고, ATT&CK for ICS 기반 공격 6종을 실행해 트래픽을 수집했습니다.
- 합성 데이터 양과 학습 설정은 같게 두고, GPT API에 넣는 정보만 바꿔 비교했습니다: 정상 통계 / 공격 기법 설명 / 공격 실행에서 얻은 환경 지식.
- Llama 3.1 8B를 4bit QLoRA로 미세조정해 평가했습니다.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/research/fig1-icssim.png" title="ICSSIM 기반 병입 스마트팩토리" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    ICSSIM 기반 병입 스마트팩토리의 3계층 제어 구조
</div>

#### 결과

- 장치 역할, 공정 변화, 레지스터 접근 패턴을 합성 조건에 반영하자 공격 재현율이 **0.500 → 0.524 → 0.995**로 올랐습니다. 공격 표본 206건 중 205건을 탐지했고, 정상 52건은 모두 정상으로 판정했습니다.
- 842건 확장 평가에서 정상·공격 구분 100%, 공격 342건의 유형 분류 96.49%를 얻었습니다.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/research/fig2-procedure.png" title="전체 실험 절차" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    전체 실험 절차: 데이터 준비 → 데이터셋 구성 → QLoRA 미세조정 → 평가
</div>

**기술** OpenAI GPT API · ICSSIM · Llama 3.1 8B · 4bit QLoRA

{% cite ann2026domain %}
