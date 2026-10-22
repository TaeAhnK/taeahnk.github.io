---
layout: post
title: "SevenCrush"
display_area: projects
display_order: 45
thumbnail_type: img
thumbnail_img: "assets/images/projects/SevenCrush/SevenCrush.png"
thumbnail_vid: ""
tags:
  - Unity
  - AI Native
  - 2D
  - 개인프로젝트
---

AI만 사용해 진행한 개인 프로젝트입니다. 주사위를 활용한 전략 보드게임입니다.

<!-- preview -->

<div class="print-hide">
<h2>Demo</h2>
    <div align="center"><img src="/assets/images/projects/SevenCrush/SevenCrush00.png" width="40%" height="auto"></div>
<!-- <div class="youtube-embed">
  <iframe 
    src="https://www.youtube.com/embed/F2qwxJidN-w" 
    frameborder="0" 
    allowfullscreen="true">
  </iframe>
</div> -->
<details>
    <summary class="print-hide">Web Version을 플레이할 수 있습니다. (소리 주의)</summary>
    <div style="">
    <iframe frameborder="0" src="https://itch.io/embed-upload/19900410?color=333333" allowfullscreen="" width="760" height="700"><a href="https://tenny0124.itch.io/sevencrush">Play SevenCrush on itch.io</a></iframe>
    </div>
</details>
</div>

<h2> About </h2>

