---
layout: post
title: "Pintos"
display_area: projects
display_order: 20
thumbnail_type: img
thumbnail_img: "assets/images/projects/Pintos/Pintos.png"
thumbnail_vid: ""
tags:
  - C
  - OS
  - 개인프로젝트
---

운영체제 수업에서 진행한 교육용 OS Pintos 프로젝트로 다양한 실험을 진행했습니다.
<!-- preview -->

<div class="print-hide">
<h2>Demo</h2>

<div style="width: 100%; height: 80vh; min-height: 500px; overflow: hidden; border: 1px solid #ddd; border-radius: 12px;">
  <iframe
    src="https://taeahnk.github.io/pintos-viewer/"
    title="Pintos Viewer"
    loading="lazy"
    allowfullscreen
    style="display: block; width: 100%; height: 100%; border: 0;"
  ></iframe>
</div>
</div>

<h2> About </h2>

- 2026.11
- C
- 1인 프로젝트
- 운영체제 수업에서 진행한 Pintos 프로젝트를 다시 진행하고,<br> Linux의 구현 방식을 적용해보며 실험을 진행했습니다.
- 운영체제의 동작을 쉽게 보기 위한 Viewer를 연결했습니다.
- [웹에서 실행하기](https://taeahnk.github.io/pintos-viewer/)


### Linux CFS 기반 CPU 스케줄링

기존 Pintos는 CPU 스케줄링에 MLFQS 방식을 사용했습니다.
최근에 CPU를 많이 사용한 스레드의 우선순위를 낮춰 다른 스레드에도 실행 기회를 주고, `nice` 값으로 스레드 별 우선순위를 조절합니다.

Linux의 CFS는 실제 CPU 사용 시간을 가중치로 보정하고(vruntime), 그 값이 가장 작은 스레드를 먼저 실행하는 방식입니다.
`nice` 값에 따라 스레드에 가중치를 부여해 CPU 배분 비율을 조절하고, 가중치가 큰 스레드는 vruntime이 천천히 증가해 더 많은 CPU 시간을 가집니다.
Pintos에 이 방식을 적용해 MLFQS와 어떤 차이가 있는 지 비교해보았습니다.

<div align="center"><img src="/assets/images/projects/Pintos/Pintos-01.png" width="80%" height="auto"></div>

`nice` 값에 따른 차이, 경쟁 스레드가 늘어나는 경우, 계산 스레드와 대기 스레드가 섞인 경우를 측정했고,
경쟁 스레드가 늘어나는 경우 완료 작업량 비율에서 뚜렷한 차이를 보였습니다.
CFS는 경쟁 스레드가 늘어나도 두 스레드의 작업량 비율을 가중치 비율에 가깝게 유지했지만, 
MLFQS는 경쟁 스레드 수에 따라 해당 비율이 크게 달라졌습니다.

실험을 통해 CFS가 가중치에 따른 CPU 배분을 더 일관되게 배분한다는 결론을 내릴 수 있었습니다.
다만 전체 처리량은 MLFQS보다 소폭 낮아, 배분의 일관성이 모든 성능 지표의 향상을 의미하지는 않았습니다.


### Linux MGLRU 기반 Page 교체

Pintos는 Clock 방식을 사용해 페이지를 교체합니다.
메모리가 부족해지면 페이지를 순서대로 조사해 접근 흔적이 있으면 접근 비트를 지워 기회를 한번 더 주고,
접근 흔적이 없으면 페이지를 교체 대상으로 선택합니다.

Linux의 MGLRU는 페이지를 접근 시기에 따라 여러 세대로 관리하고, 오래된 세대부터 메모리를 회수하는 방식입니다. 
접근이 확인된 페이지는 최신 세대로 이동시켜, 최근에 사용하는 페이지와 오랫동안 사용하지 않은 페이지를 구분합니다.

Pintos에 이 원리를 단순화해 적용해보았습니다.
페이지를 4개 세대로 관리하고, 최신 2개 세대를 교체 대상에서 보호했습니다.

순차 접근, 무작위 접근, 작은 영역의 반복 접근과 순차 접근을 섞은 경우, 반복 접근 영역이 중간에 바뀌는 경우를 구성해 
페이지 폴트, 스왑 입출력, 전체 실행 시간을 비교했습니다.
혼합 부하는 순차 영역을 16·64·128 페이지씩 접근할 때마다 고정된 32 페이지를 재사용하도록 구성했습니다. 

<div align="center"><img src="/assets/images/projects/Pintos/Pintos-02.png" width="80%" height="auto"></div>
<div align="center"><img src="/assets/images/projects/Pintos/Pintos-03.png" width="80%" height="auto"></div>

<br>
순차 접근 묶음이 16·64 페이지일 때는 Clock의 페이지 폴트와 실행 시간이 더 적었습니다.
반면 128페이지 조건에서는 세대 기반 정책의 페이지 폴트가 약 5.5%, 평균 실행 시간이 약 6.4% 감소했습니다. 
무작위 접근과 순차 접근에서는 뚜렷한 개선이 없었습니다.


실험을 통해 세대 기반 관리가 반복 사용하는 페이지의 규모와 재접근 간격, 사용 가능한 메모리 등에 따라 달라지고, 
항상 Clock보다 유리하지는 않다는 것을 확인했습니다. 


### Web에서 Pintos 보여주기

Pintos 프로젝트의 실행 결과를 웹에서 보여줄 방법을 고민하던 중, v86을 활용해 브라우저에서 운영체제를 실행하는 방법을 찾았습니다.
여기서 더 나아가 Pintos의 내부 동작을 관찰할 수 있도록 스레드, 메모리, 가상 메모리, 파일 이벤트를 기록하고 브라우저에서 읽어 React로 시각화했습니다.