---
layout: about
title: EN
permalink: /en/
nav: true
nav_order: 6
subtitle: Intrusion Detection for OT/ICS Networks · Applying Large Language Models

hero:
  kicker: M.S. in AI Convergence · Dankook University (Aug. 2026)
  name: Seokhyun Ann
  name_alt: 안석현
  role: Intrusion detection for OT/ICS networks · Applying large language models
  lead: From collecting data safely on equipment in operation, to building simulators and synthetic data where attack data is scarce, to checking whether an LLM's stated reasons match the traffic.
  image: /assets/img/research/fig5-watertreatment.png
  image_w: 1347
  image_h: 896
  caption: Water treatment process simulator I designed and built — 2 HMIs · 3 PLCs, Modbus/TCP
  links:
    - label: Publications
      url: /publications/
    - label: Projects
      url: /projects/
    - label: GitHub
      url: https://github.com/Seok-Hyun-Ann
    - label: 한국어
      url: /
  stats:
    - value: "5"
      label: First-author papers (1 SCIE · 1 IEEE conference) · 1 patent application
    - value: 0.500 → 0.995
      label: Attack recall raised with synthetic attack data
    - value: "2"
      label: ICT Challenge 2026 Special Prize · ITRC Grand Prize
    - value: 4 yrs 3 mos
      label: Lab research (national project iBEEMS, 3 yrs 10 mos)

labels:
  papers: Selected publications

selected_papers: true
social: true

announcements:
  enabled: false

latest_posts:
  enabled: false
---

I spent four years and three months (May 2022 – Aug. 2026) at the Computer Security & OS Lab, Dankook University, first as an undergraduate researcher and then as a master's student. For three years and ten months I worked on the national R&D project iBEEMS, where I was responsible for OT network security. Papers: 5 as first author (1 SCIE · 1 IEEE international conference · 2 domestic journals · M.S. thesis). Patent: 1 application (co-inventor).

## Highlights

- **A month of capture with no disruption** In the OT network of an office building in operation, measured the impact of three staged tests, then collected traffic for about a month and deployed a real-time detection pipeline (national project iBEEMS).
- **Water treatment simulator, designed and built myself** 2 HMIs, 3 PLCs, Modbus/TCP; collected packets and process logs for 7 attack scenarios (_Journal of Cyber Security Research_, Korea; the experimental basis of my M.S. thesis).
- **Attack recall 0.500 → 0.995** Fed equipment and attack knowledge into synthetic attack data generation (MDPI _Electronics_, SCIE, first author).
- **100% accuracy, 32.9 / 100 on reasoning** Compared rationales from 8 LLMs against the actual traffic records: one model with 100% classification accuracy scored only 32.9 out of 100 on rationale quality (M.S. thesis).
{: .wins}

## Research Experience

| Period | Role |
| :--- | :--- |
| Jul. 2022 – Apr. 2026 | **Researcher, national R&D project iBEEMS** · Ministry of Trade, Industry and Energy / KETEP · OT network security |
| May 2022 – Aug. 2026 | **Computer Security & OS Lab, Dankook University** · Undergraduate researcher (May 2022 – Aug. 2024) · M.S. student (Sep. 2024 – Aug. 2026) |
| Jul. 2025 – Aug. 2026 | **Lab manager** · Project administration and schedule coordination |

## Research & Projects

**iBEEMS — Intrusion detection in the OT network of a building in operation** (Jul. 2022 – Apr. 2026)
The network differed from the documented configuration, and the office and equipment networks were not separated. Referring to IEC 62443 zones and conduits, I redefined the capture points, explained the difference between active and passive scanning with NIST SP 800-82, and proposed staged tests split by time of day, comparing latency and packets per second before and after each test. A detector that classifies 33 Modbus/TCP fields extracted with tshark using a Random Forest and shows alerts in Streamlit ran in the building for a week; it raised an alert when a faulty HVAC sensor stopped sending packets.

**Water treatment process simulator and intrusion detection dataset** (M.S. research, designed and built myself)
A three-tier design (supervision, control devices, physical process) after NIST SP 800-82, with three process stages (raw water intake, pH adjustment, chlorine dosing) on 2 HMIs, 3 PLCs and an attacker node. Ran 7 attack scenarios based on MITRE ATT&CK for ICS and captured PCAPs, process logs and attack labels on one timeline; 12 hours of normal operation gave a baseline of 974,199 packets. Showed that forged report messages cannot be told apart by function code alone, so process logs are needed as well.

