---
layout: page
title: LLM 판단 근거 검증
description: 석사학위논문 — 산업 제어 시스템을 위한 LLM 기반 침입 탐지 모델
img: assets/img/research/fig4-architecture.png
importance: 4
category: research
related_publications: true
---

<code>2025.08 ~ 2026.06</code> · 단독 수행 · 단국대학교 대학원 인공지능융합학과

#### 문제

언어 모델은 공격 여부와 판단 근거를 함께 생성하지만, 분류 정확도만으로는 그 근거가 맞는지 알 수 없습니다.

#### 한 일

- 직접 만든 수처리 시뮬레이터에서 수집한 Modbus/TCP 통신 기록을 자연어 문장으로 바꿨습니다.
- LLM 8종을 세 조건(도메인 정보 없음 / 통신 구조 제공 / 4bit QLoRA 미세조정)에서 같은 기준으로 비교했습니다.
- 학습에는 정상 3,000건과 합성 공격 1,080건을, 평가에는 학습에 쓰지 않은 실제 공격 435건과 정상 200건을 썼습니다.
- 기능 코드, 주소, 쓰기 값 같은 ICS 핵심 사실을 단위로 판단 근거 품질을 재는 지표 4종을 설계했습니다.

<div class="row">
    <div class="col-sm-5 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/research/fig3-datapipeline.png" title="데이터 생성 파이프라인" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm-7 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/research/fig4-architecture.png" title="LLM 기반 침입 탐지 시스템 아키텍처" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    왼쪽: 데이터 생성 파이프라인 · 오른쪽: LLM 기반 침입 탐지 시스템 아키텍처
</div>

#### 결과

미세조정 모델의 이진 분류 정확도는 99.1 ~ 100%였지만, 분류 100%인 한 모델의 근거 점수는 100점 만점에 32.9점, 99.1% 모델은 83.6점이었습니다. IP 주소, 코일 주소, 쓰기 값 누락과 자산명 오기를 확인했습니다. 분류 정확도가 근거의 신뢰성을 보장하지 않습니다.

| 모델 (미세조정) | 이진 분류 (%) | 공격 유형 분류 (%) | 판단 근거 점수 |
| :--- | ---: | ---: | ---: |
| Qwen2.5 3B | 100 | 95 | 81 |
| Qwen2.5 7B | 100 | 99 | 82 |
| Qwen2.5 14B | 99 | 98 | 84 |
| Gemma2 2B | 100 | 100 | 32 |
| Gemma2 9B | 100 | 100 | 53 |
| Gemma 26B | 100 | 100 | 48 |
| Llama 3.1 8B | 100 | 100 | 33 |
| Llama 3.2 3B | 100 | 100 | 32 |

**기술** PyTorch · Hugging Face Transformers · PEFT(4bit QLoRA) · Qwen 2.5 · Llama 3.1, 3.2 · Gemma

{% cite ann2026thesis %}
