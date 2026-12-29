# [2026학년도 봄학기] 알고리즘

![Last Commit](https://img.shields.io/github/last-commit/Choroning/26Spring_Algorithms)
![Languages](https://img.shields.io/github/languages/top/Choroning/26Spring_Algorithms)

이 레포지토리는 알고리즘 과목의 강의 노트와 수업 결과물을 정리한 아카이브입니다.

*작성자: 박철원 (고려대학교(세종), 컴퓨터소프트웨어학과) - 2026년 기준 3학년*
<br><br>

## 📑 목차

- [레포지토리 소개](#about-this-repository)
- [강의 정보](#course-information)
- [사전 요구 사항](#prerequisites)
- [레포지토리 구조](#repository-structure)
- [라이선스](#license)

---


<br><a name="about-this-repository"></a>
## 📝 레포지토리 소개

- `Lecture-Notes/`에는 주차별(`Week##`) 강의 노트가 있고, 1\~6주차와 10\~12주차에는 실습 노트가 함께 있습니다.
- `Coursework/`에는 과제(안내문, 해설, 웹 앱 풀이 코드), 실습 코드와 해설, 중간고사 대비 자료, 팀 단위 텀 프로젝트가 있습니다.
- `Ch26`은 수업에서 다루지 않은 최대 유량과 매칭을 교재 26장을 바탕으로 보충한 단원이므로, [강의 정보 문서](Course-Information.ko.md)의 진도 표의 어느 주차에도 대응하지 않습니다.
- 모든 노트는 영어(`.md`)와 한국어(`.ko.md`) 파일이 짝을 이룹니다.

> **🤖 생성형 AI 도구 사용**
> 이 과목은 생성형 AI 도구 사용을 권장하며, 이 레포지토리는 코드 구현에 [Claude Code](https://claude.ai/download)와 [Gemini CLI](https://github.com/google-gemini/gemini-cli)를 사용합니다.

<br><a name="course-information"></a>
## 📚 강의 정보

- **학기:** 2026학년도 봄학기 (3월 - 6월)
- **소속:** 고려대학교(세종)

|학수번호      |강의명    |이수구분|교수자|개설학과|
|:----------:|:-------|:----:|:------:|:----------------|
|`DCSS309-00`|알고리즘|전공필수|이웅기 교수|컴퓨터소프트웨어학과|

### 과목 개요

알고리즘의 설계, 분석, 구현을 다룹니다. 알고리즘의 정확성과 시간 복잡도, 공간 복잡도 분석을 배우고, 분할 정복, 탐욕법, 동적 프로그래밍, 그래프 알고리즘 같은 핵심 설계 패러다임을 학습합니다. 교수자와 연구실, 수업 일정과 형식, 평가, 수업 운영 규정, 주차별 계획 및 진도, 참고 자료는 [강의 정보 문서](Course-Information.ko.md)에 정리했습니다.

<br><a name="prerequisites"></a>
## ✅ 사전 요구 사항

- 자료구조와 기본 프로그래밍에 대한 이해
- Python 인터프리터 설치
- 커맨드 라인 도구 사용에 익숙함

- **💻 개발 환경**

| 도구 | 회사 |  운영체제  | 비고 |
|:-----|:-------:|:----:|:------|
|Visual Studio Code|Microsoft|macOS|    |

<br><a name="repository-structure"></a>
## 🗂 레포지토리 구조

```plaintext
26Spring_Algorithms
├── Lecture-Notes               Weekly lecture notes, lab notes, and a supplementary unit
├── Coursework                  Assignments, lab code, midterm preparation, team-based term project
├── images                      Figures for all documents
├── Course-Information.ko.md    Course operations
├── Course-Information.md
├── LICENSE                     Documentation license (CC BY-NC-SA 4.0)
├── LICENSE-CODE                Code license (PolyForm Noncommercial 1.0.0)
├── README.ko.md
└── README.md
```

단원 목록은 [`Lecture-Notes` 색인](Lecture-Notes/README.ko.md)에, 과제와 실습 코드, 중간고사 대비 자료, 텀 프로젝트는 [`Coursework` 색인](Coursework/README.ko.md)에 있습니다.

<br><a name="license"></a>
## 🤝 라이선스

이 레포지토리의 문서(강의 노트, 해설, 요약지)는 [CC BY-NC-SA 4.0](LICENSE), 코드는 [PolyForm Noncommercial 1.0.0](LICENSE-CODE)에 따라 배포됩니다. 강의자료와 교재에서 가져온 그림과 예제 코드, 강의가 배포한 과제 원본과 템플릿 코드는 원저작자에게 권리가 있으며 이 라이선스의 대상이 아닙니다.

---
