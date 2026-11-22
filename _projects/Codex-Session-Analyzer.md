---
layout: post
title: "Codex Session Analyzer"
display_area: ai-projects
display_order: 10
thumbnail_type: img
thumbnail_img: "assets/images/projects/Codex-Session-Analyzer/Codex-Session-Analyzer.png"
thumbnail_vid: ""
tags:
  - Codex
  - Rust
  - AI
---

<!-- preview -->

<div align="center"><img src="/assets/images/projects/Codex-Session-Analyzer/Codex-Session-Analyzer.png" width="100%" height="auto"></div>

## About

- 2026.10
- Rust, React, Tauri
- Codex의 세션 로그를 시각화해 AI가 어떤 과정을 거쳐 작업했고 어디에 토큰을 사용했는지 분석하는 Windows 데스크톱 앱
- [Github](https://github.com/TaeAhnK/Codex-Session-Analyzer)

## Functions

<div align="center"><img src="/assets/images/projects/Codex-Session-Analyzer/Codex-Session-Analyzer-01.png" width="100%" height="auto"></div>
<div align="center"><img src="/assets/images/projects/Codex-Session-Analyzer/Codex-Session-Analyzer-02.png" width="100%" height="auto"></div>

- 여러 세션과 서브에이전트의 작업을 타임라인으로 비교해 전체 작업 흐름 파악
- 사용자 요청부터 AI 응답, 실행 명령과 결과까지 작업 단위로 연결해 확인
- 세션·작업별 사용량과 비중을 비교해 토큰 소비가 집중된 구간 파악
- 실패한 명령의 반복 횟수와 출력을 모아 작업이 막힌 지점 확인
- AI가 어떤 파일을 읽고 검색했는지, 같은 파일에 반복 접근했는지 확인
