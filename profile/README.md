# PitchPulse

**이기는 제안 발표를 위한 AI 리허설 코치**

SK AI Leader Academy (SKALA) · SKT 현업 발의 프로젝트 · 최종 프로젝트 본선 진출

## Overview

PitchPulse는 SKT 제안 발표자를 위한 **AI 기반 발표 분석·코칭 서비스**입니다. 제안요청서와 발표 자료를 실제 발화와 대조해 고객의 요구사항과 제안의 강점이 발표에 얼마나 반영됐는지 분석합니다.

발표자는 리허설 중에 발화 속도와 시선에 대한 피드백을 받고, 발표가 끝나면 실제 발표 내용을 바탕으로 생성된 예상 질문에 답하며 질의응답을 연습합니다. 팀원은 분석 리포트와 녹화 영상을 함께 검토하고, 보완이 필요한 구간에 댓글을 남길 수 있습니다.

## Background

SKT 현업자와의 멘토링에서 제안 발표 준비 과정을 살펴봤습니다. 발표자는 연습 중 놓친 내용이나 발표 습관을 스스로 파악하기 어려웠고, 검토자는 리허설을 반복할수록 자료 대조와 피드백 확인에 많은 시간을 들이고 있었습니다.

| 구분 | 발표자가 겪는 어려움 | 검토자가 겪는 어려움 |
| --- | --- | --- |
| 발표 내용 | 제한 시간 안에 제안의 핵심 메시지를 빠짐없이 전달하기 어려웠습니다. | 고객의 요구사항과 평가 기준을 실제 발표에서 다뤘는지 확인하려면 제안요청서와 발표 내용을 일일이 대조해야 했습니다. |
| 전달 방식 | 발표에 집중하는 동안 말이 빨라지거나 시선이 한쪽에 머무는 순간을 알아차리기 어려웠습니다. | 발표자의 습관을 구체적으로 짚어 주려면 해당 장면을 녹화 영상에서 다시 찾아야 했습니다. |
| 반복 연습 | 지난 리허설과 비교해 어떤 부분이 나아졌는지 판단하기 어려웠습니다. | 이전에 전달한 피드백이 다음 발표에 반영됐는지 확인하려면 같은 구간을 회차별로 찾아 비교해야 했습니다. |

## Key Features

### 01. 제안 자료 분석

제안요청서와 제안서, 발표 자료에서 고객의 평가 기준과 제안의 강점을 추출합니다. 발표자는 각 강점이 고객에게 중요한 이유와 근거를 검토하고, 발표에서 강조할 메시지를 선택합니다.

<details>
<summary>화면 보기</summary>

