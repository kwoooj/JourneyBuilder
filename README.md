<div align="center">

# Journey Builder

**자산과 현금 흐름으로 은퇴 준비 상태를 진단하는 AI 재무 서비스**

자산, 현금 흐름, 재무 목표를 정리해 은퇴 준비 상태를 진단하고,<br />
저축액이나 은퇴 나이를 바꿔 가며 은퇴 계획을 비교해 보는 서비스입니다.

<sub>SSAFY 15기 특화 프로젝트 · 5인 · 2026.08 ~ 09 · Infra · CI/CD</sub>

<br />

[Features](#-features) · [My Role](#-my-role) · [Deployment](#-deployment) · [Troubleshooting](#-troubleshooting) · [Tech Stack](#-tech-stack) · [Team](#-team)

</div>

<br />

## <img src="assets/icons/features.svg" width="22" height="22" align="absmiddle" alt="" /> Features

<table>
  <tr>
    <td colspan="2" valign="top">
      <img src="assets/jb-01-login-dashboard.gif" width="100%" alt="로그인 후 재무 현황 대시보드" /><br />
      <b>재무 현황 진단</b><br />
      <sub>은퇴 준비 점수, 자산 비중, 가계 재무 지표를 한 화면에</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/jb-02-dashboard-tabs.gif" width="100%" alt="자산·부채, 현금흐름, 재무 목표, 생애현금흐름 화면 전환" /><br />
      <b>현재와 미래의 재무 상태</b><br />
      <sub>자산과 부채, 현금 흐름, 재무 목표, 생애 현금 흐름</sub>
    </td>
    <td width="50%" valign="top">
      <img src="assets/jb-03-simulation-whatif.gif" width="100%" alt="저축액과 은퇴 나이를 바꿔 은퇴 시뮬레이션을 다시 계산하는 화면" /><br />
      <b>은퇴 시뮬레이션</b><br />
      <sub>조건을 바꾸면 성공 확률과 자산 전망을 기존 계획과 비교</sub>
    </td>
  </tr>
</table>

<br />

## <img src="assets/icons/role.svg" width="22" height="22" align="absmiddle" alt="" /> My Role

**서버 구성, CI/CD, 배포 안정화**를 맡았습니다.<br />
master에 머지하면 테스트를 거쳐 서버에 반영되고, 실패하면 되돌아갑니다.

| 영역 | 핵심 |
|---|---|
| **CI** | MR마다 foundation · backend · ai · front 테스트 · MR 브랜치 중복 실행 방지 |
| **자동 배포** | master 테스트 통과 시 배포 서버의 GitLab Runner가 `deploy.sh` 실행<br />배포는 한 번에 하나만 |
| **배포 안정화** | 환경 변수 사전 점검 · API 경로까지 헬스체크 · `:last-good` 자동 롤백 |
| **서버&nbsp;·&nbsp;컨테이너** | EC2에 Docker · GitLab Runner 구성, 호스트 Nginx HTTPS<br />운영용 Compose · 프론트 Dockerfile |
| **알림** | master 파이프라인 실패 시 Mattermost 알림 |

<br />

## <img src="assets/icons/deploy.svg" width="22" height="22" align="absmiddle" alt="" /> Deployment

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.png" />
  <img src="assets/architecture-light.png" width="100%" alt="배포 구조: 사용자는 HTTPS로 호스트 Nginx에 접속하고, Nginx는 / 를 web, /api 를 gateway로 보낸다. gateway 뒤에 Django backend와 FastAPI ai, Redis, PostgreSQL이 Docker Compose로 묶여 있다. GitLab에서 master에 머지하면 같은 EC2의 GitLab Runner가 deploy.sh로 compose를 올린다." />
</picture>

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/deploy-flow-dark.png" />
  <img src="assets/deploy-flow-light.png" width="100%" alt="deploy.sh 흐름: 환경 변수 점검, build와 up, 헬스체크 순으로 진행하고, 통과하면 이미지에 :last-good 태그를 붙이고, 실패하면 :last-good 이미지로 롤백한 뒤 잡을 실패로 기록한다." />
</picture>

<br />

## <img src="assets/icons/troubleshooting.svg" width="22" height="22" align="absmiddle" alt="" /> Troubleshooting

| | 문제 | 해결 | 결과 |
|---|---|---|---|
| [01](#01-배포는-성공인데-api가-전부-502) | 배포는 성공인데 API 전부 502 | Nginx가 바뀐 IP를 10초마다 재조회 | **10초 안에 자동 회복** |
| [02](#02-롤백이-있는데-이전-이미지로-돌아가지-못함) | 롤백할 이전 이미지가 지워짐 | 성공한 이미지를 태그로 보존 | 롤백 이미지 **보존** |
| [03](#03-배포했는데-화면이-그대로이거나-api가-전부-404) | 배포 후 옛 화면, API 404 | 설정 출처 통일, index.html 재검증 | **배포 즉시 새 화면** |

---

### 01. 배포는 성공인데 API가 전부 502

#### 문제 상황
첫 master 자동 배포가 끝난 뒤 화면은 뜨는데 `/api` 요청이 전부 502였습니다. 그런데 배포 잡은 성공으로 끝나 있었습니다.

#### 원인
backend 컨테이너가 배포 때 새로 만들어지면서 IP가 바뀌었는데, gateway Nginx는 기동할 때 backend 주소를 한 번만 조회하기 때문에 옛 IP로 계속 요청을 보내고 있었습니다. 배포 헬스체크는 웹 루트만 확인해서 이 상태를 성공으로 판정했습니다.

#### 해결
처음에는 배포 직후 gateway를 재시작하게 해서 급한 불을 껐습니다. 하지만 컨테이너를 수동으로 다시 올리거나 backend가 죽었다 살아나면 같은 일이 반복될 수 있어서, upstream에 `resolve`와 `resolver valid=10s`를 넣어 10초마다 주소를 다시 조회하게 바꿨습니다. 헬스체크에도 API 경로를 추가했습니다.

#### 결과
- backend IP가 바뀌어도 **10초 안에 자동 회복**
- 배포 밖에서 컨테이너가 다시 만들어져도 똑같이 회복

---

### 02. 롤백이 있는데 이전 이미지로 돌아가지 못함

#### 문제 상황
배포가 실패해서 롤백이 돌았는데, web, backend, AI, migrate 4개 서비스 모두 이전 이미지로 돌아가지 못했습니다.

#### 원인
롤백은 직전 이미지의 ID를 기억해 두었다가 되돌리는 방식이었습니다. 그런데 새 빌드가 같은 이름을 가져가면 옛 이미지는 이름 없는 이미지가 되고 성공한 배포 끝에 도는 `docker image prune`이 이를 지워 버렸습니다. 되돌아갈 이미지가 이미 없었던 겁니다.

#### 해결
배포에 성공한 이미지에는 `:last-good` 태그를 붙였습니다. 태그가 있는 이미지는 prune 대상에서 빠지기 때문에, 롤백은 이 태그로만 되돌리게 했습니다. 지워진 이미지를 가리킨 채 남은 컨테이너도 다음 배포 때 정상 이미지로 바뀌게 했습니다.

#### 결과
- 롤백할 이미지가 지워지는 **원인 제거**
- 망가진 채 남은 컨테이너도 다음 배포에서 자동 복구

---

### 03. 배포했는데 화면이 그대로이거나 API가 전부 404

#### 문제 상황
도메인에서 회원가입이 계속 실패해서 확인해 보니 모든 API가 404였습니다. API 주소를 고쳐 다시 배포해도 그대로였고 프론트를 수정해 배포해도 화면이 바뀌지 않거나 깨지는 일이 있었습니다.

#### 원인
- Vite는 API 주소를 빌드할 때 번들에 넣습니다. 이 값이 Dockerfile과 운영 Compose 두 곳에 있었는데, Compose가 서버 env 파일에 남아 있던 옛 값으로 덮어쓰고 있었습니다. 빌드 캐시까지 적중해서 이미지가 다시 만들어지지 않았는데도 배포는 성공으로 기록됐습니다.
- `index.html`에 캐시 지시가 없어 브라우저가 옛 파일을 재검증 없이 썼습니다. 옛 `index.html`이 이미 지워진 JS 파일을 요청하면서 화면이 깨졌습니다.

#### 해결
API 주소는 Dockerfile 한 곳에서만 정하도록 Compose와 env 예제에서 뺐습니다. `index.html`은 매번 재검증(`no-cache`)하게 하고 이름에 해시가 붙는 `/assets` 파일은 장기 캐시를 그대로 뒀습니다.

#### 결과
- 옛 env 파일로 캐시 없이 다시 빌드해도 **올바른 주소로 빌드**
- 배포 직후 **새 화면 바로 반영**

<br />

## <img src="assets/icons/stack.svg" width="22" height="22" align="absmiddle" alt="" /> Tech Stack

| 영역 | 기술 |
|---|---|
| Infra | ![AWS EC2](https://img.shields.io/badge/AWS%20EC2-FF9900?style=flat-square&logo=amazonec2&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white) ![GitLab CI](https://img.shields.io/badge/GitLab%20CI-FC6D26?style=flat-square&logo=gitlab&logoColor=white) ![Let's Encrypt](https://img.shields.io/badge/Let's%20Encrypt-003A70?style=flat-square&logo=letsencrypt&logoColor=white) ![Mattermost](https://img.shields.io/badge/Mattermost-0058CC?style=flat-square&logo=mattermost&logoColor=white) |
| Frontend | ![Vue.js](https://img.shields.io/badge/Vue%203-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) |
| Backend | ![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) |
| AI | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![Gemini](https://img.shields.io/badge/Gemini-4B5563?style=flat-square&logo=googlegemini&logoColor=white) |

<details>
<summary>로컬 실행</summary>
<br />

```bash
cp .env.example .env          # 필수 secret 입력
docker compose up --build -d  # PostgreSQL · Redis · backend · ai · gateway
cd front-pjt && npm install && npm run dev
```

환경 변수, RAG 운영, PB 대시보드 시연 방법은 [DEVELOPMENT.md](DEVELOPMENT.md)에 있습니다.

</details>

<br />

## <img src="assets/icons/team.svg" width="22" height="22" align="absmiddle" alt="" /> Team

| Infra · CI/CD | AI · FE | AI | 팀장 · FE · AI | BE |
| :---: | :---: | :---: | :---: | :---: |
| [**고우정**](https://github.com/kwoooj) | 김민준 | 이지석 | 강병민 | 오수만 |
| <sub>서버 구성, CI/CD, 배포 안정화</sub> | <sub>AI 상담 · 평가, 상담 화면</sub> | <sub>은퇴 시뮬레이션 엔진</sub> | <sub>웹 화면, RAG 데이터</sub> | <sub>상담 API, gateway</sub> |
