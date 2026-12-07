# Claude API 릴리즈 노트

> 마지막 업데이트: 2026-12-07  
> 소스: https://platform.claude.com/docs/en/release-notes/overview

---

## 2026년 12월

### 2026-12-04
- **Inference hooks 파일 검사 베타** (Claude Enterprise) — 멤버가 claude.ai에 업로드하는 파일을 AI 보안 서버에서 허용·거부 가능.

### 2026-12-03
- **Terraform 프로바이더 베타** — 조직 리소스(워크스페이스·서비스 계정·WIF 이슈어·규칙) 및 Claude Managed Agents 리소스(에이전트·환경·볼트·스킬)를 코드로 관리 가능. 소스 주소: `anthropics/anthropic`.

### 2026-12-01
- **Claude Managed Agents on Amazon Bedrock 베타** — AWS가 운영·과금하고 IAM으로 접근 제어.

### Claude Code CLI (2026-12-07 싱크 기준 최신 버전)

> 소스: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md

| 버전 | 주요 변경 |
|------|---------|
| **v2.1.337** | mod 창 `overflowY="scroll"` 지원; `/plugin install <git address>` 터미널에서 직접 설치; 버튼에 `Box`·`Image` 픽처 카드 추가; MCP 서버 세부 정보에 `built_in` 필드 추가; 스킬 "백그라운드 실행" 옵션(Desktop·Cloud·Remote Control); `--trace off` 기본값 Playwright 개선; 프라이빗 아티팩트 오인 수정; git 브랜치 컴팩션 후 소실 수정; 멀티라인 커맨드 붙여넣기 여백 수정; `/loop` 포크 세션 이중 실행 수정; 60+ 버그 수정 (VSCode·Remote Control·Cloud sessions·플러그인·예약 작업·Windows 등) |
| **v2.1.336** | Enterprise Admin Console 조직용 훅·상태줄 설정 추가; Bedrock·Foundry 등 베이스 URL 추가; IdP 로그인(Bedrock 프록시, `/login`); `/status`에 Admin Console 조직 행 추가; Remote Control 팀원 권한 프롬프트 응답 지원; `/help` 명령 목록 검색 추가; Claude Desktop 터미널 클릭 가능 파일명 (macOS·Linux) 추가; mod `$.process.open` 장수 자식 프로세스 지원; 대용량 편집 diff 프리즈 수정; 워크트리 종료 행업 수정; HTTP MCP 서버 최대 25초 지연 수정; 60+ 버그 수정 (VSCode·Remote Control·Cloud sessions·플러그인·예약 작업 등) |

---

## 2026년 11월

### 2026-11-30
- **Claude Sonnet 4.5 은퇴** — `claude-sonnet-4-5-20250929`·`claude-sonnet-4-5` 요청 오류 반환. Claude Sonnet 5.5로 마이그레이션 필요.
- **Claude Opus 4.8 Fast Mode 제거** — `speed: "fast"` 요청 오류 반환. Opus 4.8 표준 속도는 계속 사용 가능. Fast Mode 유지 시 `claude-opus-5-5` + `speed: "fast"` 로 마이그레이션. Claude Managed Agents 에이전트 설정 업데이트 필요.
- **Enterprise Analytics API** — `GET /v1/organizations/analytics/projects` 추가 (신규 프로젝트 경험 일일 사용량 보고, 베타).
- **Compliance API** — 신규 프로젝트 경험 커버리지 추가 (베타). 원격 세션 목록에 `project_ids[]` 필터 추가.

### 2026-11-23
- **Claude Enterprise Analytics API 버그 수정 2건**:
  - `List User Activity` 엔드포인트 웹 검색 집계 오류 수정 — `web_search_count`가 일부 검색 툴 누락. 수정 후 증가 가능. 2026-11-17(UTC) 이후 데이터에만 소급 적용.
  - `Get Connector Usage` 엔드포인트 집계 오류 수정 — 세션 집계 변경 이후 `individual_auth_distinct_user_count` 및 `managed_auth_distinct_user_count`에서 커넥터 사용자 누락. 2026-11-19(UTC) 이후 데이터에만 소급 적용.
- **예고 (2026-11-24 적용 예정)** — `Get Chat Project Usage` 엔드포인트 프로젝트 활동 집계 오류 수정 예정. Cowork 클라우드 세션 이동 이후 메시지 누락 문제. 적용 후 `message_count`·`distinct_conversation_count`·`distinct_user_count` 증가 가능.
- **Claude Opus 4.5 Deprecated** — 2027-01-22 은퇴 예정. Claude Opus 5.5 마이그레이션 권장.
- **Enterprise Frontier Safeguards (EFS) 베타 출시** — Zero Data Retention 대상 조직용. 암호화된 Sealed Safety Data를 고객 클라우드 버킷에 저장.
- **조직 웹훅 신규 이벤트** — `external_storage.failed` / `external_storage.recovered` (고객 관리 외부 스토리지 장애/복구). 조직 웹훅 베타에 추가.

### 2026-11-20
- **Claude Enterprise Analytics API 세션 집계 규칙 변경** (Chat and Cowork unified) — 세션 시작 조건 변경:
  - **신규 규칙**: UTC 일(日) 기준 Claude가 처음으로 Bash 명령 실행·파일 생성·파일 편집 시 세션 시작, 해당 UTC 일 종료 시 종료
  - **기존 규칙**: 채팅이 Cowork 클라우드 세션으로 이동 시 세션 집계
  - 단계적 롤아웃 중 — 채팅별 적용 시점 상이. `List User Activity`의 `chat_cowork_unified_metrics` 세션·메시지·도구·커넥터·아티팩트 집계값 모두 변동 가능.

### 2026-11-17
- **연결 결제(Linked billing) 베타 출시** (`user-profiles-billing-2026-10-01` 베타 헤더) — 고객이 본인의 Claude 조직을 통해 앱 내 Claude 사용량을 직접 결제 가능. 각 `/v1/messages` 또는 `/v1/chat/completions` 요청에 `billing_policy` 설정으로 결제 주체 선택. Claude Console에서 고객이 지출 한도 설정·앱 연결 해제 가능. Anthropic에 직접 API 사용료를 지불하는 조직 고객에 한해 작동.

### 2026-11-16
- **텍스트 워터마크 확장** — Claude Opus 4.6, Opus 4.5, Sonnet 4.5, Haiku 4.5 생성 텍스트에 Anthropic 텍스트 워터마크 적용 (지원 플랫폼 한정). `temperature`·`top_p`·`top_k`를 기본값 외로 설정 시 워터마크 미적용 가능.
- **조직 웹훅 신규 이벤트 2종 추가** — `external_key.failed` (고객 관리 암호화 키 서비스가 반복 거부 시), `external_key.recovered` (키 정상 복구 시). 조직 웹훅 베타에 추가.

### 2026-11-12
- **자체 호스팅 Claude Managed Agents 출시** — Managed Agents 서비스 전체를 자체 인프라에서 실행 가능. 에이전트·세션·세션 이력 직접 저장. 서버는 선택한 프로바이더(기본: Anthropic)에 모델 요청 전송. 접근 요청: Anthropic 계정팀 문의.

### 2026-11-09
- **Claude Fable 5.2** (`claude-fable-5-2`) 출시 — 새 기본 Fable 모델. 1M 컨텍스트, 128k 출력. $8/$40/MTok (Fable 5.1 대비 20% 저렴). 캐시 읽기 $0.20/MTok. Fast Mode $16/$80/MTok. 초기 테스트에서 Fable 5.1 대비 약 55% 감소한 블록률. 항상 켜지는 Adaptive Thinking.
- **Claude Mythos 5.2** (`claude-mythos-5-2`) 출시 — Fable 5.2와 동일 사양·가격. Anthropic 인증 조직(사이버 검증 프로그램 등) 대상 제한 제공. 배치 처리 $4/$20/MTok.

### Claude Code CLI (2026-11-30 싱크 기준 최신 버전)

> 소스: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md