![제안의 강점과 고객에게 중요한 이유를 정리한 제안 전략 화면](https://raw.githubusercontent.com/Pitch-Pulse/.github/main/profile/assets/01-strategy.png)

</details>

### 02. 실시간 리허설 코칭

슬라이드와 카메라 화면, 경과 시간을 한 화면에서 확인하며 발표를 연습합니다. 말이 빨라지거나 시선이 한쪽에 머물면 실시간 피드백을 보고 발표 중에 바로 조절할 수 있습니다.

<details>
<summary>화면 보기</summary>

![슬라이드 옆에 경과 시간과 발표자 영상, 발표 대본이 표시된 리허설 화면](https://raw.githubusercontent.com/Pitch-Pulse/.github/main/profile/assets/02-rehearsal.png)

</details>

### 03. AI 모의 질의응답

AI가 제안 자료에서 예상 질문을 만들고, 리허설에서 실제로 설명한 내용을 반영해 질문을 다듬습니다. 발표자는 심사위원의 질문을 음성으로 듣고, 관련 슬라이드를 보며 제한 시간 안에 답변합니다.

<details>
<summary>화면 보기</summary>

![심사위원의 질문과 관련 슬라이드, 답변 준비 시간을 보여 주는 질의응답 화면](https://raw.githubusercontent.com/Pitch-Pulse/.github/main/profile/assets/03-qa.png)

</details>

### 04. 발표 분석 리포트

리포트에서 핵심 메시지가 실제 발표에 반영됐는지, 발표자가 인용한 수치가 자료와 일치하는지 확인합니다. 발화 속도와 시선이 시간에 따라 어떻게 달라졌는지도 살펴보고 다음 리허설에서 개선할 부분을 정합니다.

<details>
<summary>화면 보기</summary>

![발화 속도와 정면 시선 비율의 구간별 변화 및 코칭 의견을 담은 상세 리포트](https://raw.githubusercontent.com/Pitch-Pulse/.github/main/profile/assets/04-report.png)

</details>

### 05. 구간별 팀 피드백

검토자는 녹화 영상과 시간대별 발화 기록을 함께 보며 특정 문장에 댓글을 남깁니다. 발표자는 해당 구간을 다시 재생하고 답글로 팀원과 수정 방향을 논의합니다.

<details>
<summary>화면 보기</summary>

![녹화 영상 아래에 구간별 발화 기록과 댓글 버튼이 표시된 리허설 검토 화면](https://raw.githubusercontent.com/Pitch-Pulse/.github/main/profile/assets/05-review.png)

[발화별 댓글 표시 예시 보기](https://raw.githubusercontent.com/Pitch-Pulse/.github/main/profile/assets/comments.png)

</details>

## System Architecture

PitchPulse는 **리허설을 관리하는 서비스 영역**과 **AI 모델을 실행하는 전용 GPU 영역**을 분리했습니다. 왼쪽의 웹 클라이언트와 Spring Boot 서버가 발표 진행과 평가를 맡고, 오른쪽의 NVIDIA L4 환경에서 음성 인식·음성 합성·문서 인식을 처리합니다.

[![웹 클라이언트, 게이트웨이, 코어 서버와 전용 GPU 영역의 음성·문서 처리 경로를 보여 주는 PitchPulse 시스템 아키텍처](https://raw.githubusercontent.com/Pitch-Pulse/.github/main/profile/assets/architecture.png)](https://raw.githubusercontent.com/Pitch-Pulse/.github/main/profile/assets/architecture.png)

[아키텍처 원본 크게 보기](https://raw.githubusercontent.com/Pitch-Pulse/.github/main/profile/assets/architecture.png)

## Engineering

### 실시간 음성과 문서 처리의 경로 분리

발표 중에는 자막을 바로 보여 줘야 하지만, 문서 분석은 여러 페이지를 처리하는 동안 진행 상태를 추적해야 합니다. 두 작업의 특성에 맞춰 통신 방식을 나눴습니다.

| 처리 대상 | 데이터 흐름 |
| --- | --- |
| 실시간 음성 | 브라우저가 Caddy를 거쳐 음성 인식 서버와 WebSocket으로 음성과 자막을 주고받습니다. 확정된 발화 기록은 Spring Boot 서버로 전달합니다. |
| 발표 자료 | Spring Boot 서버가 RabbitMQ에 작업을 등록합니다. GPU 워커가 PaddleOCR-VL로 문서를 읽고 처리 결과를 큐로 돌려줍니다. |
| 예상 질문 | Spring Boot 서버가 자료와 발화 기록을 바탕으로 질문을 갱신합니다. 발표가 끝나면 Qwen3-TTS가 확정된 질문을 음성으로 변환합니다. |

### 발표 내용과 전달 방식의 연결

브라우저에서 MediaPipe로 시선과 자세를 측정하고, 음성 인식 서버에서 발화 내용과 머뭇거림을 추출합니다. Spring Boot 서버는 각 측정값을 발표 시점에 맞춰 평가합니다. 발표자는 리포트에서 지적된 구간을 다시 보며 당시 어떤 내용을 어떻게 설명했는지 확인할 수 있습니다.

### 데이터 저장과 모델 운영

리허설 기록과 문서 처리 상태는 PostgreSQL에, 문서 원본과 녹화 영상은 파일 저장소에 보관합니다. 운영 대시보드는 DCGM Exporter에서 GPU 지표를 수집해 모델 실행 환경의 자원 사용량을 보여 줍니다.

## Tech Stack

- **Frontend** — React, TypeScript, Vite, Tailwind CSS, Chart.js
- **Backend** — Java, Spring Boot, Spring Data JPA, Spring Security, Spring AI, Python, FastAPI
- **Database** — PostgreSQL 17 (서비스 데이터), SQLite (운영 대시보드)
- **Infrastructure** — Docker, Docker Compose, NGINX, Caddy, Tailscale
- **Messaging** — RabbitMQ (AMQP)
- **Real-time Communication** — WebSocket, Server-Sent Events (SSE)
- **Monitoring** — NVIDIA DCGM Exporter, React·FastAPI 기반 자체 대시보드
- **Testing** — Playwright, JUnit, Testcontainers
- **CI/CD** — GitHub Actions
- **Cloud** — Google Cloud Compute Engine (NVIDIA L4)
- **AI** — **OCR** (PaddleOCR-VL 1.6), **STT** (SeloWhisper), **TTS** (Qwen3-TTS 1.7B Base), **Vision** (MediaPipe), **LLM** (OpenAI API)

## Repositories

| 저장소 | 담당 기능 |
| --- | --- |
| [pp-client](https://github.com/Pitch-Pulse/pp-client) | 리허설 화면, 시선·자세 측정, 리포트와 팀 피드백 |
| [pp-core](https://github.com/Pitch-Pulse/pp-core) | 리허설 세션 관리, 발표 평가, 질문과 리포트 생성 |
| [pp-stt](https://github.com/Pitch-Pulse/pp-stt) | 실시간 음성 인식과 발화 기록 생성 |
| [pp-tts](https://github.com/Pitch-Pulse/pp-tts) | 예상 질문 음성 합성 |
| [pp-ocr](https://github.com/Pitch-Pulse/pp-ocr) | 문서 인식 작업 관리와 본문·표 추출 |
| [pp-gpu](https://github.com/Pitch-Pulse/pp-gpu) | GPU 모델 서버의 공통 API 규격과 테스트 환경 |
