---
layout: page
permalink: /repositories/
title: 저장소
description: GitHub에 공개한 저장소
nav: true
nav_order: 4

repo_groups:
  - name: OT/ICS 보안
    repos:
      - name: ot-asset-intelligence-korea
        desc: OT 자산 취약점·공격 경로 관리 플랫폼. 근거 등급별 적용 가능성 판정(3값 논리, 9개 상태), 공격 경로, 조치 대기열을 갖춘 폐쇄망 우선 설계.
        lang: Python
        tags: [FastAPI, React, CISA KEV, CSAF]
      - name: WaterTreatment-ICS-Simulator
        desc: 3단계 수처리 공정의 물리·제어를 재현해 PCAP, 공정 로그, 공격 라벨을 함께 생성하는 침입 탐지 데이터셋 시뮬레이터.
        lang: Python
        tags: [Modbus/TCP, PCAP, 데이터셋]
      - name: protocol-compare
        desc: Modbus/TCP 캡처를 BACnet/IP와 OPC UA로 재생해 통신상에서 무엇이 달라지는지 측정.
        lang: Python
        tags: [BACnet, OPC UA, Wireshark]
      - name: mini-smart-factory
        desc: 실제 PLC 제어 프로그램(ST)을 WebAssembly로 빌드해 브라우저 속 3D 분류 컨베이어를 움직이는 가상 시운전 데모.
        lang: JavaScript
        tags: [IEC 61131-3, WebAssembly, 3D]
      - name: plc-sorting-conveyor-st
        desc: 정/역 컨베이어와 B품 푸셔 분류 라인을 IEC 61131-3 ST로 제어. 인터록·알람과 MATIEC 기반 자동 테스트 포함.
        lang: IEC 61131-3 ST
        tags: [PLC, MATIEC, GitHub Actions]
  - name: 탐지 · SOC
    repos:
      - name: soc-threat-dashboard
        desc: 위협 피드, Sysmon + SigmaHQ 탐지, ATT&CK 커버리지, Atomic Red Team 검증을 묶은 Windows SOC 대시보드.
        lang: JavaScript
        tags: [Sigma, Sysmon, MITRE ATT&CK]
      - name: NIDS-Linux
        desc: 시간대별 평소 트래픽을 학습해 이상을 탐지하고, 알림마다 이유를 쉬운 말로 설명하는 리눅스용 네트워크 이상 탐지기.
        lang: Python
        tags: [이상 탐지, 실시간 캡처]
      - name: NIDS-Win
        desc: 같은 방식의 Windows용 네트워크 이상 탐지기. 시간대별 기준선을 스스로 조정하고 알림을 설명.
        lang: Python
        tags: [이상 탐지, Windows]
---

{% for g in page.repo_groups %}
<h2 class="repo-group">{{ g.name }}</h2>
<div class="repo-grid">
{% for r in g.repos %}
<a class="repo-card" href="https://github.com/Seok-Hyun-Ann/{{ r.name }}" target="_blank" rel="noopener">
<span class="repo-name">{{ r.name }}</span>
<span class="repo-desc">{{ r.desc }}</span>
<span class="repo-meta">
<span class="repo-lang"><i class="lang-dot lang-{{ r.lang | slugify }}"></i>{{ r.lang }}</span>
{% for t in r.tags %}<span class="repo-tag">{{ t }}</span>{% endfor %}
</span>
</a>
{% endfor %}
</div>
{% endfor %}

<p class="repo-more"><a href="https://github.com/Seok-Hyun-Ann" target="_blank" rel="noopener">GitHub 프로필에서 전체 저장소 보기 →</a></p>
