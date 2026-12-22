---
layout: page
title: 수처리 공정 시뮬레이터
description: 침입 탐지 데이터셋을 만드는 공정–네트워크 연계 시뮬레이터 (사이버안보연구, 제1저자)
img: assets/img/research/fig5-watertreatment.png
importance: 2
category: research
related_publications: true
---

석사과정 연구 · 연구 기간 약 3개월 · 직접 설계·구현 · 『사이버안보연구』 게재(제1저자) · 석사학위논문의 실험 환경

#### 문제

실제 수처리 시설은 공정 중단 위험 때문에 공격 실험을 할 수 없고, 공개 데이터셋은 조건을 바꿔 다시 수집할 수 없습니다.

#### 설계와 구현

- NIST SP 800-82를 참고해 감시·운영, 제어 장치, 물리 공정의 3계층으로 설계했습니다.
- IEC 62443의 구역과 통로 개념을 참고해 공격 구간을 HMI와 PLC 사이 Modbus/TCP 통신으로 정의했습니다.
- 원수 유입, pH 조정, 염소 주입 3단계 공정을 HMI 2대, PLC 3대, 공격자 노드로 구현했습니다.
- MITRE ATT&CK for ICS 기반 공격 시나리오 7개(설정값 변조, 비인가 명령, 반복 I/O, 태그 식별, DoS, 보고 메시지 위조, MitM)를 실행해 PCAP, 공정 상태 로그, 공격 라벨을 같은 시간축으로 수집했습니다.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/research/fig5-watertreatment.png" title="수처리 시스템 실험 환경 구조" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    수처리 시스템 실험 환경 구조
</div>

#### 결과

- 정상 운전 12시간, 974,199개 패킷으로 기준선을 확보했습니다.
- 공격 유형마다 네트워크 계층과 공정 계층에서 보이는 특성이 달랐습니다. 보고 메시지 위조는 기능 코드만으로 구분되지 않아 공정 로그가 함께 필요하다는 것을 확인했습니다.

<div class="row justify-content-sm-center">
    <div class="col-sm-10 mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/research/fig6-netproc.png" title="공격 구간 네트워크/공정 시계열" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    설정값 변조 공격 구간의 네트워크(FC06 요청)와 공정(pH, 밸브 상태) 시계열 연계
</div>

**기술** Python · Docker Compose · pymodbus · Scapy · tcpdump · Modbus/TCP

{% cite ann2026simulator %}
