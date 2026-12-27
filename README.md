# 김종식

> **In short.** Engineer who designs satellite ground systems and in-house platforms, and builds and operates them with a team of AI agents. Below, each project is summarized as Problem, Decision, Result.

위성 지상 시스템과 사내 플랫폼을 설계하고, AI 에이전트 조직으로 개발 · 운영하는 엔지니어.

## 대표 프로젝트

회사 프로젝트는 일반화해서 적었습니다. 코드와 내부 이름은 공개하지 않습니다.

### 사내 파일 서비스: 컨테이너 하나에서 여러 개로
- **Problem** 앱 하나가 업로드 · 큐 · 정기 작업을 모두 맡아, 배포하거나 죽으면 파일 처리가 함께 멈췄다.
- **Decision** 같은 이미지를 요청 처리 · 큐 · 정기 작업으로 나누고, 정기 작업은 작업별 잠금 대신 리더 한 개만 돌게 했다.
- **Result** 주 서버와 대기 서버가 자동으로 바뀐다. 서버 사이에 상태를 공유하는 구조도 구현했다.
- 자세한 글: [배포할 때마다 멈추던 파일 서비스를 무중단으로 바꾸기](https://tech-blog-silk.vercel.app/posts/file-service-from-one-to-many/)

### 사내 업무 포털: 통합 로그인 넘겨주기
- **Problem** 포털에 로그인한 사람이 다른 사내 앱에서 다시 로그인해야 했다.
- **Decision** 쿠키 범위를 넓히지 않고, 한 번만 쓰는 코드를 서버끼리 교환하게 했다.
- **Result** 다른 앱이 포털 토큰을 함께 받지 않는다.
- 자세한 글: [포털 로그인을 다른 앱으로 넘겨주기: 쿠키 대신 일회용 코드](https://tech-blog-silk.vercel.app/posts/sso-handoff-chain/)

### DevOps: 서비스 여러 개의 비밀값과 설정
- **Problem** 서명 키를 서비스마다 다르게 교체해 로그인이 풀렸고, 되돌리는 과정에서 다른 서비스가 멈췄다.
- **Decision** 같은 키를 쓰는 서비스를 먼저 찾아 한 묶음으로 바꾸고, 값은 중앙 저장소에서 기동할 때 읽게 했다.
- **Result** 설정의 기준이 한 곳이 됐다. 포트처럼 프록시도 함께 알아야 하는 값은 따로 맞춰야 한다.
- 자세한 글: [서명 키 하나 때문에 여러 서비스의 로그인이 깨졌다](https://tech-blog-silk.vercel.app/posts/rotating-a-shared-key/)

### SAR 데이터 처리 시스템
- **Problem** 단계별로 손으로 돌리던 처리를 이어서 자동으로 돌려야 했고, 여러 서비스가 큰 파일을 함께 읽고 써야 했다.
- **Decision** 처리 순서를 그래프로 정의하고 단계 사이를 큐로 이었다. 산출물은 공유 저장소에, DB는 노드 디스크에 두었다.
- **Result** 화면 · 처리 순서 관리 · 신호 처리 · 목록 관리가 따로 배포된다. 신호 처리 알고리즘은 다른 팀이 맡았다.
- 자세한 글: [사람이 잇던 SAR 처리 단계를 Kubernetes 파이프라인으로 옮기기](https://tech-blog-silk.vercel.app/posts/sar-pipeline-on-kubernetes/)

### DEM 3D 뷰어
- **Problem** 큰 고도 자료를 데스크톱에서 열면 메모리가 넘치고, 관심 영역을 칠하면 화면이 멈췄다.
- **Decision** 필요한 타일만 메모리에 두고, 영역 안팎 판정을 CPU에서 GPU 셰이더로 옮겼다.
- **Result** 전처리는 작업 스레드로 나눠 돌고 진행 상황이 바로 보인다. 보간을 강하게 할수록 메모리와 시간이 는다.
- 자세한 글: [대용량 지형 데이터를 데스크톱 3D로 그리기: 메모리에서 GPU까지](https://tech-blog-silk.vercel.app/posts/dem-viewer-memory-to-gpu/)

### 그 밖의 위성 분야 작업
- 위성 지상 운용 시스템 아키텍처 설계
- SAR 영상 시뮬레이터 GUI와 연동 개발(계산 엔진은 다른 팀)
- 위성영상 웹 서비스 개발(프론트 · 백엔드)

## 기술

| 영역 | 사용 |
|---|---|
| 백엔드 | TypeScript, NestJS, PostgreSQL, PostGIS |
| 프론트 · 데스크톱 | Next.js, React, Three.js, Electron, Tauri |
| 운영 | Kubernetes, Docker, GitHub Actions, GitLab CI, AWS, nginx |
| AI | Claude, MCP, 에이전트 작업 흐름 |

## 일하는 방식

- **설계 문서** 코드보다 먼저 쓰고, 구현이 달라지면 다른 점과 이유를 같은 문서에 덧붙인다.
- **결정 기록(ADR)** 고른 안과 버린 안을 남긴다. 옛 기록은 고치지 않고 새 기록이 대신한다.
- **테스트** 동시성 문제는 실제 PostgreSQL에서 재현한 뒤 고친다.
- **AI 에이전트 협업** 기획 → UX·UI → 개발 → DevOps 순으로 설계 · 구현 · 검증을 나눈다. 결정과 승인은 사람이 한다. [자세한 글](https://tech-blog-silk.vercel.app/posts/ai-agents-and-context/)

## 링크

- 블로그: https://tech-blog-silk.vercel.app
- 이전 블로그: https://jamesblog95.tistory.com/