**Domain knowledge-infused synthetic attack data — MDPI _Electronics_ (SCIE)** (published Jan. 2026, first of 6 authors)
Ran 6 ATT&CK for ICS attacks on a smart factory simulator (ICSSIM). With the amount of synthetic data and the training setup fixed, varied only what was given to the GPT API (normal-traffic statistics / attack technique descriptions / environment knowledge from running the attacks). Attack recall rose from 0.500 to 0.524 to 0.995; in an extended evaluation of 842 samples, normal/attack separation was 100% and attack type classification was 96.49%.

**M.S. thesis — Verifying the rationales generated by LLMs** (Aug. 2025 – Jun. 2026, sole author)
Converted Modbus/TCP records collected from my water treatment simulator into natural-language sentences and compared 8 LLMs under three conditions (no domain information / network structure provided / 4-bit QLoRA fine-tuning). Designed 4 metrics that score rationales on core ICS facts such as function code, address and written value. Fine-tuned models reached 99.1–100% binary accuracy, yet one model at 100% scored 32.9 out of 100 on rationale quality while a 99.1% model scored 83.6.

**ICT Challenge 2026 — Botnet detection with traffic imaging and XAI** (Mar. – Aug. 2026, team of 3)
Ranked 44 flow features by Random Forest importance and mutual information (0.6 : 0.4), converted them into 3-channel GASF · GADF · MTF images, and checked decisions with Grad-CAM. Attack detection F1 0.963 with the top 30 features (XGBoost 0.954). Analyzed 4 false positives and 133 false negatives from the botnet-only experiment with Grad-CAM and proposed whitelisting for the former and additional training for the latter. Special Prize (AWS) among 206 teams; ITRC Student Creative Project Grand Prize.

**KISA Smart Factory Security Living Lab — Traffic capture for OT asset identification** (undergraduate, 2023)
Responsible for data collection: captured traffic of 4 PLCs and 1 HMI through hub port mirroring. The data was used in a co-authored paper on identifying OT assets from protocol and TCP features (2023 Spring Conference of the Korean Institute of Next Generation Computing, second of 4 authors).

**SkillHub — A Korean guide to Claude Code Skills** (Oct. 2026 – present, solo) · [skillhub.skillhub-lab.workers.dev](https://skillhub.skillhub-lab.workers.dev)
React · TypeScript · Vite front end with a Cloudflare Workers API and D1 database. Grew from 53 Skills at launch in Nov. 2026 to 110 by Dec. 1.

## Skills

| Area | Tools |
| :--- | :--- |
| OT/ICS security | Modbus/TCP · PCAP capture and analysis (tcpdump, tshark, Wireshark) · Scapy · pymodbus |
| Standards | NIST SP 800-82 · IEC 62443 · MITRE ATT&CK for ICS |
| AI · LLM | PyTorch · Hugging Face Transformers · PEFT (4-bit QLoRA) · OpenAI API · Llama 3.1/3.2 · Qwen 2.5 · Gemma |
| ML · evaluation | scikit-learn · Random Forest · XGBoost · LightGBM · CatBoost · pandas · Grad-CAM · macro-F1 · rationale quality metrics |
| Development | Python · Docker Compose · Git · Streamlit · React · TypeScript · Vite · Cloudflare Workers · D1 · SQL |
| AI tools | Claude Code · Codex · ChatGPT |

## Awards & Competitions

- **ICT Challenge 2026, Special Prize (AWS)** — Ministry of Science and ICT · 206 teams, 32 finalists · Aug. 2026
- **ITRC Student Creative Project, Grand Prize** — IITP · Aug. 2026
- **LG Aimers 9th** (LG AI Research) — 18th of 1,090 teams online, 9th of 33 in the offline final · 2026
- **DACON AI competitions** — Deep-voice detection (75th of 480 teams) and dashcam-based fraud accident analysis · 2026
- **Pre-SKALA Online AI Bootcamp** (SK Inc.) — completed · Nov. 2026

## Education

- **M.S. in AI Convergence**, Graduate School, Dankook University · Sep. 2024 – Aug. 2026 · Computer Security & OS Lab
- **B.S. in Software**, Dankook University (transfer) · Mar. 2022 – Aug. 2024 · SW Security track

Language: TOEIC Speaking IM2 (Feb. 2026)