- 2026.10 (1주)
- 1인 프로젝트
- Unity 6.3, C#, Unity CLI, GPT-6.1
- Unity 에디터를 최대한 사용하지 않고 GPT-6.1과 Unity CLI를 최대한 활용해 진행한 프로젝트
- 인접 주사위와의 합을 7로 만들어 상대를 제거하며 높은 점수를 획득하면 승리하는 보드게임
- [플레이 링크 \(itch.io\)](https://tenny0124.itch.io/sevencrush)
<!-- - [관련 블로그 포스트](https://code-in-coffee.tistory.com/58) -->

## Environment

이번 프로젝트의 목표는 Unity 에디터의 직접 조작을 최소화하고, GPT가 Unity CLI를 통해 게임을 구현하도록 하는 것이었습니다.

역할을 다음과 같이 나누어 병렬 작업을 진행했습니다. 기획 에이전트에 필요한 기능을 설명하면 SPEC을 작성하고, 개발 에이전트는 필요한 기술을 조사해 RESEARCH에, 구현 구조와 책임을 DESIGN에 정리했습니다. 저는 설계를 검토하고 승인한 뒤 코드 작성과 프로젝트 적용을 요청했습니다. 기획을 단계별로 구체화하고 검토하여, 의도와 다른 구현을 조기에 발견하고자 했습니다.

<div align="center"><img src="/assets/images/projects/SevenCrush/SevenCrush01.png" width="80%" height="auto"></div>

<div align="center"><img src="/assets/images/projects/SevenCrush/SevenCrush02.png" width="80%" height="auto"></div>

구현 후에는 QA 에이전트가 테스트 코드와 실행 결과를 통해 동작을 확인하고, 저는 직접 플레이하며 조작감과 진행 흐름을 검토했습니다. 완료한 기능과 설계 결정은 LLM Wiki에 기록해, 이후 작업에서 기존 규칙과 구현 맥락을 참조하도록 했습니다.

## 개발자의 역할

저는 게임 로직과 기능을 정의하고, AI가 제안한 설계와 구현 결과를 검토했습니다. 검토 과정에서는 다음과 같이 구조와 문제 해결 방향을 변경했습니다.

### Game Logic

SevenCrush는 4×4 보드에서 주사위를 배치하며 점수를 경쟁하는 게임입니다. 인접한 상대 주사위와 눈의 합이 7이면 상대 주사위를 제거하고, 제거되지 않는 특수 주사위를 보상으로 배치합니다. 규칙을 바탕으로 일어날 법한 예외 케이스를 별도로 정리해 테스트 케이스로 사용할 것을 요청 했습니다.

### Architecture

초기 설계에서는 게임 로직이 Unity에 묶여 있었습니다. 그러나 이후 상대 AI 개발과 반복 시뮬레이션을 고려하면, 규칙을 검증할 때마다 Unity에 의존하는 구조는 속도와 토큰면에서 불리하다고 생각했습니다.

<div align="center"><img src="/assets/images/projects/SevenCrush/SevenCrush03.png" width="80%" height="auto"></div>

<div align="center"><img src="/assets/images/projects/SevenCrush/SevenCrush04.png" width="80%" height="auto"></div>

게임 코어를 Unity에 의존하지 않는 순수 C# 코어로 분리하도록 설계 방향을 수정했습니다. Unity는 입력, 화면, 연출을 담당하고, 같은 코어를 CLI에서도 실행하도록 구성했습니다.

그 결과 실제 게임과 시뮬레이션에서 규칙을 중복 구현하지 않고, 자동 대국·기록 재현·학습 데이터 수집·독립 테스트에 동일한 로직을 사용할 수 있었습니다.

### AI

상대 플레이어는 처음에 MCTS로 구현했습니다. 하지만 모바일 웹 테스트에서 딜레이가 길어져 플레이 경험이 좋지 않았습니다.

문득 MCTS가 선택한 행동을 신경망이 학습하면 탐색 비용이 줄어들 지 않을까라는 아이디어가 떠올랐습니다. 이 방향으로 GPT에 실험 설계를 요청하고, CLI 대국 기록을 활용한 모델 학습을 진행했습니다. MCTS와의 행동 일치율을 확인하고, 별도의 자동 대국으로 실제 대결 결과도 비교했습니다.

MCTS10000을 학습한 모델은 약 72%의 일치율을 보였고, MCTS500과의 대국에서 승률 약 70%를 기록했습니다. 이는 MCTS10000과 비슷한 수치로(승률 72%) 대체할 수 있는 난이도라고 판단해 반복 탐색 대신 모델 추론으로 상대 AI 작동 방식을 변경했습니다.

## Optimization

Project Auditor와 이전 프로젝트에서 활용한 최적화 기법을 사용해 최적화를 진행했습니다.
불필요한 메모리 할당이 일어나는 부분을 제거하고, 사용하지 않는 리소스를 정리했습니다. 배포 파일에서는 모바일 웹에 최적화된 압축 방식과 해제 방식을 설정했습니다.

<div align="center"><img src="/assets/images/projects/SevenCrush/SevenCrush05.png" width="80%" height="auto"></div>

최적화 전 기준 빌드와 릴리스 빌드를 비교한 결과, 빌드 용량은 36.79MiB에서 20.69MiB로 약 43.75% 감소했습니다. Chrome 기준 최초 다운로드에서도 전송량이 약 43.75% 감소했습니다.

iPhone 13의 Safari에서 Hard 난이도를 약 1분간 측정한 결과, 대국 씬 진입 후 평균 프레임 타임 8.37ms를 기록해 목표한 30fps+발열 제어 여유 35%를 달성했습니다. 

## Token Usage

프로젝트에 사용한 총 토큰은 약 9.75억 토큰으로 집계되었습니다.

<div align="center"><img src="/assets/images/projects/SevenCrush/SevenCrush06.png" width="80%" height="auto"></div>

사용량을 분석하던 중, 빌드나 테스트 데이터 생성 같이 명령을 실행하고 대기하는 과정에서 진행 여부를 확인하기 위해 사용한 토큰이 많은 비율을 차지하는 것을 발견했습니다. 이를 보완하기 위해 앞으로는 프로세스 완료를 감지하는 훅을 두는 방식으로 토큰 사용량을 줄여볼 계획입니다.


## Epilouge

이번 프로젝트에서는 Unity 역량을 키우기 보다는 AI 시대의 개발자의 역할은 무엇일까를 고민해보았습니다. 코딩은 AI가 더 잘하고, 앞으로 더 잘해질 상황에서 개발자의 역할은 문제를 정의하고 AI의 구현을 검증하는 것 같습니다. 결국 어떤 것을 만들어야 하는지는 사람이 정하는 것이고, 결과물을 사용하는 것도 사람이기 때문입니다. 그리고 아직 AI의 설계는 개발자가 검토하며 방향을 잡아줄 필요가 있기 때문입니다. 더 나아가 어떻게 효율적으로 AI를 사용할 것인지도 고민해야 합니다. 토큰은 비용이고, AI가 잘못 만든 것을 다시 제대로 만드는 것도 비용입니다. 이를 위한 다양한 방법을 더 연구해봐야겠습니다.