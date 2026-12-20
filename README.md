# 안태형 · 202117321antaehyoung

사람들이 실제로 끝까지 써 보는 서비스를 만드는 걸 좋아합니다.
2026년에는 웹 서비스 **스위칭**과 착시 LED 디스플레이 **펜로즈 디스플레이**를 만들었습니다.

**기술**: Java · Spring Boot · Spring Data JPA · Flyway · MySQL · Docker · Linux 서버 배포(JCloud) · HTML/JavaScript · ESP32 · Teachable Machine

---

## 1. 스위칭 — 남의 루틴으로 살아 보고, 내 루틴을 키워요

`개인 프로젝트` · `2026.12` · `웹서비스설계 Term Project`

![스위칭 첫 화면](assets/switching-home.jpg)

잘 해낸 사람의 공부·운동·생활 루틴을 며칠 동안 그대로 살아 보고(스위칭), 좋았던 것은 내 루틴에 담는 플래너 웹 서비스입니다.
끝까지 해낸 사람만 하트를 줄 수 있어서, 실제로 효과가 검증된 루틴이 위로 올라옵니다.

| 항목 | 내용 |
|---|---|
| 주요 기능 | 회원가입·로그인(JWT) · 루틴 만들기(일수·요일 루틴, 사이클, 여러 날 함께 고르기) · 스위칭(매일 체크, 70%면 그날 완료, 완주율·달성률·일차별 달성률) · 후기·하트·칭호 · 친구와 루틴 교환(1·3·7일 체험) |
| 기술 | Java 21, Spring Boot 4.2, Spring Data JPA, Flyway, MySQL 8.4 / H2, JWT(jjwt), HTML + JavaScript 모듈, Docker Compose, JCloud |
| 본인 역할 | 개인 프로젝트: 서비스 기획과 업무 규칙 결정, 화면 사용성 개선 방향 결정, JCloud 서버 구성·배포 운영, 검증. 코드 작성에는 AI 도구(Claude Code)를 활용했고 작업별 기록을 [`docs/ai-usage.md`](https://github.com/202117321antaehyoung/webservice-project-202117321/blob/main/docs/ai-usage.md)에 남겼습니다 |
| 검증 | 자동화 테스트 198개(정상 · 인증·권한 위반 · 입력·상태 오류 · 중복 요청 · 처리 도중 오류), 브라우저와 MySQL에서 확인 |
| 링크 | [코드](https://github.com/202117321antaehyoung/webservice-project-202117321) · [배포 주소](http://s.jedutools.io:51053) · [시연 영상](https://youtu.be/UnboxTo2Lkw) · [보고서 PDF](https://github.com/202117321antaehyoung/webservice-project-202117321/blob/main/docs/report.pdf) |

| 루틴 상세 · 스위칭 시작 | 오늘 할 일 체크 |
|---|---|
| ![루틴 상세](assets/switching-detail.jpg) | ![오늘 할 일 체크](assets/switching-trial.jpg) |

**실행 방법** (Java 21만 있으면 됩니다)

```powershell
git clone https://github.com/202117321antaehyoung/webservice-project-202117321.git
cd webservice-project-202117321
.\gradlew.bat bootRun   # http://localhost:8080 (H2 메모리 DB)
.\gradlew.bat test      # 자동화 테스트 198개
```

운영 서버와 같은 구성(앱 + MySQL, Docker)으로 실행하는 방법은 [저장소 README](https://github.com/202117321antaehyoung/webservice-project-202117321#readme)에 있습니다.

---

## 2. 펜로즈 디스플레이 — 착시로 입체감을 만드는 LED 광고판

`팀 프로젝트 6명 · 팀장` · `2026.06` · `캡스톤디자인 경진대회 디지털ICT 분야 동상`

| | |
|---|---|
| ![펜로즈 디스플레이](assets/penrose-display.webp) | ![펜로즈 디스플레이 시연](assets/penrose-demo.webp) |

펜로즈 삼각형(현실에서는 만들 수 없는 "불가능한 도형") 모양의 기둥 6면에 LED 모듈 18개를 붙인 착시 디스플레이입니다.
특정 각도에서 보면 삼각형으로 보이고, 거리 센서로 관객이 다가오는 거리에 따라 영상이 바뀝니다.

| 항목 | 내용 |
|---|---|
| 기술 | ESP32, LED 모듈 18개, 거리 센서, Google Teachable Machine(딥러닝 동작 인식), 웹캠, 웹(HTML·JavaScript) |
| 본인 역할 (팀장) | **체험형 쿠키 광고 소프트웨어 전체 개발**, 작품 발표, 디스플레이 제작 공동 참여 |
| 팀원과 함께 한 것 | 디스플레이 하드웨어(기둥 설계, 철망 프레임, LED 모듈 부착·배선, ESP32 연결) |
| 결과 | 2026학년도 1학기 캡스톤디자인 경진대회(전북대, 총 96팀) 디지털ICT 분야 **동상** |

**체험형 쿠키 광고 (본인 개발)** — 이 디스플레이를 상업용 광고판으로 쓸 수 있다는 점을 보여 주려고 만든, 행인이 참여하는 광고입니다.

1. 노트북을 중심으로 웹캠, 안내 웹사이트, LED 디스플레이 3개를 연결
2. 웹사이트에 "보라색 쿠키는 몇 개일까요?" → 디스플레이에서 갈색 쿠키들 사이로 보라색 쿠키 2개가 약 10초 동안 지나감
3. 웹사이트에 "보라색 쿠키 수는 3개이다" → 행인이 맞으면 **O**, 틀리면 **X** 동작으로 답함
4. Teachable Machine으로 학습한 모델이 웹캠 영상에서 O·X 동작을 판별
5. 정답이면 디스플레이에 정답 문구와 화려한 효과, 상품으로 쿠키 증정

개발 도구: VS Code에서 AI 코딩 도우미(Gemini)와 함께 작성

---

## 그 밖의 웹서비스설계 과제·실습 (2026-2)

| 저장소 | 내용 | 언어 |
|---|---|---|
| [Assignment-1-Implementing-CRUD-and-Login](https://github.com/202117321antaehyoung/Assignment-1-Implementing-CRUD-and-Login) | 과제 1 · 스트렝스 훈련 및 식단 일지 (CRUD, 로그인) | Java |
| [practice1-202117321ath](https://github.com/202117321antaehyoung/practice1-202117321ath) | 실습 1 · Spring Boot로 CRUD 백엔드(RESTful API) | Java |
| [week09-board-202117321ath](https://github.com/202117321antaehyoung/week09-board-202117321ath) | 9주차 실습 2 · 검색·정렬·페이지네이션 게시판 개선 | HTML·JavaScript |
| [web-design-assignment2-202117321](https://github.com/202117321antaehyoung/web-design-assignment2-202117321) | 과제 2 · 신청 승인 서비스 (신청·대기 취소·승인·대기열 자동 승급·변경 이력) | JavaScript |
| [web-design-assignment3-Docker-202117321](https://github.com/202117321antaehyoung/web-design-assignment3-Docker-202117321) | 13주차 실습 3 · Nginx 기반 Docker 이미지와 컨테이너 | Docker |
