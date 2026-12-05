<a id="top"></a>

<p align="center">
  <img src="docs/assets/readme/project-cover.jpg" alt="StockMoa 프로젝트 표지" width="100%">
</p>

<h1 align="center">공시를 읽고 모의 주문을 넣는 스톡모아</h1>

<p align="center">종목의 시세와 공시를 살펴보고, 관심종목에서 가상 계좌까지 이동합니다.<br>AI 공시 답변의 근거, 모의 주문의 체결 시점, 캐시 도입 전후의 성능을 문서로 확인할 수 있습니다.</p>

> [!NOTE]
> 이 프로젝트는 삼성 청년 SW·AI 아카데미(SSAFY)에서 진행한 팀 프로젝트입니다. 프로젝트 소스 코드는 외부 반출이 금지되어 있어 이 저장소에 포함하지 않았습니다.
> 직접 맡은 기능과 검증 결과는 아래에 정리했으며, [실행 화면](#screenshots)에서 기능별 시연을, [기술 아키텍처](#architecture)에서 설계 구조를 확인할 수 있습니다.

### 내가 맡은 일과 검증 결과

종목별 뉴스 방향을 집계하고, 기업 공시에서 답변 근거를 찾아 DART 원문으로 연결하는 기능을 맡았습니다. 이름이 비슷한 기업이 여럿일 때는 사용자가 종목을 확정하도록 했습니다. DB와 Spring, FastAPI, 모델을 연결한 통합 테스트에서 저장된 공시 발췌와 원문 링크가 함께 반환되는지 확인했습니다. [비슷한 기업명에서 공시 원문까지](#case-study)

<p align="center">
  <a href="#tech-stack">기술 스택</a> &nbsp;·&nbsp;
  <a href="#features">서비스 흐름</a> &nbsp;·&nbsp;
  <a href="#screenshots">실행 화면</a> &nbsp;·&nbsp;
  <a href="#architecture">기술 아키텍처</a> &nbsp;·&nbsp;
  <a href="#measurements">성능 측정</a> &nbsp;·&nbsp;
  <a href="#documentation">시연·문서</a>
</p>

---

<a id="tech-stack"></a>

## 01. 기술 스택

<p><strong>웹 · 서비스</strong><br>
  <img alt="React" src="https://img.shields.io/badge/React-236778?style=flat-square&amp;logo=react&amp;logoColor=white">
  <img alt="Spring Boot" src="https://img.shields.io/badge/Spring%20Boot-477936?style=flat-square&amp;logo=springboot&amp;logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-007D73?style=flat-square&amp;logo=fastapi&amp;logoColor=white">
</p>

<p><strong>데이터 · 검색</strong><br>
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL-356987?style=flat-square&amp;logo=mysql&amp;logoColor=white">
  <img alt="MongoDB" src="https://img.shields.io/badge/MongoDB-397947?style=flat-square&amp;logo=mongodb&amp;logoColor=white">
  <img alt="Redis" src="https://img.shields.io/badge/Redis-A44345?style=flat-square&amp;logo=redis&amp;logoColor=white">
  <img alt="Elasticsearch" src="https://img.shields.io/badge/Elasticsearch-286171?style=flat-square&amp;logo=elasticsearch&amp;logoColor=white">
</p>

<a id="features"></a>

## 02. 종목을 찾고 판단 근거를 확인하는 흐름

<table>
  <tr><th width="33%">탐색</th><th width="33%">공시 질의</th><th width="33%">가상투자</th></tr>
  <tr><td valign="top">종목의 현재가와 차트를 확인하고 관심종목에 담습니다. 기업 공시와 뉴스는 같은 종목에서 이어서 조회합니다.</td><td valign="top">저장된 공시 본문에서 관련 발췌를 찾습니다. 답변과 인용을 함께 읽어 해당 기업의 원문 근거를 확인합니다.</td><td valign="top">보유 종목과 예수금을 확인하고 시장가 또는 가격 조건 주문을 접수합니다. 계좌와 랭킹에서 결과를 확인합니다.</td></tr>
</table>

### 가격 조건 주문은 언제 체결될까?

예를 들어 **8,000원 이하 매수** 주문을 낸 뒤 평일 체결 구간에 7,998원 시세가 새로 들어오면 그 가격으로 모의 체결합니다. 접수 후 조건에 맞는 새 시세가 없으면 주문은 대기합니다. [주문·평가 방식](docs/architecture/mock-invest-design-decisions.md)

뉴스 방향 분석은 기사별·종목별로 상승·중립·하락을 표시합니다. MVP는 뉴스 제목을 사용하며 화면의 확신도는 분류기 내부 참고값입니다. [뉴스 분석 요구사항과 검증 범위](docs/specification/ai-news-prediction-requirements.md)

<a id="screenshots"></a>

## 03. 실행 화면

### 어느 회사의 배당인지 확인하고 공시 근거 찾기 · 13초

‘모음’만 입력하면 두 기업 중 어느 곳인지 되묻습니다. ‘모음전자’로 좁히면 주당 250원의 근거 문단을 펼쳐 볼 수 있습니다. 이어서 ‘그 회사 해외 매출은?’이라고 물으면 같은 기업의 공시를 검색하고, 해당 내용이 없어 답변을 유보합니다.

기업과 공시는 가상 자료입니다. 외부 모델의 질문 해석과 문장 생성은 테스트 응답으로 대체했습니다. 종목 확인, 후속 질문의 기업 연결, 공시 검색과 인용 검증은 프로젝트의 Java 서비스에서 실행했습니다.

![기업명을 확인한 뒤 배당 근거를 열고 해외 매출 질문에 근거 부족 안내를 받는 과정](docs/assets/readme/disclosure-follow-up.gif)

### 선 차트에서 캔들 차트로 바꿔 가격 읽기 · 11초

가상 종목 ‘한빛전자’의 일별 시세 252개를 로컬 앱에 불러왔습니다. 선 차트를 캔들 차트로 바꾸고 구간을 확대하면 커서가 가리키는 날의 시가, 고가, 저가, 종가를 확인할 수 있습니다.

![가상 종목의 차트를 캔들로 전환하고 확대해 날짜별 가격을 확인하는 과정](docs/assets/readme/stock-chart.gif)

---

로컬 시연에서 캡처한 시장 대시보드입니다. 시연용 시세로 지수와 종목을 둘러보고, 예시 기사와 테스트 기업 공시로 분석 결과의 근거를 확인합니다.

### 시장 대시보드

<a href="docs/assets/readme/demo-market.jpg"><img src="docs/assets/readme/demo-market.jpg" alt="코스피·코스닥과 원/달러 환율, 거래가 활발한 종목을 모은 시장 대시보드" width="100%"></a>

<table>
  <tr>
    <td width="50%" valign="top"><strong>뉴스 분석</strong><br><a href="docs/assets/readme/demo-news.jpg"><img src="docs/assets/readme/demo-news.jpg" alt="선택한 시연 기사의 분석 방향과 판단 근거가 오른쪽에 표시된 뉴스 피드" width="100%"></a></td>
    <td width="50%" valign="top"><strong>공시 질의</strong><br><a href="docs/assets/readme/demo-disclosure.jpg"><img src="docs/assets/readme/demo-disclosure.jpg" alt="테스트 기업의 배당 질문에 대한 답변과 근거 공시, DART 원문 링크" width="100%"></a></td>
  </tr>
</table>

<a id="gallery"></a>

<details>
<summary>브랜드와 서비스 일러스트 보기</summary>

<table>
  <tr>
    <td width="50%" valign="top"><strong>서비스 로고</strong><br><a href="frontend/public/stockmoa-logo-integrated-hq-1024.png"><img src="frontend/public/stockmoa-logo-integrated-hq-1024.png" alt="상승 화살표와 막대그래프를 결합한 스톡모아 심볼" width="100%"></a><br>종목과 시세를 다루는 서비스를 나타내는 브랜드 심볼입니다.</td>
    <td width="50%" valign="top"><strong>AI 예측 영역</strong><br><a href="frontend/public/ai-prediction-hero-3d-simple.png"><img src="frontend/public/ai-prediction-hero-3d-simple.png" alt="푸른 선 그래프를 입체 패널로 표현한 AI 예측 영역 일러스트" width="100%"></a><br>예측 화면을 위해 제작한 일러스트입니다.</td>
  </tr>
</table>

[대시보드 일러스트 원본](frontend/public/ai-prediction-hero-3d-dashboard-wide.png) · [전체 이미지 자료](frontend/public)

</details>

<a id="architecture"></a>

## 04. 기술 아키텍처

<a href="docs/assets/readme/architecture.png"><img src="docs/assets/readme/architecture.png" alt="React와 Spring Boot에서 FastAPI, MySQL, MongoDB, Redis, Elasticsearch로 요청이 분기되는 스톡모아 아키텍처" width="100%"></a>

<details>
<summary>요청 흐름을 Mermaid로 보기</summary>

```mermaid
flowchart LR
    W["사용자 웹 · 관리자 웹"] --> S["Spring Boot API"]
    S --> M[("MySQL · 종목과 거래 원장")]
    S --> D[("MongoDB · 공시 본문")]
    S --> R[("Redis · 캐시와 실시간 상태")]
    S --> E[("Elasticsearch · 검색 색인")]
    S --> F["FastAPI · 뉴스 분류와 공시 질의"]
```

도식에 사용한 아이콘 · [Devicon](https://github.com/devicons/devicon/tree/v2.17.0) · [Simple Icons](https://github.com/simple-icons/simple-icons/tree/13.21.0) · [AWS Architecture Icons](https://aws.amazon.com/architecture/icons/)

</details>

공시 원문은 MongoDB에, 주문·계좌처럼 관계 정합성이 중요한 기록은 MySQL에 저장합니다. 검색 색인은 원본에서 다시 만들 수 있습니다. [구성 요소별 책임과 장애 시 처리](docs/architecture/system-overview.md)

<a id="case-study"></a>

### 비슷한 기업명에서 공시 원문까지

가령 **“한빛의 배당은 얼마야?”**라는 질문에 ‘한빛전자’와 ‘한빛산업’이 모두 검색됐다고 가정해 보겠습니다. 아래 기업명은 동작을 설명하기 위한 가상의 예시입니다.

1. **기업 확인.** 후보 두 곳을 제시해 어느 기업인지 묻습니다. 사용자가 ‘한빛전자’를 선택하면 “작년에는?”이라는 후속 질문도 같은 종목을 기준으로 처리합니다.
2. **답변 근거 선택.** Spring이 선택한 종목의 저장된 공시에서 관련 대목을 고릅니다. FastAPI는 발췌문과 질문을 모델에 전달하고, 답변의 인용 번호가 실제 발췌문을 가리키는지 검사합니다.
3. **원문 대조.** 사용자는 답변 아래에서 근거 문장을 읽고 DART 원문을 열 수 있습니다. 적재한 공시에서 근거를 찾지 못하면 답변을 유보합니다.

실제 앱의 시연 캡처에는 테스트 기업의 배당 질문, 인용 번호, 근거 문장과 원문 링크가 함께 보입니다. [공시 질의 화면](docs/assets/readme/demo-disclosure.jpg)

<a id="measurements"></a>

## 05. 캐시 도입 전후의 부하 측정

단일 인스턴스에서 JVM 3코어, DB 연결 풀 4개로 동일한 부하를 주고 Redis 캐시 사용 여부를 비교했습니다.

| 지표 | 캐시 미사용 | Redis 캐시 |
| --- | --- | --- |
| 초당 처리 요청 | 178.66건 | 286.13건 |
| 응답 시간 p95 | 1.17초 | 113.65ms |
| MySQL 연결 획득 대기 평균 | 431.60ms | 8.85ms |

DB 연결 대기는 줄었지만 같은 실험에서 MongoDB 공시 목록의 p95는 악화됐습니다. [측정 요약](docs/measurements/performance-summary.md)에서 캐시 무효화와 인스턴스 수, 검색 방식에 따른 결과도 볼 수 있습니다.

<a id="documentation"></a>

## 06. 시연과 상세 문서

| 자료 | 살펴볼 내용 |
| --- | --- |
| [기능별 시연 시나리오](docs/demo-scenario.md) | 시세 조회, 관심종목, 가상투자, 공시 질의, 커뮤니티 |
| [통합 요구사항](docs/specification/stockmoa-requirements.md) | 서비스 범위와 사용자별 권한, 데이터 정합성 기준 |
| [AI 뉴스 분석 요구사항](docs/specification/ai-news-prediction-requirements.md) | 기사별 분류와 종목별 집계의 차이, 후속 검증 항목 |

<details>
<summary>원본 문서와 발췌 기준</summary>

GitLab 기본 브랜치 `develop`의 문서에서 관련 절을 발췌하고 일부 문장을 정리했다. 문서에 적힌 제안, 측정 결과와 적용 범위는 원문 작성 시점을 기준으로 한다. [원본 문서 디렉터리](https://lab.ssafy.com/s15-fintech-finance-sub1/S15P21B209/-/tree/5b4be1817d9c7c86b75bd6a3bf5bc10e8baa695b/docs)

</details>

---

<p align="center"><strong>StockMoa · 스톡모아</strong> &nbsp;·&nbsp; <a href="#top">맨 위로 돌아가기 ↑</a></p>