| 버전 | 주요 변경 |
|------|---------|
| **v2.1.332** | MCP 서버 스킬 베타 추가 (`server:skill` 형태로 `/` 메뉴 노출); `PreSkillShellCommand` 훅 이벤트 추가 (스킬·명령 인라인 쉘 차단); `awsCredentialExport` 10분 타임아웃 추가; `sonnet` 별칭 Google Cloud Agent Platform·Foundry → Sonnet 5.5, Foundry `opus` → Opus 5.5 (Bedrock `sonnet`은 Sonnet 4.5 유지); `sonnet` Bedrock Mantle 별칭 Haiku 4.5 오인 수정 → 이제 Sonnet 5; Fable 5.1 프롬프트 캐싱 수정; Grep `-o` 멀티라인 행 번호 오류·`-A`/`-B` 무시 수정; 다수 플랫폼별(Bedrock·Foundry·Agent Platform) 모델 별칭·스텝다운 수정; 90+ 버그 수정 (MCP·Code Mode·Cloud sessions·VSCode·Remote Control 등) |
| **v2.1.331** | Amazon Bedrock·Google Cloud Agent Platform·Microsoft Foundry·Claude Platform on AWS에서 Code Mode 터미널 지원 추가; Claude apps 게이트웨이 `oidc.groups_jsonpath` 추가 (JSONPath 그룹 읽기); `claude doctor` API 연결 섹션 추가; `CLAUDE_CODE_DISABLE_RESPONSE_COMPRESSION` 환경변수 추가; tap-mode 음성 받아쓰기 중지 알림 추가; PushNotification 헤드리스 세션 판단 오류 수정; `/install-github-app` 단계 건너뜀 수정; `/compact` 자동 압축 XML 태그 포함 요약 손실 수정; Code Mode 대용량 스크립트 출력 중간 소실 수정; Code Mode `--bare` 모드 사용 가능 명령 미고지 수정; MCP 툴 호출 최대 30분 대기 수정; 다수 버그 수정 |
| **v2.1.330** | 엔터프라이즈 Admin Console 조직 로그인 지원; **easel 내장 모드 추가** (차트 자동 생성 — Pro/Max/Team/Enterprise, macOS·Linux); `CLAUDE_CODE_FULL_SIGN_IN_LINK=1` 추가; 셀프 호스팅 러너 `--start-dir`/`SELF_HOSTED_RUNNER_START_DIR` 추가; `/loop`·예약 작업 최대 **7일→30일** 연장; `rm` 루트·홈·최상위 폴더 승인 요청 강화; `deniedMcpServers` 이름 항목이 동일 URL의 다른 커넥터에 영향 안 주도록 변경; Code Mode 대규모 버그 수정 (이미지·PDF 인식, 메모리 등); 2.1.329의 `max_tokens` 초과 자동 재시도 복원; [VSCode] `/fork`·`/workflows` 추가, 새 설정 3종(`escapeStopsClaude`·`pinPrompt`·`contextUsageThreshold`); 다수 셀프 호스팅 러너·MCP·Code Mode 버그 수정 |
| **v2.1.329** | 신뢰 대화상자 훅 선언 위치 경고 추가; `/tasks`에 예약 작업·`/loop` 웨이크업·목표·포크 표시 추가; `/mcp` 서버 페이지에 "Server message" 행 추가; `/status`에 "Marketplace auto-update" 행 추가; OTel 활성 상태에서 Code Mode 켜기 지원; `~/.claude.json` 기본값 초기화 버그 수정; macOS 반복 로그아웃 수정; Code Mode 메모리 누수·완료 편집 숨김 수정; `/code-review <pr number>` 잘못된 브랜치 리뷰 수정; MCP `application/octet-stream` PDF·이미지 저장 오류 수정; 다수 버그 수정 |
| **v2.1.325** | zstd 압축 응답 디코딩 보안 수정; Code Mode 관련 버그 수정 (워크트리 경로 처리·`~` 경로 프로젝트 외부 쓰기 등); 샌드박스 보안 강화 (`.claude` 설정 파일 보호·워크트리 공유 git 폴더 보호); 아티팩트 외부 공개 여부 자동 모드 판단 수정; 다수 권한 규칙 버그 수정 (복합 Bash 명령 허용 갭·특정 Bash deny 규칙 미적용·`rm` 폴더 판단 오류); MCP 연결·OTel·예약 작업·자격증명 격리 다수 수정; [VSCode] 모델 선택 체크·노력 선택기·로그인 화면 개선; [Claude Tag] 아티팩트 링크 카드 수정 |
| **v2.1.323** | **Code Mode 추가** (실험적 옵트인 — Claude가 JavaScript로 도구 호출을 작성; https://code.claude.com/docs/en/code-mode 참고); 플러그인 `plugin.json`에 `engines["claude-code"]` 추가 (버전 범위 외 플러그인 설치·로드 차단); `claude plugin validate`에 TypeScript 훅 모듈 타입 체크 추가; Artifact 툴 `.docx` 에셋 업로드 지원; `CLAUDE_CODE_DISABLE_AGENT_PROGRESS_SUMMARIES` 환경변수 추가 (서브에이전트 진행 요약·요청 비활성화); 다수 보안·버그 수정 (컨텍스트 버그·MCP 인증·권한 프롬프트·플러그인 등); [VSCode] 프롬프트 제안 추가 (Tab 수락); [VSCode] Console 로그인 (API 키 없는 방식) |
| **v2.1.319** | Auto mode 서버 측 검사 동작 변경 (텔레메트리·피처플래그 비활성 환경에서 허용/거부, 기존 내장 분류기 폴백 없음; `CLAUDE_CODE_AUTO_MODE_SERVER=0`으로 유지 가능); MCP 태스크 터미널 지원 추가 (태스크 MCP 툴 호출 즉시 배경 이동 후 완료 시 결과 전달; `CLAUDE_CODE_DISABLE_MCP_TASK_BACKGROUND=1`로 비활성화); `permissions.denyInsteadOfPrompting` 설정 추가 (권한 프롬프트 대기 대신 거부 후 턴 계속); `/claude-api latency-optimize` 추가 (Claude API 코드 지연 원인 분석 및 빠른 설정 테스트); `CLAUDE_CODE_DISABLE_FEATURE_FLAGS` 환경변수 추가 (텔레메트리 유지하며 피처플래그 페칭 중단); `/usage`에 오늘·이번 주·이번 달 지출 추가 (Claude apps 게이트웨이 무한도 개발자); 게이트웨이 `admin.pooled_conflict_rule`·`admin.pooled_priority_order` 추가; `login_notice` 게이트웨이 설정 추가; 70+ 버그 수정 (MCP 구버전 핸드셰이크 연결 실패·자동 허용 훅 세션 이동 후 소실·`HEAD` 이름 파일로 diff 로드 실패·자동완성 디스플레이 등) |
| **v2.1.318** | `assume_role` on `mantle` 게이트웨이 업스트림 추가 (다른 AWS 계정 역할 및 개발자별 비용 귀속); mod `$.model.fork`에 `effort` 옵션 추가; claude.ai 로그인 만료 10일 전 `claude -p` stderr 경고·`loginExpiresAt` 필드 추가; 네트워크 홈 디렉토리 `~/.claude.json`·설정·로그인 저장 안정성 대폭 개선; `--continue` 잘못된 툴 호출 재시도 후 이전 대화 소실 회귀 수정 (2.1.314); macOS 다수 Bash 명령 세션 메모리 증가·멈춤 수정; Node 추가 CA 번들 불량 시 연결 전체 실패 수정; MCP 도구 로드 전 호출 시 입력 스키마 반환 개선; 50+ 버그 수정 (클라우드 세션·워크플로우 재개·게이트웨이 등) |
| **v2.1.317** | 클라우드 예약 작업 불필요한 커넥터 포함 경고 추가 (`/schedule`); 웹/셸 툴 호출이 계정 이메일 전송 시 확인 요청 추가; `onFailure: "block"` Agent SDK 훅 콜백 옵션 추가; Claude apps 게이트웨이 `GET /v1/organizations/analytics/cost` 비용 보고서 API 추가; `CLAUDE_CODE_DISABLE_NESTED_SESSION_ID` 추가 (셀프 호스팅 러너 내 `claude -p`가 부모 세션 ID 사용); LLM 게이트웨이 403·422 응답으로 auto mode 매 턴 실패 수정; 프로젝트 `effortLevel` 설정 미적용 수정; 40+ 버그 수정 (MCP·예약 작업·세션·OTel 등) |

---

## 2026년 10월

### 2026-10-22
- **Claude Models on Google Cloud (Anthropic managed)** 출시 — Anthropic이 운영하는 Claude API를 Google Cloud 프로젝트를 통해 접근 가능. Google Cloud IAM으로 접근 제어, Google Cloud Marketplace로 청구. Claude Opus 5.5에서 Fast Mode 지원.

### 2026-10-21
- **API 버전 2026-10-21** 출시 — [마이그레이션 가이드](https://platform.claude.com/docs/en/release-notes/api-version-2026-10-21) 참고.
- **클라이언트 SDK 및 ant CLI 주요 버전 업데이트** (기본 API 버전 2026-10-21):
  - Python SDK 2.0.0, TypeScript SDK 1.0.0, C# SDK 13.0.0
  - Go SDK 2.0.0, Java SDK 3.0.0, PHP SDK 1.0.0, Ruby SDK 2.0.0
  - ant CLI 2.0.0
  - ⚠️ API 버전과 무관한 브레이킹 체인지 포함 + 라이선스 MIT → Apache 2.0 변경
- **User Profiles에 `enforcement_status`·`enforcement_actions` 필드 추가** — 최종 고객 제한·차단 여부 확인 가능. `enforcement_status[]` 필터로 제한·차단 프로필 목록 조회 지원.

### 2026-10-20
- **Claude Tag API** Enterprise 베타 공개 (`experimental-claude-tag-2026-10-21` 헤더) — Slack 채널·워크스페이스 설정 조회·변경, Access 번들 연결. Admin API 키 + `read:claude_tag`/`write:claude_tag` 스코프 필요.
- **Inference hooks** Enterprise 정식 출시 (베타 종료).
- **User Profiles** 출시 — 각 API 요청에 최종 고객 지정 가능. 안전 조치를 전체 조직 대신 개별 최종 고객에게 적용.
- **Organization Webhooks** Admin API 베타 (`webhooks-2026-10-07` 헤더) — 사용자 프로필 제한·해제 이벤트 수신. 접근 요청: Anthropic 계정팀.
- **Web Fetch 조직 수준 비활성화** — Claude Console 설정에서 조직 전체 web fetch 비활성화 가능. 비활성화 시 Messages API 요청에서 400 오류, Managed Agents에서는 에러 결과 반환.

### Claude Code CLI (2026-11-02 싱크 기준 최신 버전)

> 소스: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md

| 버전 | 주요 변경 |
|------|---------|
| **v2.1.316** | `CLAUDE_CODE_DISABLE_ULTRATHINK` 추가(ultrathink 키워드 비활성화); Claude apps 게이트웨이 풀드 그룹 예산(`pooled_budget`) 추가; `CLAUDE_CODE_SUBAGENT_EFFORT` 추가(서브에이전트 기본 노력 레벨 설정); `managed.policy_mode: layered` 추가(여러 정책 병합 적용); **Opus 4.8 Fast Mode 2026-10-30 deprecated — 2026-11-30 제거 예정, Opus 5.5로 마이그레이션 권장**; 셸 명령 Claude Code 종료 시 남아있던 버그 수정; SHELLOPTS 내보내기 시 bash 스크립트 첫 명령 후 중단 수정; [VSCode] Claude apps 게이트웨이 채팅 패널 로그인 추가; [Cloud sessions] MCP 서버 폼 카드 추가; [Code Review] 심각도별 분석 카드 추가; 다수 버그 수정 |
| **v2.1.314** | `permissions.blockWritesOutsideWorkingDirectories` 추가(작업 디렉토리 외 쓰기 차단); Claude apps 게이트웨이 업스트림에 `groups` 목록 추가(IdP 그룹 기반 접근 제어); Bedrock 업스트림 `guardrail_trace` 추가; VS Code·Claude Desktop Code 탭 아이들 컴팩션 추가; 노력 레벨 캡 초과 시 "Invalid effort level" 수정; `claude -p` 시작 실패 시 exit code 0 대신 1 반환 수정; 반복 거부 게이트웨이에서 tool search 없이 재전송 수정; MCP 로그아웃 성공 허위 보고 수정; 다수 버그 수정 |
| **v2.1.312** | Claude apps 게이트웨이 `oidc.user_id_claim` 추가(sub 외 클레임으로 사용자 식별); 전체화면 클릭 전송 추가(대기 메시지 힌트 클릭 즉시 전송); VS Code 확장에서 로그인 후 관리형 설정 미적용 수정; 매우 큰 CLAUDE.md 일부만 읽고 덮어쓰던 버그 수정; PDF Read 툴 간헐적 실패 수정; 다수 버그 수정 |
| **v2.1.310** | Monitor 툴 추가 (Bedrock·Vertex·Foundry 및 텔레메트리 비활성 세션 지원); 일부 게이트웨이에서 `effort-2025-11-24` 베타 값 거부 시 재시도; 배경 정리가 붙여넣기 이미지 등 최근 파일 삭제하던 버그 수정; Prompt too long 오류 후 컴팩션이 너무 많이 남기던 수정; [VSCode] 플랜 리뷰 카드 Enter 키 동작 수정; [Cloud sessions] Enterprise 커스텀 역할에 클라우드 세션·Remote Control 권한 추가; 다수 버그 수정 |
| **v2.1.309** | 샌드박스 Bash 명령이 샌드박스 밖 쉘 스타트업 파일 실행하던 수정; macOS 샌드박스 `denyWrite` glob 심링크 경로 미적용 수정; 워크트리 격리 zsh 산술 명령 차단 수정; `sed -i` 표준 Bash 프롬프트 처리 변경; 다수 보안·버그 수정 |
| **v2.1.308** | 버그 수정 및 안정성 개선 |
| **v2.1.307** | `/claude-api api-version` 추가 (API 버전 2026-10-21로 이전); `claude_code.safety_event` OTel 이벤트 추가; `CLAUDE_CODE_DISABLE_1M_CONTEXT` + 모델 별칭 오류 수정; HTTP MCP 툴 호출 연결 끊김 시 중복 전송 수정; `/permissions` > 최근 거부 목록 수정; 다수 버그 수정 |
| **v2.1.306** | 클라우드 세션에서 `claude -p` "Not logged in" 오류 수정; MCP 툴 다수 시 "prompt is too long" 오류 수정 |
| **v2.1.305** | `sandbox.allowNestedUserNamespaces` 설정 추가 (Chromium·rootless podman 지원); `CLAUDE_CODE_RETRY_WATCHDOG_USAGE_LIMIT_RECHECK_MS` 추가; Vertex·Bedrock에서 ToolSearch 거부 시 모든 요청 실패하던 수정 (2.1.304 회귀); 디스크 꽉 참 ENOSPC 오류 메시지 개선; 다수 버그 수정 |
| **v2.1.303** | 버그 수정 및 안정성 개선 |
| **v2.1.302** | `CLAUDE_CODE_AUTO_MODE_MODEL` 환경변수(클라이언트 측 Auto Mode 분류기 모델 선택); `/config`에 `Idle compaction` 행 추가(아이들 컴팩션 on/off 설정); 독립형 Claude Design(claude.ai/design) 2026-12-14 종료 예정 공지; 다수 버그 수정 (Prompt too long 오류·Vertex/Bedrock 세션 전환·Read 툴 대형 이미지 메모리·/autocompact 및 /effort 모델 저장·캐시 미스·플러그인 및 마켓플레이스 버그 등); [Cloud sessions] 루틴 마지막 실행 실패 사유 배너; [Claude Tag] 다수 수정 및 개선 (HEIC/SVG/TIFF/BMP 이미지 지원 등) |
| **v2.1.301** | `CLAUDE_CODE_RETRY_WATCHDOG_MAX_USAGE_LIMIT_WAIT_MS` 환경변수; `claude-api` 스킬에 OpenTelemetry 추적 가이드 추가; vim 모드 `%` 매칭 괄호 점프 지원; mod `Input`에 `rows` 다중행 텍스트 필드 추가; OTel `tool_decision` 이벤트에 `classifier_verdict`·`permission_mode`·`classifier_category` 속성 추가; 다수 버그 수정 (워크트리 종료·fable 별칭 폴백·디스크 꽉 참 오류·빔 모드 등); [VSCode] LaTeX 수학 렌더링 추가; [VSCode] Pro·Max 플랜 "사용량 더 받기" 링크 추가 |
| **v2.1.300** | mod 프롬프트 데코레이션에 `virtualText` 추가(프롬프트 박스 내 입력·제출 안 되는 텍스트); OTel `api_request` 이벤트에 `cache_creation_5m_tokens`·`cache_creation_1h_tokens` 분리; mod에 `$.ui.view({ agentId })` 추가(에이전트 트랜스크립트 뷰 전환); `/advisor` Claude Platform on AWS 지원; OTel GenAI 시맨틱 컨벤션 속성 추가(`gen_ai.provider.name` 등); workflow agent `agent.spawn` 훅에서 `prompt`·`model` 재작성 지원; `prompt.change` mod 훅 추가(히스토리 복원·클리어 등 프롬프트 텍스트 변경 시 이벤트); 다수 버그 수정 및 개선 |
| **v2.1.296** | `code` 키 Claude apps 게이트웨이 `managed.policies[]` 추가(Claude Desktop Code 탭 적용); `autoCompactWindow` 서브에이전트 프론트매터 추가; `CLAUDE_CODE_WORKFLOW_SUBAGENT_MODEL` 환경변수; `allow_large` Read 툴 옵션; Sonnet 5.5 캐시 읽기 가격 $0.20 → **$0.10/MTok** 수정; 내장 dataviz 스킬 업데이트; MCP 툴 설명 기본 한도 2,048 → **4,096자** 확대; 다수 보안·버그 수정 (관리형 설정 훅 거부·PostToolUse 훅·헤드리스 세션·자체 호스팅 러너·Bash 권한 등) |
| **v2.1.295** | `onFailure: "block"` 훅 옵션(훅 실패 시 액션 차단); Program Status Protocol (OSC 7501) 지원; `timeouts.upstream_ttfb_ms` 게이트웨이 업스트림; `models` 목록 게이트웨이 업스트림 필터; `$.ui.notify` mod API; 다수 보안·버그 수정 (MCP 재연결·캐시 미스·vim 모드·터미널 프리즈·클라우드 세션·Claude Tag 등) |
| **v2.1.294** | `prompt`·`agent` 훅 인스트럭션 형식 보안 수정 (차단 대상 허용 버그 수정) |
| **v2.1.293** | **Claude Haiku 5.5** (`claude-haiku-5-5`) 추가 — 새 기본 Haiku 모델, 1M 컨텍스트, $0.10/$0.50/MTok (100K+ 프롬프트 $0.50/$2.50); `agentType` subagentStatusLine 페이로드; `isDeferred` `$.tool.register` mod 옵션; 컨텍스트 컴팩션 후 완료 작업 재실행 버그 수정 |
| **v2.1.292** | `--marketplace <source>` `claude plugin install` 플래그; Agent 툴 `effort` 파라미터; `CLAUDE_CODE_OVERLOADED_RETRY_BASE_DELAY_MS` 환경변수; `prompt.autocomplete` mod 이벤트(자동완성 목록 커스터마이징) |
| **v2.1.291** | 2.1.290·2.1.288 회귀 수정 (클라우드 세션 권한 프롬프트 응답 유실·세션 종료 시 메시지 소실) |
| **v2.1.290** | `serverToolUses` `turn.step` 훅 결과 추가(어드바이저 API 툴 호출 정보); `agentId` `tool.check` 이벤트; `ceiling` `tool.check` 훅 필드(조직 요구 승인 레벨); `ThemeKey`·`Color` 플러그인 훅 타입 추가 |
| **v2.1.289** | 플러그인 훅 `agent.spawn` 추가(팀원 스폰, 플러그인 훅 이벤트에 단일 에이전트 ID); `$.agent.list()`에 idle·waiting 상태 추가; 중첩 복합 쉘 명령 deny/ask 규칙 수정; 짧은 코드 블록 `<script>` 태그로 터미널 프리즈 수정; 심링크 통한 `Read` deny 규칙 적용 수정; 다수 플러그인·MCP·세션 버그 수정 |
| **v2.1.288** | `$.ui.selection()` 추가(mod에서 마지막 선택 텍스트 반환); 내장 `gh api` 추가(GitHub CLI 없는 클라우드 세션용); Ctrl+C 복구 — 빈 프롬프트에서 ↑ 누르면 초안 복원(붙여넣기·이미지 포함); MCP 서버 OAuth 스코프 추가 요청 시 재인증 프롬프트; `/code-review`에 `--max-findings <n>|all` 옵션 추가; agents 뷰 Ctrl+F 세션 검색·Alt+↑/↓ 그룹 간 이동; 다수 버그 수정(컴팩션·재개·Bedrock·Mantle·Cowork·플러그인) |
| **v2.1.287** | **Claude Mods** 추가 — 플러그인이 더 깊은 동작을 수정 가능; **"You should know"** 내장 mod — 사이드 에이전트가 놓칠 수 있는 사항 플래그(`/plugin enable cc-plugin-you-should-know@builtin`); agents 뷰 `n:<text>` 필터; MCP 서버 URL 프롬프트(2025-11-25 프로토콜) 지원; 다수 버그 수정(Fast mode 원격 세션, Remote Control 재연결, Bedrock Guardrails, 훅 asyncRewake 반복 수정 등) |
| **v2.1.286** | 권한 프롬프트 스택 "2 of 5" 카운트 표시; [VSCode] 북마크(Claude 응답 저장·Bookmarks 패널) 추가; 다수 버그 수정(MCP 커넥터 타임아웃·동시 gcpAuth 재인증·세션 이력 손실·Remote Control 큐·플러그인 누락·서브에이전트 hand-back 이름 표시·Workflow 재시작·클라우드 세션·Claude Tag 등) |
| **v2.1.285** | `CLAUDE_CODE_DISABLE_WEB_FETCH` 환경변수; `claude --desktop` (Claude Desktop 앱 열기, `--continue`/`--resume` 지원); `claude plugin configure <plugin>`; `allowedProviders` 관리형 설정(허용 API 프로바이더 제한); 다수 버그 수정(SDK fork 서브에이전트·플러그인 SSH·클라우드 세션·파일 첨부·MCP·vim 모드 등) |
| **v2.1.284** | **Claude Sonnet 5.5** (`claude-sonnet-5-5`) Anthropic API 기본 Sonnet 모델 지정 — 1M 컨텍스트, $2/$10/MTok, 캐시 읽기 $0.20/MTok; Auto mode 작업 디렉토리 외 읽기 "Yes, but ask again" 옵션 추가; `/mcp reconnect all` 추가; 다수 버그 수정(손상된 스트림 JSON 오류 표시·오버로드 재시도·컴팩션 후 prompt too long·세션 모델 사용불가 메시지·MCP 도구 10초 대기 등) |

---

## 2026년 9월

### 2026-09-30
- **Claude Sonnet 4.5 (`claude-sonnet-4-5-20250929`) 은퇴 예고** — 2026-11-30 지원 종료 예정. Claude Sonnet 5.5로 마이그레이션 권장. [Migration guide 참고]

### 2026-09-28
- **Claude Sonnet 5.5** (`claude-sonnet-5-5`) 출시 — 새 기본 Sonnet 모델. 1M 컨텍스트, 128k 최대 출력, $2/$10/MTok, 캐시 읽기 $0.20/MTok. Claude API, Bedrock, AWS, Google Cloud, Foundry 지원. 브레이킹 체인지:
  - Thinking 비활성화 변경: `thinking: {"type": "between_tools"}` 로 전환 (기존 `"disabled"`는 `high` 이상에서 400 오류)
  - `tool_choice` `any`·`tool` → 400 오류
  - 이전 `computer_20251124` 툴 미지원 (Claude API·Google Cloud)
  - Advisor Tool: Opus 4.8·4.7·Sonnet 5 어드바이저 불가
  - 계정 바운드 thinking 블록 — 다른 계정으로 전송 시 자동 제거
  - [마이그레이션 가이드](https://platform.claude.com/docs/en/models/sonnet-5-5/migration-guide) 참고

### 2026-09-24
- **특정 카테고리 거부(refusal) 과금 재개** — `stop_details.category`가 `"bio"`, `"frontier_llm"`, `"reasoning_extraction"`인 출력 전 거부에 대해 일반 요청과 동일한 요율로 과금 재개. 미드스트림 거부는 기존대로 과금. 기타 카테고리의 출력 전 거부는 여전히 미과금. 모든 플랫폼 적용. [How refusals are billed 참고]
- **Compliance API M365 로컬 세션 엔드포인트 베타 졸업** — Excel, PowerPoint, Word, Outlook (`office_agents*` product_surface) 세션 엔드포인트가 정식 출시. [Sessions on users' machines 참고]
- **Compliance API Activity Feed 파일명·타이틀 필드 제거** — 파일·프로젝트 문서·아티팩트 활동의 `filename`·`title` 필드가 항상 빈 값 또는 생략 반환(기존 기록 포함). 이름·타이틀 조회는 `read:compliance_user_data` 스코프의 Compliance Access Key 사용 필요.

### 2026-09-23
- **Cache diagnostics 베타 졸업** — `cache-diagnosis-2026-04-07` 베타 헤더 불필요. 요청에 `diagnostics` 객체 포함 시 옵트인. `POST /v1/messages` 응답에 항상 `diagnostics` 필드 포함 (요청에 diagnostics 없으면 `null`).

### 2026-09-22
- **Claude Opus 5.5** (`claude-opus-5-5`) 출시 — 장기 에이전틱 코딩·지식 작업용. 1M 컨텍스트, 128k 최대 출력, $4/$20/MTok (Opus 5 대비 40% 저렴). 항상 켜지는 Adaptive Thinking (`thinking: {"type": "disabled"}` → 400 오류). `tool_choice` `any`·`tool` → 400 오류. 컴퓨터 사용 시 `computer_toolset_20260801` 필수 (Claude API·Google Cloud). Claude API, Bedrock, AWS, Google Cloud, Foundry 지원. [Migrating to Claude Opus 5.5 참고]
- **Fast Mode (Research Preview)**: Claude Opus 5.5에서 사용 가능.
- **미드-대화 시스템 메시지 내 툴 정의** (베타, `inline-tools-2026-09-15` 헤더) — `tool_addition` 블록으로 툴 정의·스키마 변경·버전 업데이트 가능. 프롬프트 캐시 무효화 없이 서버 툴을 새 버전으로 교체 가능. `mcp-client-2026-09-15` 베타 헤더 병용 시 MCP 툴셋 정의 지원; 응답에 `mcp_tool_listing` 블록으로 서버별 툴 목록 기록.

### 2026-09-18
- **Compliance API — Claude in Chrome 세션 트랜스크립트 추가** — Local session endpoints에서 `claude_in_chrome` 서피스(`product_surface: "claude_in_chrome"`) 트랜스크립트 반환 지원 (Claude Enterprise 베타). 기존 Compliance Access Key + `read:compliance_user_data` 스코프로 접근 가능. [Sessions on users' machines 참고]

### 2026-09-14
- **Messages API 온디맨드 컴팩션** (`compact-2026-09-04` 베타 헤더) — 최상위 `compaction` 파라미터 전송 시 signed compaction block 반환. 이후 요청에서 해당 블록을 이전 메시지 대신 전송 가능. 최근 턴은 요약 없이 원본 유지 가능. Preserved thinking 있는 모델은 유지된 턴의 thinking 블록 재사용 가능.

### 2026-09-09
- **Cache diagnostics fingerprint 저장 조건 변경** — `diagnostics` 객체가 포함된 요청에만 fingerprint 저장. 베타 헤더만 전송한 요청은 저장 안 됨(이후 `previous_message_id` 참조 시 `previous_message_not_found` 반환). 모든 턴에 `diagnostics` 포함 권장, 첫 턴은 `"previous_message_id": null`.

### 2026-09-10
- **Managed Agents 권한 정책 `auto` 모드 추가** — 서버가 각 에이전트·MCP 툴 호출을 평가해 자동 실행·거부·승인 대기 결정. `agent.tool_use`·`agent.mcp_tool_use` 이벤트의 `evaluation` 필드로 평가 결과 보고. [Let the server evaluate each call with auto 참고]
- **ant CLI v1.32.0**: `ant beta:sessions connect` 추가 — 터미널에서 Managed Agents 세션 연결, 라이브 팔로우, 메시지 전송, 툴 호출 승인/거부 가능. `--web` 플래그로 로컬 Claude Console 세션 뷰어 제공.

### 2026-09-03
- **ant CLI v1.30.0**: `ant apply` 추가 — 리포지토리 파일에서 에이전트·환경·스킬·메모리 스토어·배포 생성·업데이트. `claude-lock.json` 잠금 파일로 재현 가능한 적용 지원 (CI 포함).
- **Per-message effort (베타)** Google Cloud에서 Fable 5.1, Mythos 5.1, Opus 5 대상 지원 (`mid-conversation-output-config-2026-07-01` 베타 헤더).

### 2026-09-01
- **Claude Fable 5.1** (`claude-fable-5-1`) 출시 — Fable 5의 후속 모델. 1M 컨텍스트, 128k 출력, $10/$50/MTok (Fable 5 동일), 캐시 읽기 $0.25/MTok (0.025× 기본 입력 가격). 항상 켜지는 Adaptive Thinking. Claude API, Bedrock, AWS, Google Cloud, Foundry 모두 지원.
- **Claude Mythos 5.1** (`claude-mythos-5-1`) 출시 — Project Glasswing 참여자 대상. Fable 5.1과 동일 사양·가격.
- Fable 5.1/Mythos 5.1 주요 제약: `tool_choice` `any`·`tool` 미지원 (→ 400 오류); `auto`·`none`만 허용. Strict tool use 또는 Structured outputs 사용 권장.
- Fable 5.1/Mythos 5.1 Thinking block 보존: 동일 모델 또는 이후 모델만 재사용 가능. 이전 모델로 재전송 시 API 자동 삭제. `thinking-binding-controls-2026-08-01` 베타 헤더로 동작 제어 가능.
- Fable 5.1/Mythos 5.1: 텍스트 워터마크 기본 내장. 코드 실행 툴 생성 이미지/비디오/오디오에 C2PA Content Credentials 포함 (Files API 조회 시).
- Fable 5.1/Mythos 5.1: 30일 데이터 보존 정책 필수 (Zero Data Retention 미지원, Anthropic 별도 허가 제외).
- `thinking.display` 신규 값 `"updates"` (베타, `thinking-display-updates-2026-08-18` 헤더) — 빈 thinking 필드 반환하되 툴 호출 사이 진행 상태 텍스트 포함.
- Turn-scoped system messages (베타, `mid-conversation-system-clear-at-2026-08-21` 헤더) — `clear_at: "next_user_message"` 설정 시 현재 턴만 적용되고 이후 기록에는 토큰 비용 없이 유지.

### Claude Code CLI (2026-09-28 싱크 기준 최신 버전)

> 소스: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md

| 버전 | 주요 변경 |
|------|---------|
| **v2.1.283** | `x-claude-code-prompt-id` 게이트웨이 힌트 헤더(`CLAUDE_CODE_GATEWAY_HINT_HEADERS=1`); `availableModelsMatch: "exact"` 관리형 설정(정확 모델 버전만 허용); `deniedModels` 관리형 설정; MCP·WebFetch·WebSearch 출력 OTel span 이벤트(`OTEL_LOG_TOOL_CONTENT=1`); `/doctor prompt-audit` 추가; 다수 MCP·vim·플러그인·빌트인 키 버그 수정; [Cloud sessions] 중복 동작 방지 수정; [Claude Tag] 검색 채널 제한 관리 설정 |
| **v2.1.282** | `maxProseWidth` 설정(넓은 터미널 본문 최대 너비); `allowClaudeInChromeWithManagedMcp` 관리형 설정; 게이트웨이 `store.readiness_grace_seconds`; 제3자 게이트웨이 웹 검색 결과 포함 대화 400 오류 수정; 세션 재개 시 이전 reasoning 삭제 버그 수정; 다수 버그 수정 |
| **v2.1.281** | Claude apps 게이트웨이 `blockReadsOutsideWorkingDirectories`·`disableBypassPermissionsMode` Desktop 정책 지원; Bedrock `assume_role` 지원(STS 기반 교차 계정 IAM 역할); Bedrock `guardrail` 지원; `/insights`에 Auto mode 권장 추정치 추가; `"attribution": false` 설정으로 커밋·PR 어트리뷰션 숨기기; MCP URL-mode elicitation (2026-07-28 프로토콜) |
| **v2.1.280** | **Claude Opus 5.5** (`claude-opus-5-5`) 기본 Opus 모델 지정 — 1M 컨텍스트, $4/$20/MTok, 캐시 읽기 $0.20/MTok; `CLAUDE_CODE_MAX_MCP_DESCRIPTION_LENGTH` 설정(MCP 툴 설명 최대 2,048자 조정); 심링크 경로 쓰기 판단 버그 수정; Auto mode 안전 체크 무한 재시도 버그 수정 |
| **v2.1.278** | Auto mode 서버 측 분류기 기본 활성화 (Claude API·Enterprise·Bedrock·Vertex·Foundry·게이트웨이) — 분류기 오버헤드 미과금. `CLAUDE_CODE_AUTO_MODE_SERVER=0`으로 옵트아웃. `/status`에 `Auto mode server` 행 추가 |
| **v2.1.277** | AGENTS.md 지원 추가 — CLAUDE.md 없는 프로젝트에서 AGENTS.md 읽기 (`/config`의 "Project instructions"에서 변경 가능, Bedrock·Vertex·Foundry 미지원); `CLAUDE_GATEWAY_PROXY_IS_EGRESS_BOUNDARY=1` 플래그(출구 경계 게이트웨이 프록시용); `headers:` 맵 게이트웨이 업스트림 정적 헤더 지원; 배경 작업 완료 알림 개선; `claude -p` 및 Agent SDK 내부 오류 시 exit code 1 반환 수정; 다수 버그 수정 |
| **v2.1.276** | `ANTHROPIC_BASE_URL` 프록시 지정 시 모든 요청 400 오류 수정 (v2.1.275 회귀) |
| **v2.1.275** | Claude apps 게이트웨이 로그인에 계정 이름 표시·확인 추가; `send-now` 키(Ctrl+Enter) — 현재 턴 중단 후 대기 메시지 즉시 전송; `otelHeadersHelper` 실패 시 시작 경고; claude.ai 계정에 활성화된 스킬·플러그인 터미널 세션 동기화(`syncClaudeAiSkills`/`syncClaudeAiPlugins: false`로 옵트아웃); `--marketplace` 플래그 추가(`claude plugin install`); 복원 메모리 파일 나이 표기 캐시 미스 수정; 다수 보안·버그 수정 |
| **v2.1.270** | Bash 읽기 전용 git 명령이 세션 실행 중 권한 요청하던 회귀 수정 (v2.1.269 도입) |
| **v2.1.269** | `claude plugin eval` 추가(플러그인 평가 스위트 실행·채점, JSON+HTML 보고서); `/output-style [name]` 추가(출력 스타일 목록·전환, 원격 제어·클라우드·헤드리스 포함); Bash 파일 편집 diff 표시(`bashEditDiffEnabled` 설정); `OTEL_METRICS_INCLUDE_REPOSITORY`(vcs.* 리포지토리 속성 태깅); `CLAUDE_CODE_WORKFLOW_MAX_CONCURRENT_AGENTS`(1-256, 워크플로우 동시 에이전트 한도); `/focus` 스피너 팁 추가; 프롬프트 캐시 무효화·세션 재개·F1/F2/F4 키·헤드리스 "대기 중" 상태 등 다수 버그 수정; [VSCode] 에이전트 맵, Hooks 대화상자, 서브에이전트 진행 행, 권한 규칙 대화상자 추가; [웹] 큐 메시지 회수 기능; [Claude Tag] GitHub 설치 확인 대화상자 및 다수 개선 |
| **v2.1.268** | Claude apps 게이트웨이 `pricing:` 설정(Claude Code 클라이언트 요율 제공); `access_control.allow_cidrs` 빈 경우 및 공개 주소 첫 요청 경고; `gatewayInternalNetworks` 관리형 설정; `claude self-hosted-runner --remove-session-state` 플래그; 아티팩트 브라우저 탭 아이콘; `claude plugin install/uninstall/update/enable/disable` `--json` 플래그; 서드파티 호환 엔드포인트 HTTP 400 수정(v2.1.265 회귀); WebFetch 무한 대기 수정(300초 타임아웃, `CLAUDE_CODE_WEBFETCH_DEADLINE_MS` 조정 가능); 다수 보안·버그 수정 |
| **v2.1.263** | 버그 수정 및 안정성 개선 |
| **v2.1.261** | `/skill-doctor` 추가(미사용 스킬·컨텍스트 비용 분석); `bashOutputMaxChars`·`taskOutputMaxChars` 설정(최대 128K); `--append-subagent-system-prompt-file` 플래그; Organization policy 오류 이유 `/status`·`claude doctor` 표시; VS Code: diff 패널 외 대화 스크롤, 권한 프롬프트 폴드 버튼, 세션 Archive 메뉴, 플랫 모델 목록 피커 등; 다수 보안·버그 수정 (Bash Read 거부 회귀 복원, MCP 아이들 복귀 재연결, 플러그인 설치 힌트 태그 누출 수정 등) |
| **v2.1.260** | 풀스크린 모드 `/diff` 패널(미커밋 변경 사항 표시); 캐시 미스 원인 표시(`/cost`·`prompt_cache`); `/advisor` 텍스트 폼 지원(헤드리스·RC 세션); 게이트웨이 `oidc.scope_on_refresh`; `Edit`/`Write`/`Read` 괄호 포함 경로 권한 규칙 수정; Bedrock 기업 CA 인증 수정; `/status` 중복 자격증명 표시 수정; Fable 5.1 프롬프트 캐싱 수정; 다수 보안·버그 수정 |
| **v2.1.259** | `managedMcpServers` 관리형 설정(조직 HTTP/SSE MCP 서버 배포); `--permission-prompts none` 플래그(무인 헤드리스 자동 거부); `glab mr` 명령 인식(GitLab MR 배지); `--json` 플러그인 검증; 동시 세션 `~/.claude.json` 충돌 수정; 반복 대화 거부 수정; Bash `Read()` 거부 규칙 강화(옵션 값·operand 포함); 다수 보안·버그 수정 |
| **v2.1.258** | macOS 12 (Monterey) 실행 불가 회귀 수정 (2.1.255 도입); 원격·예약 세션 재전송 승인 오류 수정 |
| **v2.1.257** | **Claude Fable 5.1** (`claude-fable-5-1`) 출시 — 새 기본 Fable 모델, 1M 컨텍스트, $10/$50/MTok, 캐시 읽기 $0.25/MTok; `timeFormat`·`timeZone` 설정; Containment Escape 규칙 Auto Mode 추가(클라우드 메타데이터 자격증명·egress 우회 자동 차단); `CLAUDE_CODE_SUBAGENT_MODEL_FORCE` 환경변수; `/effort s` 현재 세션 한정 변경; Fable 5.1 캐시 누락 수정; 다수 버그 수정 |

---

## 2026년 8월

### 2026-08-27
- **SDK 베타 전환 완료** (Python 1.2.0, TypeScript 0.122.0, Go 1.68.0, Java 2.59.0, Ruby 1.67.0, C# 12.44.0) — `client.beta.files`·`client.beta.skills`가 더 이상 `files-api-2025-04-14`·`skills-2025-10-02` 베타 헤더를 전송하지 않고, `client.files`·`client.skills`와 동일한 응답 형태 반환. `client.beta.skills.delete()`는 스킬과 모든 버전을 함께 삭제. 베타 타입 `BetaSkill` → `BetaContainerSkill` 리네임. 기존 베타 헤더 요청은 이전 응답 유지.
- **개인 키(personal keys) 및 서비스 계정 키(service account keys) 지원** — Claude Console에서 개인 키·서비스 계정 키 생성 가능. 연결 계정 제거 시 자동 비활성화. 워크스페이스 한정 또는 Admin API 전체 접근 범위 지정 가능. 기존 워크스페이스 API 키는 레거시 옵션으로 유지.

### 2026-08-26
- **Compliance API 세션 엔드포인트 정식 출시** — Cowork·Claude Code 세션 트랜스크립트 조회 기능 베타 졸업.
- **Compliance API 로컬 세션 확장 (Enterprise 베타)** — Claude Science 세션(`claude_science`) 및 M365 세션(Excel·PowerPoint·Word·Outlook, `office_agents*`) 트랜스크립트 포함. 기존 Compliance Access Key + `read:compliance_user_data` 스코프로 접근 가능.
- **Admin API SDK 통합** — `ant` CLI 및 Python·TypeScript·C#·Go·Java·PHP·Ruby SDK의 `client.beta.organization` 하위에 Admin API 정식 제공. 조직 정보·멤버·초대·워크스페이스·API 키·요율 한도·서비스 계정·WIF·CMEK 지원. Usage·비용 보고서·Enterprise 사용자 관리·분석 엔드포인트는 curl 전용 유지.

### 2026-08-20
- **Python SDK v1.0 출시** — HTTP 레이어를 `httpx` → `httpx2`(유지 관리 중인 API 호환 포크)로 전환. 주요 제거 사항: 레거시 Text Completions API, Messages 메서드의 `temperature`/`top_p`/`top_k` 파라미터, 툴 러너 클라이언트 측 `compaction_control`. Python 3.10+ 필수. async 클라이언트 `.with_raw_response` 결과 파싱에 `await response.parse()` 필요. `AnthropicBedrock` AWS 리전 미설정 시 `us-east-1` 기본값 대신 오류 반환. v1 마이그레이션 가이드 참고.

### 2026-08-19
- **컴퓨터 사용 툴 정식 출시** (`computer_toolset_20260801`) — 베타 헤더 불필요. 배치 액션(한 턴에 여러 액션), 줌 기본 활성화, `configs`로 멤버별 설정 지원. 기존 `computer_20251124` 베타와 요청 형식 변경됨 → 마이그레이션 가이드 확인 필수. Fable 5·Mythos 5·Opus 5·Sonnet 5·Opus 4.8 지원.
- **브라우저 사용 툴 출시** (`browser_toolset_20260801`) — 앱이 호스팅하는 브라우저를 구동하는 클라이언트 툴셋. 접근성 트리·엘리먼트 참조·폼 입력·탭 관리·다운로드 리포팅·파일 업로드(옵트인) 지원. Fable 5·Mythos 5·Opus 5·Sonnet 5·Opus 4.8 지원.
- **Files API 정식 출시** — `files-api-2025-04-14` 베타 헤더 불필요. 업로드 시 `expires_in_seconds` 설정, 파일 객체에 `expires_at` 포함. 목록 조회 시 페이지네이션·`ids[]` 필터 지원. 기존 베타 헤더 요청도 계속 동작.
- **Agent Skills 및 Skills API 정식 출시** — `skills-2025-10-02` 베타 헤더 불필요. Messages API `container` 파라미터로 스킬 로드 가능.
- **Admin API 사용자 관리 정식 출시** — `ce-user-management-2026-07-13` 베타 헤더 불필요 (그룹·커스텀 역할 요청 포함).
- **Managed Agents 웹 검색·패치 도메인 제한** — `allowed_domains`·`blocked_domains`로 에이전트의 `web_search`·`web_fetch` 툴 접근 사이트 제한 가능.

### Claude Code CLI (2026-08-31 싱크 기준 최신 버전)

> 소스: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md

| 버전 | 주요 변경 |
|------|---------|
| **v2.1.251** | `PreModelSwitch`·`PostModelSwitch` 훅 이벤트 추가; `SessionStart` 재개 훅에 세션 staleness·재캐시 비용 정보 추가; 원격 제어 클라이언트로 포그라운드 서브에이전트 툴 호출 라이브 스트리밍; `/usage`에 지출 한도 바·`prompt_cache` 객체 추가; `attach`·`logs`·`stop`·`respawn`·`rm` 헬프 노출; 심링크 경로 파일 툴 보안 수정; 플러그인 경로 트래버설·프로젝트 설정 베타 추적 우회·Grep/Glob 심링크 거부 규칙 수정 등 다수 보안·버그 수정 |
| **v2.1.250** | 버그 수정 및 안정성 개선 |
| **v2.1.248** | `--restricted` 플래그(`CLAUDE_CODE_RESTRICTED=1`) 추가 — 커맨드·코드 실행·WebFetch 툴 제거, 작업 디렉토리 내 파일 툴만 허용; 에이전트 프론트매터 `experimental.cacheTtl` (`"5m"`/`"1h"`) 추가; `claude self-hosted-runner --client-label` 플래그; 관리형 설정 진단(`/doctor`·`/status`); `/web-setup` GitHub CLI `workflow` 스코프 경고; 교차 세션 메시지 Bedrock·Vertex·Foundry·텔레메트리 비활성 세션 지원; 다수 보안·버그 수정 |
| **v2.1.247** | `SendFeedback` 툴 추가(세션 오류 시 `/feedback`용 초안 보고서 생성); `spinnerTipsOverride` 조직 커스텀 팁 지원; Bash 권한 프롬프트에 Auto Mode 전환 원클릭 옵션; `/claude-api cost-optimize` 비용 최적화 프로파일러; Admin API 커버리지 스킬 업데이트; 다수 버그 수정 |
| **v2.1.246** | Bash 허용 규칙 와일드카드 서브커맨드 앞 배치 시 시작 경고 추가; `/permissions`에 Auto Mode 탭 추가; 종료 시각을 종료 지속시간 라인에 표시; 전체화면 스크롤·렌더 버그 수정; MCP 툴 인터럽트 처리·플러그인 캐시 중복·`/reload-plugins` 수정 등 다수 버그 수정 |
| **v2.1.241** | 버그 수정 및 안정성 개선 |
| **v2.1.240** | 버그 수정 및 안정성 개선 |
| **v2.1.239** | 비용 추정에 1.1× 미국 전용 추론 프리미엄 반영; Bedrock·Vertex·Foundry 풀스크린 렌더러 최초 제안; `/claude-api upgrade` Python 0.x → 1.x 마이그레이션; 클라우드 세션 플러그인 `@synced` 표시·관리; Alpine/musl 네이티브 이미지 붙여넣기·클립보드·오디오 애드온 지원; 다수 보안·버그 수정 |
| **v2.1.238** | `keybindingFlavor` 설정(`"readline"` 모드); 마켓플레이스·카탈로그 `headersHelper` 지원; `self-hosted-runner --defer-shutdown-max-min`·`--proxy-authorization-command/file` 플래그; 다수 버그 수정 |
| **v2.1.237** | LLM 게이트웨이·커스텀 기반 URL 프롬프트 캐싱 수정; 내장 "Concise" 출력 스타일 추가 (`/config`에서 선택) |
| **v2.1.236** | `ANTHROPIC_DEFAULT_MODEL` 환경변수(새 세션 기본 모델 설정); `notify_when_idle` 교차 세션 SendMessage 옵션(macOS·Linux); macOS 샌드박스 와일드카드 거부 규칙 강화; 다수 버그 수정 |
| **v2.1.235** | 선택적 `spellcheck` 설정(aspell·hunspell·ispell로 입력 중 오타 밑줄 표시); 다수 버그 수정 |
| **v2.1.234** | `CLAUDE_CODE_PROJECT_DIR_NAME` 환경변수; `selection:clear` 키바인딩; GitLab MR 배지(풋터·상태줄); 사용 한도 초기화 시 세션 자동 재개; 보안: 원격 파일 읽기·세션 복원·워크플로우 스크립트의 Windows NT-namespace 경로 거부(NTLM 크레덴셜 유출 방어); 다수 버그 수정 |
| **v2.1.233** | GitLab MR URL `--worktree`·`claude agents` 지원; Linux Bash 툴 메모리 cgroup 지원 (`CLAUDE_CODE_TOOL_MEMORY_LIMIT`); `CLAUDE_CODE_WEBFETCH_CACHE_TTL_MS` 환경변수; `forward_user_identity` 게이트웨이 설정; Todo/task 추적 툴 Opus 4.8·Sonnet 5·Fable 5·Mythos 5+ 기본 제거 (`CLAUDE_CODE_ENABLE_TODO_TOOLS=1`로 복원); `claude plugin validate` `.claude/skills` 디렉토리 검사; 스크린 리더 `/effort` 선택기 개선; 다수 보안·버그 수정 |
| **v2.1.232** | **서브에이전트 포킹 기본 활성화** (`subagent_type: "fork"` 전체 대화·캐시 상속); `@` 세션 멘션으로 다른 세션에 직접 `SendMessage`; 세션 고유 이름 자동 부여; GitLab 플러그인 마켓플레이스 지원; GitLab 토큰 패밀리 시크릿 리덕션; `additionalMarketplaces`·`allowedMarketplaces` 설정 별칭; Fable 5 `/advisor` 재지원; PowerShell·Windows symlink 권한 우회 수정; 중첩 git 신뢰 범위 수정; 다수 보안·버그 수정 |
| **v2.1.231** | MCP OAuth Slack 등 사전 등록 클라이언트 리다이렉트 URI 불일치 수정 |
| **v2.1.229** | 플러그인 마켓플레이스 `command` 소스 지원; 게이트웨이 SSE keepalive 핑 (Vertex·Bedrock 타임아웃 방지); `ListAgents` 오프라인·클라우드 세션 레이블 표시; `claude remote-control --continue` 문서화; 스트리밍 응답 소실·중복 출력 수정; 좁은 터미널 RangeError 크래시 수정; `/install-github-app` 리뷰 미게시 수정; 다수 버그 수정 |
| **v2.1.228** | 세션 cleanup 메모리 폴더 내용 삭제 수정; self-hosted runner checkout 훅 실패 시 건너뜀; 클라우드 세션 자격증명 격리 수정; claude.ai 싱크 스킬 보안 강화 (로컬 명령 차단·설명 정제·섀도잉 방지); Vertex AI 만료 크리덴셜 즉시 실패; 세션 간 인박스 초기화 수정; 다수 보안·버그 수정 |
| **v2.1.227** | 만료 토큰 시작 시 Max 플랜 Fable 크레딧 오인 프롬프트 수정; `claude-code-action` Bash 명령 전면 실패 수정 (`allowed_non_write_users`); `/tui` 리와인드 세션 복원 수정; 슬래시 명령 메뉴 UI 개선 (선택 행 강조·이모지·악센트 보존) |
| **v2.1.226** | 버그 수정 및 안정성 개선 |
| **v2.1.225** | 게이트웨이 지출 한도(spend-limit) 지원 — 한도 도달 메시지에 한도명·초기화 시간·운영자 메시지 표시; `claude agents` 미신뢰 디렉토리 워크스페이스 신뢰 프롬프트; MCP OAuth macOS 키체인 타임아웃 후 401 오류 수정; Auto Mode 안전 필터 거부를 연속 차단 한도에서 제외; SendMessage로 다른 기기의 Remote Control 세션에 직접 대화 시작 가능; VS Code Focus view 수정(to-do·보류 질문 접힘 방지); 다수 버그 수정 |
| **v2.1.224** | **`claude self-hosted-runner`** — 직접 기계/컨테이너를 Claude Code 실행 환경으로 전환 (Team/Enterprise 플랜); `archive` 플러그인 소스 — HTTPS zip 설치·SHA-256 핀 지원; `ANTHROPIC_BEDROCK_REGION_PREFIX` 환경변수; `crossSessionInbound`·`dialogExpiry` 설정; 교차 세션 `SendMessage` GA (macOS·Linux); 샌드박스 크리덴셜 마스킹(`decode: "jwt"`, `awsPairs/sigv4`); 다수 보안·버그 수정 |
| **v2.1.223** | `strictKnownMarketplaces`·`blockedMarketplaces`에 소유자 와일드카드(`"owner/*"`) 지원; 제한 모델 서브에이전트 시 상위 모델 실행 경고; `/teleport` 힌트(클라우드→로컬 전환); Bash 권한 우회(제작 명령·탭/불가시 유니코드 숨김) 수정; 워크플로우 동적 `import()` 샌드박스 우회 수정; `bypassPermissions` 모드 조직 정책 우회 수정; 다수 버그 수정 |
| **v2.1.222** | 워크트리 격리 서브에이전트의 주 체크아웃 파괴적 git 명령 차단; PreToolUse 자동 허용 훅이 배경 에이전트 도구 제한 우회하던 수정; HTTPS 프록시 뒤 시작 연결 확인 중단 수정; Auto Mode 안전성: `SendMessage` 메시지 권한 분류기 평가 후 전달; 다수 버그 수정 |
| **v2.1.221** | [VSCode] **Focus 뷰** — 도구 활동을 턴별 확장 요약으로 숨김 (`Ctrl+Alt+F`); Linux·WSL 샌드박스 크리덴셜 `mode: "mask"` 지원; `claude plugin validate` 마켓플레이스 이름 호환성 경고; `claude-api` 스킬 `prompt-audit` 서브커맨드; Bash 권한 우회(zsh `[[ ]]` 정규식 조건) 수정; Vertex AI Claude 4.5+ 도구 검색 재활성화; 다수 버그 수정 |

---

## 2026년 7월

### 2026-07-15
- **미드-대화 시스템 메시지 Claude Fable 5·Mythos 5·Opus 4.8 지원** — Claude API, Amazon Bedrock, Google Cloud에서 베타 헤더 없이 사용 가능. 기존 가용성 안내 오류 정정.

### 2026-07-14
- **Claude Enterprise 사용자 관리 Admin API (베타)** — 전체 Claude Enterprise 조직 대상 베타 공개. 멤버 목록 조회·이메일 검색·역할 변경·멤버 제거·초대 발송·취소, 그룹·멤버십 관리, 커스텀 역할 조회 지원. 그룹·커스텀 역할 요청: 헤더 `anthropic-beta: ce-user-management-2026-07-13` 필요. `read:org_audit` 스코프 Admin API 키로 GET 엔드포인트 전체 접근 가능.

### 2026-07-10
- **Access Transparency 문서 확장** — `cmek_preserve` 이벤트에 필터 예시·이벤트 페이로드·보존 사유 코드 2개(`policy_violation_investigation`, `csae_report`) 추가. 보존 이벤트는 사람 검토자·자동 안전 파이프라인 어느 쪽에서 시작하든 기록됨을 명시.

### 2026-07-08
- **API 키 만료일 설정 지원** — Console에서 API 키·Admin API 키 생성 시 만료 기간 지정 가능(사전 설정·커스텀·무기한). 7일 이상 키는 만료 전 이메일 알림. Admin API `expires_at` 필드로 조회. 기존 키 영향 없음.

### 2026-07-02
- **`agent-memory-2026-07-22` 베타 헤더 추가** — 메모리 조회(`GET /v1/memory_stores/{id}/memories`) 동작 변경: 안정적 서버 정렬 순서, `depth` 0·1·미제공만 허용, `path_prefix` 경로 세그먼트 완전 일치. 기존 커서 재사용 불가(첫 페이지부터 재시작 필요). 2026-07-22부터 `managed-agents-2026-04-01` 헤더도 동일 동작 적용; 양 헤더 동시 사용 시 400 오류. SDK 일괄 업데이트(Python 0.116.0, TS 0.110.0, Go 1.56.0, Java 2.48.0, Ruby 1.55.0, PHP 0.36.0, C# 12.35.0, CLI 1.16.0).

### 2026-07-01
- **Claude Fable 5·Claude Mythos 5 접근 복구** — 서비스 중단 이후 재배포 완료. [Anthropic 성명](https://www.anthropic.com/news/redeploying-fable-5-mythos-5) 참고

### Claude Code CLI (2026-07-27 싱크 기준 최신 버전)

> 소스: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md

| 버전 | 주요 변경 |
|------|---------|
| **v2.1.220** | 버그 수정 및 안정성 개선 |
| **v2.1.219** | **Claude Opus 5** (`claude-opus-5`) 출시 — 새 기본 Opus 모델, 1M 컨텍스트, Fast Mode $10/$50/MTok; `sandbox.network.strictAllowlist` 설정; `DirectoryAdded` 훅; 중첩 서브에이전트 depth 3 기본 허용; Opus 4.7 Fast Mode 제거; `workflowSizeGuideline` 설정 키; 다수 버그 수정 |
| **v2.1.218** | `/code-review` 배경 서브에이전트 실행 전환; `/deep-research` 수동 호출 전환; Auto Mode 위험 명령(rm/`&` 등) 자동 분류; 에이전트 이름 `:` 포함 금지; `skills context: fork` 기본 배경 실행; 다수 안정성 수정 |
| **v2.1.217** | 이모지 단축 코드 자동완성(`:heart:` → ❤️); 동시 서브에이전트 캡 20개 기본(`CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`); 서브에이전트 중첩 기본 비활성화; 트랜스크립트 쓰기 실패 경고; 다수 버그 수정 |
| **v2.1.216** | `sandbox.filesystem.disabled` 설정; 긴 세션 메시지 정규화 성능 회귀 수정; worktree 격리 서브에이전트 git 리다이렉션 차단; `/context` 컨텍스트 초과 경고; 다수 버그 수정 |
| **v2.1.215** | `/verify`·`/code-review` 스킬 더 이상 자동 실행 안 함 — `/verify` 또는 `/code-review` 직접 호출 필요 |
| **v2.1.214** | 권한 체크 다수 보안 강화(`dir/**` 자동 승인 오류·PowerShell 5.1 우회·10,000자 초과 명령·zsh 변수 구문); **EndConversation 툴** 추가(남용 사용자 세션 종료 가능); 장시간 툴 호출 주기적 진행 하트비트; 메모리 파일 프론트매터에 ISO `modified` 타임스탬프; OTel 이벤트 `message.uuid`·`client_request_id`·`tool_source` 속성; Docker 데몬 리다이렉트 플래그 권한 프롬프트 추가; 다수 버그·메모리 수정 |
| **v2.1.212** | **`/fork`** 대화를 새 배경 세션으로 복사(기존 인-세션 서브에이전트 → **`/subtask`**); `claude auto-mode reset`; WebSearch 세션당 최대 200회 캡(`CLAUDE_CODE_MAX_WEB_SEARCHES_PER_SESSION`); 서브에이전트 최대 200개 캡(`CLAUDE_CODE_MAX_SUBAGENTS_PER_SESSION`); MCP 툴 2분 초과 시 배경 자동 이동; `/resume` 과거 세션 목록 피커; 다수 버그 수정 |
| **v2.1.211** | `--forward-subagent-text` 플래그·환경변수(서브에이전트 텍스트·싱킹 stream-json 포함); 권한 미리보기 양방향 오버라이드·영너비 문자 무력화; PreToolUse hook `ask`가 Auto Mode를 재정의하도록 수정; 플러그인 MCP 아이들 복귀 후 재연결 수정; 서브에이전트 모델 오버라이드 유지 수정; 다수 버그 수정 |
| **v2.1.210** | 접힌 툴 요약 라인에 실시간 경과시간 카운터; `Write(path)`·`NotebookEdit(path)`·`Glob(path)` 권한 규칙 시작 경고 추가; worktree 격리 서브에이전트 주 repo git-mutating 명령 차단 수정; `ultracode` 비사람 입력(웹훅 페이로드 등) 발동 수정; 성능 개선(파일 편집 읽기 캐시 16 MB 한도·세션 트랜스크립트 크기 최대 79배 절감·MCP 도구 라운드 최대 7배 가속) |
| **v2.1.209** | `claude agents` 배경 세션에서 `/model` 등 다이얼로그 차단 수정 (2.1.208 과도한 가드 회귀 수정) |
| **v2.1.208** | **스크린 리더 모드** 추가(`--ax-screen-reader` / `CLAUDE_AX_SCREEN_READER=1` / `"axScreenReader": true`); `vimInsertModeRemaps` 설정(삽입 모드 두 키 시퀀스 매핑); `CLAUDE_CODE_PROCESS_WRAPPER`(기업 래퍼 실행 파일 지원); 멀티셀렉트·입력 행 마우스 클릭 지원; 다수 버그 수정 |
| **v2.1.207** | Auto Mode Bedrock·Vertex·Foundry GA(`disableAutoMode` 설정으로 비활성화); 긴 목록·표 스트리밍 중 터미널 프리즈·키 지연 수정; 비대화형 실행 시 원격 관리 설정 미동의 자동 기록 수정; 플러그인 훅 `${user_config.*}` 쉘 인젝션 차단(exec 형식 사용 권고); 플러그인 옵션 프로젝트 `.claude/settings.json` 읽기 금지(사용자·관리·`--settings` 설정만 허용); `/usage-credits` 잘못된 금액 입력 거부·$1,000 초과 시 타이핑 확인 등 다수 수정 |
| **v2.1.206** | `/cd` 디렉토리 경로 제안; `/doctor` 불필요 CLAUDE.md 콘텐츠 정리 제안; `/commit-push-pr` 설정된 push 원격지 자동 허용; Gateway `/login` 공개 게이트웨이 지원; `EnterWorktree` 프로젝트 외부 워크트리 진입 시 확인 프롬프트; 배경 에이전트 버전 업데이트 세션 어태치 전 사전 처리; 다수 버그 수정 |
| **v2.1.205** | Auto Mode 세션 트랜스크립트 파일 변조 차단 규칙 추가; `--json-schema` 유효하지 않은 스키마 미구조화 출력 방지; max-turns 한도 도달 시 미전송 메시지 유실 수정; Windows 워크트리 삭제 시 NTFS 정션 외부 파일 삭제 방지; 서브에이전트 `SendMessage` 재개 후 실패/완료 상태 유지 수정 등 다수 |
| **v2.1.204** | SessionStart 훅 실행 중 비대화형 세션 훅 이벤트 스트리밍 미전송 수정 (원격 워커 유휴 회수 방지) |
| **v2.1.203** | 로그인 만료 전 경고 추가; 수동 권한 모드 시 푸터 회색 ⏸ 배지 표시; MCP `roots/list` 추가 작업 디렉토리 포함; macOS 저메모리 오탐으로 인한 배경 에이전트 세션 전환 15-20초 지연 수정; 배경 에이전트 데몬 토큰 만료 시 자동 복구; 컨텍스트 사용량 지표 매 턴 전체 분석 CPU·메모리 회귀 수정 등 다수 |
| **v2.1.202** | `/config` 동적 워크플로우 크기 설정(small/medium/large 에이전트 수 지침); 워크플로우 에이전트 OTel `workflow.run_id`·`workflow.name` 속성 추가; Remote Control 명령 전송 실패 수정; 캡션 없는 이미지·파일 RC 앱 전송 시 유실 수정; 다수 버그 수정 |
| **v2.1.201** | Claude Sonnet 5 세션 미드-대화 시스템 역할 하네스 리마인더 제거 |
| **v2.1.200** | `AskUserQuestion` 대화 자동 진행 기본 비활성화(→ `/config`에서 옵트인); 기본 권한 모드 `"default"` → `"manual"` 전환(CLI·VS Code·JetBrains 전체); 백그라운드 에이전트 데몬 핸드오버·스레드 복수 버그 수정; 스크린 리더 출력 개선 |
| **v2.1.199** | `/skill-a /skill-b` 중첩 슬래시 스킬 최대 5개 동시 로드; TLS 검사 프록시·SSL 오류 즉시 실패(리트라이 낭비 방지); 부분 응답 미드스트림 오버로드 보존; 백그라운드 에이전트 Linux 데몬 50초 자살 버그 수정 등 다수 |
| **v2.1.198** | 서브에이전트 백그라운드 기본 실행(GA); **Claude in Chrome** 일반 공개; 백그라운드 에이전트 알림 훅 (`agent_needs_input`/`agent_completed`); `/dataviz` 내장 스킬 추가; Gateway에 Claude Platform on AWS 업스트림 추가; 탐색(Explore) 에이전트 모델 Haiku → Opus 상속 |
| **v2.1.197** | **Claude Sonnet 5** Claude Code 기본 모델로 설정; 1M 컨텍스트 네이티브 지원; 프로모션 가격 $2/$10/MTok (2026-08-31까지) |
| **v2.1.196** | 조직 기본 모델 지원(관리자가 Console에서 설정); 세션 시작 시 읽기 쉬운 기본 이름 생성; 채팅 파일 첨부 클릭 공개(Finder/Explorer); `claude mcp list/get` 비승인 워크스페이스 서버 노출 보안 수정 |

---

## 2026년 6월

### 2026-06-30
- **Claude Sonnet 5** (`claude-sonnet-5`) 출시 — 소개 가격 $2/$10/MTok (2026-08-31까지, 이후 $3/$15). 1M 컨텍스트, 128k 최대 출력. Adaptive Thinking 기본 활성화. 수동 Extended Thinking 제거(→ 400 오류). `temperature`/`top_p`/`top_k` 비기본값 설정 시 400 오류. 신규 토크나이저(동일 텍스트 대비 약 30% 더 많은 토큰 생성). Priority Tier 미지원.

### Claude Code CLI (2026-06-29 싱크 기준 최신 버전)

> 소스: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md

| 버전 | 주요 변경 |
|------|---------|
| **v2.1.195** | `CLAUDE_CODE_DISABLE_MOUSE_CLICKS` 설정(전체화면 마우스 클릭·드래그 비활성화); 하이픈 포함 훅 매처 정확한 매칭 수정(기존 서브스트링 매칭 → 정확한 일치, 와일드카드는 `mcp__brave-search__.*` 사용); voice 딕테이션 공백 없는 언어(일본어·중국어·태국어) 자동 제출 수정; 플러그인 설치 동의 경로 강화; 백그라운드 에이전트 소켓·재시작·영구 stop 다수 수정 |
| **v2.1.193** | `autoMode.classifyAllShell` 설정(모든 Bash/PowerShell 자동분류); Auto Mode 거부 사유 트랜스크립트·토스트·`/permissions` 기록; `claude_code.assistant_response` OpenTelemetry 로그 이벤트(`OTEL_LOG_ASSISTANT_RESPONSES=0`으로 비활성화); bash 모드(`!`) 파일경로 라이브 자동완성; MCP 인증 필요 서버 시작 알림; 백그라운드 쉘 아이들 메모리 압박 자동 해제 |
| **v2.1.191** | `/rewind` 명령으로 `/clear` 이전 대화 복원; 스트리밍 중 스크롤 위치 점프 수정; 백그라운드 에이전트 stop 후 재생성 버그 영구 수정; MCP OAuth 재시도·에러메시지·헤더 헬퍼 재인증 개선; CPU 사용량 ~37% 절감(텍스트 업데이트 100ms 코얼레싱) |
| **v2.1.190** | 버그 수정 및 안정성 개선 |
| **v2.1.187** | `sandbox.credentials` 설정(자격증명 파일·비밀 환경변수 샌드박스 차단); 조직 모델 제한을 피커·`--model`·`/model`·`ANTHROPIC_MODEL`에 반영; `--json-schema`·Workflow `agent({schema})` 구조화 출력 무한 재호출 수정; 원격 MCP 5분 무응답 시 오류 반환(`CLAUDE_CODE_MCP_TOOL_IDLE_TIMEOUT`으로 조정 가능) |
| **v2.1.186** | `claude mcp login/logout <name>` CLI 인증(SSH `--no-browser` 지원); `/workflows` 상태 필터(`f` 키); `/plugin` 설치 탭 Skills 섹션 추가; `teammateMode: "iterm2"` 설정; `!` bash 출력 자동 응답 기본 활성화(`respondToBashCommands: false`로 비활성화 가능); 마켓플레이스 `renames` 맵 자동 적용 |

### 2026-06-26
- **API Rate Limits 대폭 인상** — Claude Sonnet·Haiku 요율 한도를 Claude Opus 수준으로 통일. 사용 티어 Start·Build·Scale 3단계로 통합. 기존 대비 하향 없음, 별도 조치 불필요. Console `/settings/limits`에서 확인 가능

### 2026-06-25
- **Fast Mode: Opus 4.7 지원 종료 예고** — 2026-07-24 완전 제거 예정. 이후 `claude-opus-4-7` + `speed: "fast"` 요청 시 오류 반환. **Opus 4.8 Fast Mode로 마이그레이션 필요**

### 2026-06-18
- **SDK 업데이트** (Python·TypeScript·Go·Java·Ruby·PHP·C#): `code_execution_20260120` 코드 실행 툴 타입 지원 추가 — REPL 상태 지속 + 프로그래밍 툴 호출 최소 버전. 베타 헤더 불필요. Fable 5·Mythos 5·Opus 4.5+·Sonnet 4.5+ 지원

### Claude Code CLI (2026-06-22 싱크 기준 최신 버전)

> 소스: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md

| 버전 | 주요 변경 |
|------|---------|
| **v2.1.185** | 스트림 스톨 힌트 문구 개선 ("Waiting for API response · will retry in …"), 트리거 타임아웃 10s → 20s |
| **v2.1.183** | Auto Mode 안전성 강화(파괴적 git 명령 자동 차단·amend 제한·terraform/pulumi/cdk destroy 차단); 사용 중단 모델 경고 추가; `attribution.sessionUrl` 설정; `/config --help`; 다수 버그 수정 |
| **v2.1.181** | `/config key=value` 프롬프트 내 설정 직접 변경; `sandbox.allowAppleEvents` 설정(macOS); `CLAUDE_CLIENT_PRESENCE_FILE` 모바일 알림 억제; Bun 1.4 업그레이드; 프롬프트 캐싱 Foundry 수정; 다수 버그 수정 |
| **v2.1.179** | 미드스트림 연결 끊김 시 부분 응답 보존; WSL2 마우스 휠 수정(2.1.172 회귀); 서브에이전트 트랜스크립트 표시 수정; 다수 버그 수정 |
| **v2.1.178** | 에이전트 팀 단순화(`TeamCreate`/`TeamDelete` 제거 → 암묵적 팀); `Tool(param:value)` 권한 규칙 구문; 중첩 `.claude/skills` 네임스페이스(`<dir>:<name>`); Auto Mode 서브에이전트 사전 분류; `/bug` 설명 필수화; 다수 버그 수정 |

### 2026-06-15
- **Claude Sonnet 4 (`claude-sonnet-4-20250514`) 공식 은퇴** — 2026-04-14 예고 기준 예정대로 지원 종료
- **Claude Opus 4 (`claude-opus-4-20250514`) 공식 은퇴** — 동일 일정으로 지원 종료

### Claude Code CLI (2026-06-15 싱크 기준 최신 버전)

> 소스: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md

| 버전 | 주요 변경 |
|------|---------|
| **v2.1.176** | 세션 제목 대화 언어 자동 생성; `footerLinksRegexes` 설정; Bedrock 자격증명 캐싱 개선; hook `if` 경로 패턴 수정; Remote Control 다수 버그 수정 |
| **v2.1.175** | `enforceAvailableModels` 관리형 설정 — `availableModels` 허용 목록이 Default 모델도 제한 |
| **v2.1.174** | `wheelScrollAccelerationEnabled` 설정; `/model` 피커 Fable 5·Opus 별도 행 표시; VSCode Usage 대화상자 세분화; Bedrock GovCloud 리전 수정 |
| **v2.1.173** | Fable 5 모델 ID의 `[1m]` 접미사 자동 제거 (기본 1M 컨텍스트이므로 불필요) |
| **v2.1.172** | 서브에이전트 5단계 재귀 지원; Bedrock `~/.aws` 설정 리전 자동 읽기; 플러그인 검색 바; WebFetch 도메인 와일드카드 규칙 수정 |
| **v2.1.170** | **Claude Fable 5 출시** — Mythos-class, 역대 일반 공개 최고 성능; `https://www.anthropic.com/news/claude-fable-5-mythos-5` |
| **v2.1.169** | `--safe-mode` 플래그 (모든 커스터마이제이션 비활성화); `/cd` 명령 (캐시 유지 디렉토리 이동); `disableBundledSkills` 설정; 자체 호스팅 `post-session` 훅 |
| **v2.1.168** | 버그 수정 및 안정성 개선 |
| **v2.1.167** | 버그 수정 및 안정성 개선 |
| **v2.1.166** | `fallbackModel` 설정(최대 3개 순차 폴백); 부정 규칙 글로브 패턴 지원(`"*"` → 모든 툴 차단); 교차 세션 메시지 권한 보안 강화; `MAX_THINKING_TOKENS=0` 지원 |
| **v2.1.165** | 버그 수정 및 안정성 개선 |
| **v2.1.163** | `requiredMinimumVersion`/`requiredMaximumVersion` 관리형 설정; `/plugin list` 명령; Stop/SubagentStop 훅 `additionalContext` 반환 지원 |
| **v2.1.162** | `claude agents --json` `waitingFor` 필드; Remote Control 풋터 고정 알약 표시; Windsurf → Devin Desktop 리브랜드 반영 |
| **v2.1.161** | `OTEL_RESOURCE_ATTRIBUTES` 값을 메트릭 레이블로 포함; 병렬 툴 호출 실패 시 독립 결과 반환 |
| **v2.1.160** | 쉘 스타트업 파일 쓰기 전 확인 프롬프트; 동적 워크플로우 키워드 `workflow` → `ultracode` 변경 |
| **v2.1.159** | 내부 인프라 개선 (사용자 가시 변경 없음) |
| **v2.1.158** | Bedrock·Vertex·Foundry Auto Mode — Opus 4.7·Opus 4.8 대상 (`CLAUDE_CODE_ENABLE_AUTO_MODE=1`) |
| **v2.1.157** | `.claude/skills` 플러그인 자동 로드 (마켓플레이스 불필요); `claude plugin init <name>` 스캐폴딩; `EnterWorktree` 세션 간 전환 지원 |

---

## 2026년 5월

### 2026-05-19
- **MCP Tunnels** Research Preview — 프라이빗 네트워크 MCP 서버 연결 가능
- **Managed Agents 자체 호스팅 샌드박스** — Anthropic 외부 인프라에서 툴 실행
- Managed Agents: 활성 세션 MCP 서버·툴 설정 업데이트 지원
- Managed Agents: 100K 토큰 초과 대형 출력 → 파일 자동 스필

### 2026-05-18
- **웹 검색 툴**: SEC 파일링 데이터 지원 강화

### 2026-05-13
- **캐시 진단** (public beta): `diagnostics.previous_message_id`로 캐시 미스 원인 분석  
  헤더: `cache-diagnosis-2026-04-07`

### 2026-05-12
- **Fast Mode** → Opus 4.7 지원  
  파라미터: `speed: "fast"`, `model: "claude-opus-4-7"`, 헤더: `fast-mode-2026-02-01`

### 2026-05-11
- **Claude Platform on AWS** 출시 — AWS 청구·IAM 인증으로 Claude API 전체 기능 사용

### 2026-05-06
- **Multiagent Sessions** + **Outcomes** public beta (`managed-agents-2026-04-01`)
- Managed Agents Vault `mcp_oauth` 백그라운드 자격증명 갱신
- Managed Agents Webhooks — 세션·볼트 라이프사이클 이벤트

### Claude Code CLI (2026-05-25 싱크 기준 최신 버전)

> 소스: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md

| 버전 | 주요 변경 |
|------|---------|
| **v2.1.150** | 내부 인프라 개선 (사용자 가시 변경 없음) |
| **v2.1.149** | `/usage` 카테고리별 한도 세분화; `/diff` 키보드 스크롤; GFM 체크박스 렌더링; Enterprise `allowAllClaudeAiMcps`; PowerShell `cd` 함수 우회 버그 수정; 다수 버그 수정 |
| **v2.1.148** | Bash 툴 exit 127 회귀 버그 수정 (2.1.147 도입) |
| **v2.1.147** | `/simplify` → `/code-review` 개명 (정확성 레벨 지정, `--comment`로 GitHub PR 인라인 댓글); 백그라운드 세션 핀 고정(`Ctrl+T`); 자동 업데이터 재시도·오류 코드 개선 |
| **v2.1.145** | `claude agents --json` 추가; OTEL 스팬 `agent_id`/`parent_agent_id`; Stop/SubagentStop 훅에 `background_tasks`·`session_crons` 필드; `/plugin` 설치 전 상세 미리 보기 |
| **v2.1.144** | `/resume` 백그라운드 세션 지원; `/model` 현재 세션만 변경(`d`로 기본값); 스타트업 타임아웃 75s → 15s |
| **v2.1.143** | 플러그인 의존성 강제(비활성화 체인 확인); `worktree.bgIsolation: "none"` 설정; PowerShell 기본 `-ExecutionPolicy Bypass` |
| **v2.1.142** | Fast Mode 기본 모델 Opus 4.6 → Opus 4.7 변경; `claude agents` 신규 플래그(`--add-dir`, `--settings`, `--mcp-config`, `--plugin-dir` 등) |
| **v2.1.141** | 훅 JSON `terminalSequence` 필드(데스크탑 알림·타이틀·벨); `claude agents --cwd`; `/feedback` 이전 세션 포함; Rewind "여기까지 요약"; 스피너 10s 경과 시 황색 |
| **v2.1.140** | Agent tool `subagent_type` 대소문자·구분자 무관 매칭; 에이전트 색상 팔레트 업데이트 |
| **v2.1.139** | **에이전트 뷰 Research Preview** (`claude agents` — 모든 세션 단일 목록); `/goal` 명령(완료 조건 기반 자동 반복); `claude plugin details <name>` |

---

## 2026년 4월

### 2026-04-30
- Sonnet 4.5·Sonnet 4 1M 컨텍스트 베타 종료 (`context-1m-2025-08-07`)

### 2026-04-24
- **Rate Limits API** — 요율 한도 프로그래밍 조회

### 2026-04-23
- **Managed Agents Memory** public beta

### 2026-04-20
- Claude Haiku 3 (`claude-3-haiku-20240307`) 은퇴

### 2026-04-16
- **Claude Opus 4.7** 출시 ($5/$25, Opus 4.6과 동일 가격)  
  ⚠️ 브레이킹 체인지 → [마이그레이션 가이드](https://platform.claude.com/docs/en/about-claude/models/migration-guide) 필수 확인
- Amazon Bedrock 전체 고객 개방 (27개 리전)

### 2026-04-14
- Sonnet 4·Opus 4 지원 종료 예고 → **2026-06-15 은퇴**

### 2026-04-09
- **Advisor Tool** public beta — 실행 모델 + 어드바이저 모델 조합  
  헤더: `advisor-tool-2026-03-01`

### 2026-04-08
- **Claude Managed Agents** public beta 출시  
  헤더: `managed-agents-2026-04-01`
- **`ant` CLI** 출시 — Claude API 커맨드라인 클라이언트

### 2026-04-07
- Claude Mythos Preview (Project Glasswing) — 방어 사이버보안 초대 전용

---

## 2026년 3월

### 2026-03-30
- Message Batches API `max_tokens` 300k로 확대 (헤더: `output-300k-2026-03-24`)

### 2026-03-18
- Models API에 `max_input_tokens`, `max_tokens`, `capabilities` 필드 추가

### 2026-03-16
- Extended Thinking `display: "omitted"` — 생각 블록 생략으로 스트리밍 속도 향상

### 2026-03-13
- **1M 컨텍스트** Opus 4.6·Sonnet 4.6 GA (베타 헤더 불필요)
- 이미지/PDF 요청당 제한: 100 → 600으로 확대

---

## 2026년 2월

### 2026-02-19
- **자동 캐싱 (Automatic Caching)** — `cache_control` 단일 필드로 자동 캐시 이동
- Claude Sonnet 3.7·Haiku 3.5 은퇴

### 2026-02-17
- **Claude Sonnet 4.6** 출시
- 코드 실행 툴: 웹 검색·웹 패치 함께 사용 시 **무료**
- 웹 검색·프로그래밍 툴 호출·코드 실행·웹 패치·툴 서치·메모리 툴 **GA**

### 2026-02-07
- **Fast Mode** Research Preview (Opus 4.6) — 최대 2.5배 빠른 출력

### 2026-02-05
- **Claude Opus 4.6** 출시 — Adaptive Thinking, Compaction API, Data Residency Controls

---

## 2026년 1월

| 날짜 | 변경사항 |
|------|---------|
| 2026-01-29 | Structured Outputs GA — `output_config.format` |
| 2026-01-12 | `console.anthropic.com` → `platform.claude.com` 리다이렉트 |
| 2026-01-05 | Claude Opus 3 은퇴 |

---

## 2025년 주요 마일스톤

| 날짜 | 이벤트 |
|------|--------|
| 2025-11-24 | Claude Opus 4.5, Effort 파라미터, 프로그래밍 툴 호출 beta |
| 2025-10-16 | Agent Skills beta (PPT/Excel/Word/PDF 관리형 스킬) |
| 2025-10-15 | Claude Haiku 4.5 출시 |
| 2025-09-29 | Claude Sonnet 4.5, Memory Tool, Context Editing beta |
| 2025-09-16 | Claude 브랜드 통합 (Anthropic Docs → Claude Docs) |
| 2025-05-22 | Claude Opus 4·Sonnet 4, Files API, Code Execution, MCP Connector beta |
