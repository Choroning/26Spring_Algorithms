# 강의 정보

[레포지토리 안내](README.ko.md) | [English](Course-Information.md) | [한국어](Course-Information.ko.md)

> **최종 수정일:** 2026-12-20

## 목차

- [1. 교수자 및 연구실](#1-교수자-및-연구실)
- [2. 수업 일정 및 형식](#2-수업-일정-및-형식)
- [3. 평가](#3-평가)
- [4. 수업 운영 규정](#4-수업-운영-규정)
- [5. 주차별 계획 및 진도](#5-주차별-계획-및-진도)
- [6. 참고 자료](#6-참고-자료)

---

<br>

## 1. 교수자 및 연구실

- **교수자:** 이웅기 교수 (Prof. Unggi Lee)
- **연구실:** [LEAP Lab](https://codingchild2424.github.io/lab-website/)에서 교육 분야 생성형 AI, 교수학적 정렬, 대규모 언어 모델, 지식 추적을 연구합니다.

---

<br>

## 2. 수업 일정 및 형식

- **교과목 개요:** 컴퓨터과학과 데이터 기반 문제 해결의 기초인 알고리즘의 설계, 분석, 구현을 다룹니다. 분할 정복, 탐욕 기법, 동적 프로그래밍, 그래프 알고리즘 같은 기본 패러다임과 이를 뒷받침하는 자료구조를 배우고, 알고리즘의 정확성, 점근적 시간 복잡도와 공간 복잡도, 전략 사이의 트레이드오프를 다룹니다.
- **이수구분:** 전공필수
- **개설학과:** 컴퓨터소프트웨어학과
- **선수 과목:** 자료구조 이수를 강력히 권장하며, Python, C, C++ 같은 고급 언어 하나 이상의 프로그래밍 경험이 필요합니다.
- **학점:** 3학점 (주 3시간)
- **수업 시간:** 화요일 8~9교시, 목요일 7교시
- **강의실:** 과학기술2관 310호
- **수업 형식:** 영어로 강의하며, 1교시에 퀴즈와 이론 강의(전반부), 2교시에 이론 강의(후반부), 3교시에 실습을 진행합니다.

---

<br>

## 3. 평가

| 항목 | 비율 |
|:-----|-----:|
| 과제 (퀴즈 5%, 가정 과제 5%) | 10% |
| 중간고사 (필기) | 30% |
| 기말고사 (텀 프로젝트) | 30% |
| 기말고사 (필기) | 30% |

- **과제:** 가정 과제는 2~6주차에 총 5회 실시하며, 매회 그 주에 배운 알고리즘을 적용한 웹 애플리케이션을 구축합니다. 과제의 해설은 [`Coursework` 색인](Coursework/README.ko.md)에 있습니다.
- **퀴즈:** 3\~7주차와 9\~13주차 1교시 시작 시 실시하며, 지난주 내용을 다루고 필기시험에 출제될 수 있습니다.
- **텀 프로젝트:** 9\~13주차에 진행하는 팀 단위 텀 프로젝트로, 3\~4명이 한 팀이 되어 수업에서 다룬 모든 알고리즘을 적용한 웹 애플리케이션을 구축하며, 작동하는 애플리케이션과 보고서, 발표를 산출물로 냅니다.
- **중간고사:** 8주차에 손글씨 필기시험으로 1시간 동안 치렀으며, 디지털 기기는 사용할 수 없습니다.
- **중간고사 범위:** `W01_LEC_Introduction-to-Algorithms`부터 `W06_LAB_Dynamic-Programming`까지입니다. 강의 노트로는 1\~6주차에 해당합니다.
- **기말고사:** 텀 프로젝트와 15주차의 필기시험으로 나누어 평가하며, 필기시험은 손글씨로 1시간 동안 치렀습니다.
- **기말고사 범위:** 필기시험은 `W09_LEC_Search-Trees`부터 `W14_LEC_Approximation-Algorithms`까지입니다. 강의 노트로는 9\~14주차에 해당합니다.

---

<br>

## 4. 수업 운영 규정

- **출석:** 출석 점수는 없지만, 전체 수업 시수의 3분의 1을 초과해 결석하면 성적이 부여되지 않습니다.
- **생성형 AI 사용:** 퀴즈에서는 생성형 AI 사용이 금지됩니다. 실습, 과제, 텀 프로젝트에서는 코딩 에이전트 같은 생성형 AI 도구를 사용할 수 있고 적극적인 사용을 권장하며, 과제에서는 자신의 추론과 설계 선택을 명확히 설명해야 합니다.

---

<br>

## 5. 주차별 계획 및 진도

| 주차 | 수업일 (화, 목) | 계획된 주제 | 진행한 강의자료 |
|:----:|:-----|:-----|:-----|
| 1주차 | 3/3, 3/5 | 알고리즘 소개 | W01_LEC_Introduction-to-Algorithms<br>W01_LAB_Coding-Agents |
| 2주차 | 3/10, 3/12 | 알고리즘 설계 및 복잡도 분석 | W02_LEC_Algorithm-Design-and-Complexity-Analysis<br>W02_LAB_Complexity-Analysis-Practice<br>HW1 |
| 3주차 | 3/17, 3/19 | 배열, 스택, 큐, 기본 정렬 알고리즘 | W03_LEC_Arrays-Stacks-Queues-and-Basic-Sorting-Algorithms<br>W03_LAB_Sorting-Algorithm-Implementation-and-Benchmark<br>HW2 |
| 4주차 | 3/24, 3/26 | 분할 정복 알고리즘 | W04_LEC_Divide-and-Conquer-Algorithms<br>W04_LAB_Advanced-Divide-and-Conquer<br>HW3 |
| 5주차 | 3/31, 4/2 | 탐욕 알고리즘 | W05_LEC_Greedy-Algorithms<br>W05_LAB_Greedy-Algorithms<br>HW4 |
| 6주차 | 4/7, 4/9 | 동적 프로그래밍 | W06_LEC_Dynamic-Programming<br>W06_LAB_Dynamic-Programming<br>HW5 |
| 7주차 | 4/14, 4/16 | 복습 및 문제 풀이 | W07_LEC_Midterm-Review<br>W07_LAB_Midterm-Exam-Preparation |
| 8주차 | 4/21, 4/23 | 중간고사 | - |
| 9주차 | 4/28, 4/30 | 탐색 트리 | W09_LEC_Search-Trees<br>W09_LAB_Claude-Code-Tutorial-and-Project-Kickoff |
| 10주차 | 5/5 (공휴일), 5/7 | 해시 테이블 및 집합 자료구조 | W10_LEC_Hash-Tables-and-Set-Data-Structures<br>W10_LAB_Hash-Tables-and-Project |
| 11주차 | 5/12, 5/14 | 그래프 알고리즘 I | W11_LEC_Graph-Algorithms-I<br>W11_LAB_Graph-Traversal-and-Project |
| 12주차 | 5/19, 5/21 | 그래프 알고리즘 II | W12_LEC_Graph-Algorithms-II<br>W12_LAB_Shortest-Paths-and-Project |
| 13주차 | 5/26, 5/28 | NP-완전 문제 및 근사 알고리즘 | W13_LEC_NP-Completeness-and-Approximation-Algorithms<br>W13_LAB_Project-Finalization-and-Presentations |
| 14주차 | 6/2, 6/4 | 기말고사 (텀 프로젝트) | W14_LEC_Approximation-Algorithms |
| 15주차 | 6/9, 6/11 | 기말고사 (필기) | - |
| 16주차 | 6/16, 6/18 | 자율학습 주간 | - |

---

<br>

## 6. 참고 자료

| 유형 | 내용 |
|:-----|:-----|
| 교재 | T. H. Cormen, C. E. Leiserson, R. L. Rivest, and C. Stein, *Introduction to Algorithms*, 3rd ed. Cambridge, MA, USA: MIT Press, 2009. (CLRS) |
| 강의자료 | [교수자 제공 Markdown 노트 및 슬라이드 (GitHub)](https://github.com/codingchild2424/2026-lecture-algorithm) |
| 코딩 연습 | [백준](https://www.acmicpc.net/), [프로그래머스](https://programmers.co.kr/), [LeetCode](https://leetcode.com/), [Codeforces](https://codeforces.com/), [solved.ac](https://solved.ac/) |
| 알고리즘 시각화 | [VisuAlgo](https://visualgo.net/), [자료구조 시각화](https://www.cs.usfca.edu/~galles/visualization/Algorithms.html) |
| 보충 단원 참고 자료 | T. H. Cormen, C. E. Leiserson, R. L. Rivest, and C. Stein, *Introduction to Algorithms*, 4th ed. Cambridge, MA, USA: MIT Press, 2022. 26장의 안정 매칭은 이 판의 25.2절을 따랐고, 그 밖의 출처는 26장의 참고 문헌에 적었습니다. |
