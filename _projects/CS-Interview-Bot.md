---
layout: post
title: "CS Interview Bot"
display_area: ai-projects
display_order: 15
thumbnail_type: img
thumbnail_img: "assets/images/projects/CS-Interview-Bot/CS-Interview-Bot.png"
thumbnail_vid: ""
tags:
  - AI면접
  - React
  - Python
  - TTS
  - STT
---

<!-- preview -->

<div align="center"><img src="/assets/images/projects/CS-Interview-Bot/CS-Interview-Bot.png" width="100%" height="auto"></div>

## About

- 2026.11
- Python, React, Gemini API
- 학습 데이터를 직접 구성하고 AI의 답변 평가와 꼬리 질문을 통해 기술 면접을 연습하는 Windows 데스크톱 앱
- [Github](https://github.com/TaeAhnK/CS-Interview-Bot)

## Functions

<div align="center"><img src="/assets/images/projects/CS-Interview-Bot/CS-Interview-Bot-02.png" width="100%" height="auto"></div>
<div align="center"><img src="/assets/images/projects/CS-Interview-Bot/CS-Interview-Bot-03.png" width="100%" height="auto"></div>

- 주제·단원·개념별로 면접 범위를 선택하고 질문을 무작위로 추출
- 답변에 대한 AI 평가와 꼬리 질문을 받고, 면접 기록에서 답변과 평가 확인
- 공부 모드에서 개념별 질문과 예시 답변을 확인하고 음성으로 듣기
- 음성 답변을 로컬에서 텍스트로 변환하고, 내용을 확인·수정한 뒤 제출
- 들여쓰기 텍스트를 트리 구조로 변환해 학습 데이터를 생성·편집·저장

## 개발 과정

### 명세 작성과 작업 분리

먼저 요구사항을 정리해 AI가 제가 원하는 프로그램이 무엇인지 인지하게 했습니다. 기획에서 불명확한 부분과 예외 상황을 질문하게 하고, 답변을 통해 결정한 내용을 명세에 반영했습니다.

기획을 바탕으로 프로그램을 어떻게 설계할지 의논했습니다. 면접 진행, AI 연동, 데이터 관리, 음성 처리로 책임을 나누고, 각 기능이 주고받을 데이터와 연결 방식을 정했습니다.

명세를 바탕으로 개발 계획을 이슈로 나누고, 이슈 간 의존 관계를 그래프로 정리했습니다. 각 이슈가 한 번에 맡기기에 적절한 크기인지 검토하며, 단계적으로 진행할 수 있도록 작업을 분리했습니다.

### 병렬 에이전트 작업 배정

여러 에이전트가 작업을 진행할 수 있도록 이슈의 의존 관계에 따라 실행 순서를 정했습니다. 독립적으로 구현할 수 있는 작업은 병렬로 진행하고, 다른 작업의 결과가 필요한 경우에는 선행 작업을 마친 뒤 이어서 진행하게 했습니다. 연관된 기능을 구현한 세션은 이어서 작업을 진행해 맥락을 유지시켰습니다. 별도의 맥락에서 진행할 수 있는 작업은 새 세션에 배정하고, 선행 작업의 구현 결과와 완료 보고를 다음 작업에 전달해 에이전트 간 작업을 연결했습니다.

에이전트는 전체 대화를 상속하는 대신, 작업을 수행하는 데 필요한 내용을 기록해 다른 에이전트가 참고하게 했습니다. 기획 과정에서 결정한 내용은 문서에 반영하고, 작업 요청도 이 문서를 기준으로 작성했습니다. 작업이 끝난 뒤에는 구현 내용과 검증 결과를 보고하도록 하여, 완료 여부를 확인하고 후속 작업의 입력으로 사용했습니다.

### 구현 검증

AI가 생성한 코드의 동작을 확인하기 위해 기능별 기대 동작을 정리하고, 이를 기준으로 유닛 테스트를 작성하도록 했습니다. 기능을 추가하거나 수정할 때마다 테스트를 다시 실행하고, 실패 원인을 분석해 코드를 수정했습니다.

테스트를 통과한 뒤에는 직접 앱을 사용하며 실제 동작과 사용성을 확인했습니다. 발견한 문제는 발생 조건과 기대 동작으로 정리해 AI에 전달하고, 수정 결과를 다시 검토했습니다.