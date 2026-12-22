<a href="https://www.gitanimals.org/en-US?utm_medium=image&utm_source=DaeunSon&utm_content=farm">
<img
  src="https://render.gitanimals.org/farms/DaeunSon"
  width="600"
  height="300"
/>
</a>

---

## 👩🏻‍💻 About Me

한 건의 데이터도 어긋나지 않는 시스템을 만드는 백엔드 개발자입니다.

- 동시 요청과 트래픽 폭주에도 데이터가 틀어지지 않도록 락과 Rate Limit으로 정합성을 지킵니다
- 결과를 그대로 믿지 않고, 원본 데이터와 대조해 수치로 검증합니다
- 결제·정산처럼 돈이 오가는 도메인의 트랜잭션, 동시성 제어, 장애 대응을 공부하고 있습니다

---

### 💻 Tech Stack
<div>
  <img src="https://img.shields.io/badge/Java-red?style=for-the-badge&logo=OpenJDK&logoColor=white">
  <img src="https://img.shields.io/badge/Spring Boot-6DB33F?style=for-the-badge&logo=Spring&logoColor=white">
  <img src="https://img.shields.io/badge/JPA-6DB33F?style=for-the-badge&logo=Hibernate&logoColor=white">
  <img src="https://img.shields.io/badge/Spring%20Security-6DB33F?style=for-the-badge&logo=Spring-Security&logoColor=white">
  <img src="https://img.shields.io/badge/MySQL-4169E1?style=for-the-badge&logo=MySQL&logoColor=white">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=Python&logoColor=white">
  <img src="https://img.shields.io/badge/Elasticsearch-005571?style=for-the-badge&logo=Elasticsearch&logoColor=white">
  <img src="https://img.shields.io/badge/MCP-411E2F?style=for-the-badge&logoColor=white">
  <img src="https://img.shields.io/badge/Claude%20API-D97757?style=for-the-badge&logo=Claude&logoColor=white">
  <img src="https://img.shields.io/badge/requests-3776AB?style=for-the-badge&logo=Python&logoColor=white">
  <img src="https://img.shields.io/badge/BeautifulSoup-4B8BBE?style=for-the-badge&logo=Python&logoColor=white">
</div>

### ☁️ Infra & DevOps
<div>
  <img src="https://img.shields.io/badge/AWS%20EC2-FF9900?style=for-the-badge&logo=amazon-aws&logoColor=white">
  <img src="https://img.shields.io/badge/MQTT-FF6C37?style=for-the-badge&logo=MQTT&logoColor=white">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=Docker&logoColor=white">
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=GitHub-Actions&logoColor=white">
</div>

### 🛠️ Tools
<div>
  <img src="https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=Postman&logoColor=white">
  <img src="https://img.shields.io/badge/IntelliJ%20IDEA-000000?style=for-the-badge&logo=IntelliJ-IDEA&logoColor=white">
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=GitHub&logoColor=white">
  <img src="https://img.shields.io/badge/Claude%20Code-D97757?style=for-the-badge&logo=Claude&logoColor=white">
</div>

### 🤝 Collaboration
<div>
  <img src="https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=Figma&logoColor=white">
  <img src="https://img.shields.io/badge/Notion-000000?style=for-the-badge&logo=Notion&logoColor=white">
</div>

---

## 🚀 Project

### [경제병아리](https://news.daeunson.dev) · 금융 문외한도 이해하는 매일 경제 뉴스 해설 서비스
2026.12– · 개인 프로젝트 (기획·개발·운영) · 서비스 운영 중

> 뉴스·공시를 수집해 금융용어를 풀이하고, 쉬운 해설과 목표 금융사 맞춤 정보를 제공

- 정부 보도자료 · DART 공시 · 한국은행 경제지표를 매일 수집하고, 공부할 가치가 큰 문서를 최대 5건 골라 해설과 함께 발행
- 수집 → 분류 → 중요도 평가 → 본문 추출 → 해설 → 용어 풀이 → 발행을 Spring Batch Job 하나로 구성하고, 같은 날짜로 재실행해도 중복이 생기지 않도록 멱등하게 저장
- 원문에 있는 사실만 쓰도록 LLM에 지시하고, 투자 조언 표현이 섞인 해설은 저장 전에 걸러 차단
- 목표 금융사의 공시를 따로 모으고, 회사 우선순위를 뉴스 선정 점수에 반영
- LLM 호출 비용을 기록해 하루 한도를 넘으면 호출을 멈추고, 배치 실패는 Discord로 알림
- `Java` `Spring Boot` `Spring Batch` `MySQL` `Claude API` `Next.js` `AWS` `Docker` `GitHub Actions`

