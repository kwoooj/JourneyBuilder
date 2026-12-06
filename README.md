<div align="center">

# Journey Builder

**자산·현금 흐름으로 은퇴 준비 상태를 진단하는 AI 재무 서비스**

자산 · 현금 흐름 · 재무 목표를 정리해 은퇴 준비 상태를 진단하고,<br />
저축액이나 은퇴 나이를 바꿔 가며 은퇴 계획을 비교해 보는 서비스입니다.

<sub>SSAFY 15기 특화 프로젝트 · 5인 · 2026.08 ~ 09 · Infra · CI/CD</sub>

<br />

[주요 기능](#-주요-기능) · [담당 역할](#-담당-역할) · [배포 구조](#-배포-구조) · [트러블슈팅](#-트러블슈팅) · [기술](#-기술)

</div>

## ✨ 주요 기능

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
      <sub>자산·부채, 현금 흐름, 재무 목표, 생애 현금 흐름</sub>
    </td>
    <td width="50%" valign="top">
      <img src="assets/jb-03-simulation-whatif.gif" width="100%" alt="저축액과 은퇴 나이를 바꿔 은퇴 시뮬레이션을 다시 계산하는 화면" /><br />
      <b>은퇴 시뮬레이션</b><br />
      <sub>조건을 바꾸면 성공 확률과 자산 전망을 기존 계획과 비교</sub>
    </td>
  </tr>
</table>

## 🙋 담당 역할

**서버 구성, CI/CD, 배포 안정화**를 맡았습니다. master에 머지하면 테스트를 거쳐 서버에 반영되고, 실패하면 직전 상태로 돌아갑니다.

| 영역 | 핵심 |
|---|---|
| **CI** | MR마다 foundation · backend · ai · front 테스트 · MR 브랜치 중복 실행 방지 |
| **자동 배포** | master 테스트 통과 시 배포 서버의 GitLab Runner가 `deploy.sh` 실행 · 배포는 한 번에 하나만 |
| **배포 안정화** | 환경 변수 사전 점검 · API 경로까지 헬스체크 · `:last-good` 자동 롤백 |
| **서버 · 컨테이너** | EC2에 Docker · GitLab Runner 구성 · 호스트 Nginx HTTPS · 운영용 Compose · 프론트 Dockerfile |
| **알림** | master 파이프라인 실패 시 Mattermost 알림 |

## 🚀 배포 구조

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.png" />
  <img src="assets/architecture-light.png" width="100%" alt="배포 구조: 사용자는 HTTPS로 호스트 Nginx에 접속하고, Nginx는 / 를 web, /api 를 gateway로 보낸다. gateway 뒤에 Django backend와 FastAPI ai, Redis, PostgreSQL이 Docker Compose로 묶여 있다. GitLab에서 master에 머지하면 같은 EC2의 GitLab Runner가 deploy.sh로 compose를 올린다." />
</picture>

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/deploy-flow-dark.png" />
  <img src="assets/deploy-flow-light.png" width="100%" alt="deploy.sh 흐름: 환경 변수 점검, build와 up, 헬스체크 순으로 진행하고, 통과하면 이미지에 :last-good 태그를 붙이고, 실패하면 :last-good 이미지로 롤백한 뒤 잡을 실패로 기록한다." />
</picture>

## 🔧 트러블슈팅

| | 문제 | 원인 | 해결 | 결과 |
|---|---|---|---|---|
| [01](#01-배포는-성공인데-api가-전부-502) | 배포 성공인데 API 전부 502 | Nginx가 backend의 옛 IP를 계속 사용 | 10초마다 DNS 재조회 | **10초 안에 자동 회복** |
| [02](#02-롤백이-있는데-이전-이미지로-돌아가지-못함) | 롤백이 복원에 실패 | 이미지 정리가 되돌아갈 이미지를 삭제 | `:last-good` 태그로 보존 | **삭제 원인 제거** |
| [03](#03-필수-환경-변수가-추가되자-배포가-멈춤) | 환경 변수 추가 뒤 배포 중단 | 서버 env 파일은 코드와 함께 안 바뀜 | 빠진 이름을 모두 출력 | **로그 한 번에 전부 확인** |

### 01. 배포는 성공인데 API가 전부 502

**문제** &nbsp; 첫 자동 배포 뒤 화면은 뜨는데 `/api`가 모두 502였고, 배포는 성공으로 끝났습니다.

**원인** &nbsp; gateway Nginx는 기동할 때 한 번만 backend 주소를 조회합니다. 배포로 backend가 새로 만들어져 IP가 바뀌었는데 옛 IP를 계속 썼고, 헬스체크는 웹 루트만 봤습니다.

**해결** &nbsp; 헬스체크에 API 경로를 넣고, upstream에 `resolve`와 `resolver valid=10s`를 넣어 10초마다 다시 조회하게 했습니다.

**결과** &nbsp; backend IP가 바뀌어도 **10초 안에 자동 회복**합니다. 배포 밖에서 컨테이너가 다시 만들어져도 마찬가지입니다.

### 02. 롤백이 있는데 이전 이미지로 돌아가지 못함

**문제** &nbsp; 배포가 실패해 롤백이 돌았지만 4개 서비스 모두 이전 이미지로 돌아가지 못했습니다.

**원인** &nbsp; 새 빌드가 이름을 가져가면 옛 이미지는 태그 없는 이미지가 되고, 성공한 배포 끝의 `docker image prune`이 이를 지웠습니다.

**해결** &nbsp; 성공한 이미지에 `:last-good` 태그를 붙여 정리 대상에서 빼고, 실패하면 이 태그로 되돌린 뒤 잡을 실패로 남깁니다.

**결과** &nbsp; 되돌아갈 이미지가 지워지는 **원인을 없앴습니다**.

### 03. 필수 환경 변수가 추가되자 배포가 멈춤

**문제** &nbsp; 팀원 MR이 Compose에 필수 환경 변수를 추가한 뒤 다음 배포가 사전 점검에서 멈췄습니다.

**원인** &nbsp; 서버 env 파일은 코드와 함께 바뀌지 않습니다. Compose 오류는 처음 걸린 변수 하나만 알려 줬습니다.

**해결** &nbsp; Compose의 필수 변수 목록을 서버 env와 대조해 비어 있는 이름을 모두 출력합니다. 값은 출력하지 않습니다.

**결과** &nbsp; 빠진 변수를 **로그 한 번에 모두 확인**하고, 빌드 전에 멈춥니다.

<details>
<summary><b>그 밖의 개선</b></summary>
<br />

| 문제 | 원인 | 해결 |
|---|---|---|
| AI 컨테이너가 이틀간 재시작했는데 배포는 성공 | 헬스체크가 AI 기동을 기다리지 않음 | AI도 같은 대기 시간 안에서 배포 판정에 포함 |
| 배포는 성공인데 모든 API가 404 | 프론트 API 주소가 세 곳에 있어 옛 값이 덮어씀 | 빌드 인자를 Dockerfile 한 곳에서만 지정 |
| 배포 후 화면이 바뀌지 않거나 깨짐 | 브라우저가 옛 `index.html`을 재검증 없이 사용 | `index.html`은 매번 재검증, `/assets`는 장기 캐시 |

</details>

## 🧰 기술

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