### [Refactor.me](https://refactor-me-web.vercel.app) · 회사 기술 블로그 기반 프로젝트 제안 서비스
2026.09–10 · 5인 팀 (데이터·검증 담당) · 🏆 원티드 AI Championship 2026 TOP 20

> 회사가 기술 블로그에서 반복해서 다루는 문제를 뽑아, 취업 준비생에게 다음 프로젝트를 근거 글과 함께 제안

- 111개 회사 기술 블로그를 전수 조사해 후보 34곳을 추리고, 33개 회사 · 79개 회사×직무 조합 게시
- LLM이 인용한 글·문장이 실제 수집 데이터에 있는지 코드로 확인하는 검증기를 설계해 근거 없는 제안의 게시 차단
- 정상 근거의 39%를 버리던 검증 단계를 측정으로 찾아내 걷어 낸 뒤 79개 조합을 다시 생성
- 33개 회사 글 1,028건의 직무를 다시 분류하고 결과 검증
- Claude 모델 3종을 같은 표본으로 실제 API 비교 측정해 모델 선정 근거 마련
- `Python` `Claude API` `Claude Code`

### [job-trend-mcp](https://github.com/DaeunSon/job-trend-mcp) · 채용공고 수집·정규화 파이프라인과 MCP 서버
2026.06–08 개인 인턴 프로젝트 · 고도화 작업 진행 중

> 국내 6곳 · 해외 5곳 채용 사이트 → 원문 보존 → 표준 필드 정규화 → MCP tool 5개

- 사이트별 크롤러/파서로 원문을 수집하고 재파싱을 위해 그대로 보존
- 공통 정규화 함수와 taxonomy(직군 15 · 직무 53 · 스킬 91)로 표준 필드 변환
- 공고 검색, 스킬 트렌드, 연봉 요약, 직군별 공고 수, 회사별 채용 활동을 MCP tool로 제공 (stdio / Streamable HTTP)
- 웹 검색만으로는 0/18이던 데이터셋 일치율을 MCP 연결 후 18/18로 확인
- `Python` `MCP` `REST API`

### [SmartAir](https://github.com/DaeunSon/SmartAir-BE) · AI 기반 실내 공기질 관리 서비스
2025.03–06 · 백엔드 담당 · 🏆 전공심화공동체 최우수상 · 🏆 창의설계경진대회 최우수상

> IoT 센서 → Spring Boot 서버 → AWS 클라우드 → LSTM 기반 공기질 예측 및 자동 HVAC 제어

- Broker → Spring Integration → Service → DB/Cache/S3로 이어지는 MQTT 수신 파이프라인 설계, 토픽·QoS 정의
- 센서 재연결 시 메시지 폭주에 대비해 센서별 시간당 1,500건 Rate Limit(멀티스레드 안전 카운터) 도입
- 동시 수신 시 상태값 중복 갱신 문제를 serialNumber 동기화와 DB 비관적 락(PESSIMISTIC_WRITE)으로 해결
- 외부 API(LG ThinQ) 오류를 GlobalExceptionHandler와 커스텀 에러코드로 분리해 디버깅 시간 2~3시간 → 30분 이내로 단축
- Spring Boot 기반 REST API / JWT 인증 / 알림 시스템
- AWS EC2 + RDS + ECR + Docker Compose 기반 배포, GitHub Actions CI/CD (multi-arch buildx 활용)
- ALB → NLB 전환 / HTTPS 적용으로 안정성 개선
- `Java` `Spring Boot` `Spring Data JPA` `MySQL` `MQTT` `AWS` `Docker` `GitHub Actions`

---

## 📚 Study

- [leetcode-grind75](https://github.com/DaeunSon/leetcode-grind75) — LeetCode Grind 75 / Blind 75 풀이 (Java)
- [algorithm-notes](https://github.com/DaeunSon/algorithm-notes) — 자료구조와 알고리즘 개념 노트와 직접 구현

---

## 📝 Blog

[![velog](https://velo-card.profilecard.workers.dev/api?name=sn15dueo&theme=github_dark&width=600)](https://velog.io/@sn15dueo/posts)

---

## 📊 GitHub Stats
<img src="./profile-3d-contrib/profile-night-rainbow.svg?v=20260913b" alt="GitHub 3D contribution graph" />

## 📫 Contact
- 📧 Email: sn15dueo@naver.com

[![Velog Badge](https://img.shields.io/badge/Velog-20C997?style=for-the-badge&logo=velog&logoColor=white)](https://velog.io/@sn15dueo/posts)
