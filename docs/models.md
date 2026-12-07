# Claude 모델 레퍼런스

> 마지막 업데이트: 2026-12-07  
> 소스: https://platform.claude.com/docs/en/about-claude/models/overview

---

## 현재 최신 모델

| 모델 | API ID | 컨텍스트 | 최대 출력 | 입력 | 출력 |
|------|--------|---------|---------|------|------|
| **Claude Fable 5.2** ⭐ | `claude-fable-5-2` | 1M | 128k | $8/MTok | $40/MTok |
| **Claude Mythos 5.2** | `claude-mythos-5-2` | 1M | 128k | $8/MTok | $40/MTok |
| **Claude Fable 5.1** | `claude-fable-5-1` | 1M | 128k | $10/MTok | $50/MTok |
| **Claude Mythos 5.1** | `claude-mythos-5-1` | 1M | 128k | $10/MTok | $50/MTok |
| **Claude Fable 5** | `claude-fable-5` | 1M | 128k | $10/MTok | $50/MTok |
| **Claude Mythos 5** | `claude-mythos-5` | 1M | 128k | $10/MTok | $50/MTok |
| **Claude Opus 5.5** ⭐ | `claude-opus-5-5` | 1M | 128k | $4/MTok | $20/MTok |
| **Claude Opus 5** | `claude-opus-5` | 1M | 128k | $5/MTok‡ | $25/MTok‡ |
| **Claude Opus 4.8** | `claude-opus-4-8` | 1M | 128k | $5/MTok | $25/MTok |
| **Claude Opus 4.7** | `claude-opus-4-7` | 1M | 128k | $5/MTok | $25/MTok |
| **Claude Sonnet 5.5** ⭐ | `claude-sonnet-5-5` | 1M | 128k | $2/MTok | $10/MTok |
| **Claude Sonnet 5** | `claude-sonnet-5` | 1M | 128k | $2/MTok | $10/MTok |
| **Claude Sonnet 4.6** | `claude-sonnet-4-6` | 1M | 128k | $3/MTok | $15/MTok |
| **Claude Haiku 5.5** ⭐ | `claude-haiku-5-5` | 1M | 128k | $0.10/MTok | $0.50/MTok |

> **Claude Haiku 5.5** (`claude-haiku-5-5`): 2026-10 출시 (v2.1.293), 새 기본 Haiku 모델. 1M 컨텍스트, $0.10/$0.50/MTok (100K+ 프롬프트 $0.50/$2.50/MTok).  
> **Claude Sonnet 5.5** (`claude-sonnet-5-5`): 2026-09-28 출시, 새 기본 Sonnet 모델. 1M 컨텍스트, 128k 출력, $2/$10/MTok (캐시 읽기 $0.10/MTok — 2026-10 가격 수정). Adaptive Thinking 항상 켜짐 (`thinking: {"type": "between_tools"}` 로 부분 제어 가능). `tool_choice` `any`·`tool` 미지원 (→ 400 오류). 이전 `computer_20251124` 툴 미지원. Opus 4.8·4.7·Sonnet 5를 어드바이저로 사용 불가. 지식 컷오프 Jun 2026. 계정 바운드 thinking 블록 (다른 계정으로 전송 시 자동 제거). [마이그레이션 가이드 참고]  
> **Claude Opus 5.5** (`claude-opus-5-5`): 2026-09-22 출시, 새 기본 Opus 모델. 1M 컨텍스트, 128k 출력, $4/$20/MTok (캐시 읽기 $0.20/MTok). Opus 5 대비 40% 저렴. 항상 켜지는 Adaptive Thinking (비활성화 불가). `tool_choice` `any`·`tool` 미지원. Claude API, Bedrock, AWS, Google Cloud, Foundry 지원. 지식 컷오프 Jun 2026.  
> **Claude Fable 5.2** (`claude-fable-5-2`): 2026-11-09 출시, 새 기본 Fable 모델. 1M 컨텍스트, 128k 출력, $8/$40/MTok, 캐시 읽기 $0.20/MTok. Fast Mode $16/$80/MTok. Fable 5.1 대비 약 55% 감소한 블록률. 항상 켜지는 Adaptive Thinking. `tool_choice` `any`·`tool` 미지원. 광범위하게 이용 가능.  
> **Claude Mythos 5.2** (`claude-mythos-5-2`): 2026-11-09 출시, Project Glasswing·사이버 검증 프로그램 등 Anthropic 인증 조직 대상. Fable 5.2와 동일 사양·가격($8/$40/MTok). 배치 처리 $4/$20/MTok.  
> **Claude Fable 5.1** (`claude-fable-5-1`): 2026-09-01 출시. 1M 컨텍스트, $10/$50/MTok, 캐시 읽기 $0.25/MTok. ⚠️ Fable 5.2로 대체됨.  
> **Claude Mythos 5.1** (`claude-mythos-5-1`): 2026-09-01 출시, Project Glasswing 참여자 대상. Fable 5.1과 동일 사양·가격. ⚠️ Mythos 5.2로 대체됨.  
> **Claude Fable 5**: Mythos-class 모델, 역대 일반 공개 최고 성능. 1M 컨텍스트 기본 내장. (2026-06-09 GA). ⚠️ Fable 5.1이 새 기본 Fable 모델로 대체.  
> **Claude Mythos 5** (`claude-mythos-5`): Project Glasswing 정식 모델. Fable 5와 동일 가격·성능. 2026-06-09 출시. 초대 전용 제한 제공. ⚠️ Mythos 5.1로 대체.  
> **Claude Opus 4.8**: Opus 계열 최신 버전. Bedrock·Vertex·Foundry Auto Mode 지원.  
> **Claude Sonnet 5** (`claude-sonnet-5`): 2026-06-30 출시. Claude Code의 새 기본 모델. Adaptive Thinking 기본 활성화. 수동 Extended Thinking 불가. Priority Tier 미지원. 지식 컷오프 Jan 2026. 가격 $2/$10/MTok (2026-09-14 기준 공식 페이지 확인).  
> **Claude Opus 5** (`claude-opus-5`): v2.1.219 기준 새 기본 Opus 모델. 1M 컨텍스트, 128k 출력. Fast Mode 지원 ($10/$50/MTok). ‡ 표준 가격은 models overview 공식 확인 필요 (Opus 4.8과 동일 $5/$25 추정).

### 특징 비교

| 기능 | Fable 5.2 | Opus 5.5 | Sonnet 5.5 | Haiku 5.5 | Fable 5.1 | Fable 5 | Opus 5 | Opus 4.8 | Sonnet 5 | Sonnet 4.6 |
|------|---------|---------|----------|---------|---------|--------|--------|---------|---------|----------|
| Extended Thinking | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| Adaptive Thinking | ✅ (항상 ON) | ✅ (항상 ON) | ✅ (항상 ON) | ✅ | ✅ (항상 ON) | ✅ | ✅ | ✅ | ✅ (기본 ON) | ✅ |
| Auto Mode | ✅ | ✅ | - | - | ✅ | ✅ | ✅ | ✅ | - | - |
| 기본 Effort | high | medium | high | medium | high | high | medium | medium | high | medium |
| 지식 컷오프 (신뢰) | 2026-08 | 2026-06 | 2026-06 | 2026-06 | 2026-06 | 2026-06 | 2026-05 | 2026-01 | 2026-01 | 2025-08 |
| 은퇴 보장 | 2027-11-09~ | 2027-09-22~ | 2027-09-28~ | 2027-10-07~ | - | - | - | - | - | - |

### 플랫폼별 ID

| 플랫폼 | Fable 5.2 | Mythos 5.2 | Opus 5.5 | Sonnet 5.5 | Haiku 5.5 | Fable 5.1 | Fable 5 | Opus 5 | Opus 4.8 | Sonnet 5 | Sonnet 4.6 |
|--------|---------|---------|---------|---------|---------|---------|--------|--------|---------|---------|----------|
| Claude API | `claude-fable-5-2` | `claude-mythos-5-2` | `claude-opus-5-5` | `claude-sonnet-5-5` | `claude-haiku-5-5` | `claude-fable-5-1` | `claude-fable-5` | `claude-opus-5` | `claude-opus-4-8` | `claude-sonnet-5` | `claude-sonnet-4-6` |
| AWS Bedrock | `global.anthropic.claude-fable-5-2`※ | 인증 조직 | `anthropic.claude-opus-5-5`※ | `anthropic.claude-sonnet-5-5`※ | `anthropic.claude-haiku-5-5` | `anthropic.claude-fable-5-1` | `anthropic.claude-fable-5` | `anthropic.claude-opus-5`※ | `anthropic.claude-opus-4-8` | `anthropic.claude-sonnet-5` | `anthropic.claude-sonnet-4-6` |
| Vertex AI (Google managed) | `claude-fable-5-2`※ | 인증 조직 | `claude-opus-5-5`※ | `claude-sonnet-5-5`※ | `claude-haiku-5-5` | `claude-fable-5-1` | `claude-fable-5` | `claude-opus-5`※ | `claude-opus-4-8` | `claude-sonnet-5` | `claude-sonnet-4-6` |
| Google Cloud (Anthropic managed) ★ | `claude-fable-5-2` | `claude-mythos-5-2` | `claude-opus-5-5` | `claude-sonnet-5-5` | `claude-haiku-5-5` | `claude-fable-5-1` | - | - | - | - | - |
| Microsoft Foundry | `claude-fable-5-2` | - | `claude-opus-5-5` | `claude-sonnet-5-5` | `claude-haiku-5-5` | `claude-fable-5-1` | - | - | - | - | - |
| Claude Platform on AWS | `claude-fable-5-2` | - | `claude-opus-5-5` | `claude-sonnet-5-5` | `claude-haiku-5-5` | `claude-fable-5-1` | - | - | - | - | - |

---

## 레거시 모델 (사용 가능)

| 모델 | API ID | 상태 |
|------|--------|------|
| Claude Haiku 4.5 | `claude-haiku-4-5-20251001` | 활성 (레거시, Haiku 5.5로 대체) |
| Claude Opus 4.6 | `claude-opus-4-6` | 활성 |
| Claude Sonnet 4.5 | `claude-sonnet-4-5-20250929` | ❌ 은퇴 (2026-11-30) |
| Claude Opus 4.5 | `claude-opus-4-5-20251101` | ⚠️ Deprecated (2027-01-22 은퇴 예정, Opus 5.5 마이그레이션 권장) |
| Claude Opus 4.1 | `claude-opus-4-1-20250805` | ❌ 은퇴 (2026-08-05) |
| **Claude Sonnet 4** | `claude-sonnet-4-20250514` | ❌ 은퇴 (2026-06-15) |
| **Claude Opus 4** | `claude-opus-4-20250514` | ❌ 은퇴 (2026-06-15) |

---

## 특수 모델

- **Claude Mythos 5.2** (`claude-mythos-5-2`): 2026-11-09 출시. Anthropic 인증 조직(Project Glasswing, 사이버 검증 프로그램 등) 대상. Fable 5.2와 동일 사양·가격($8/$40/MTok). ⭐ 현재 최신 Mythos 모델
- **Claude Mythos 5.1** (`claude-mythos-5-1`): 2026-09-01 출시. Project Glasswing 참여자 대상. Fable 5.1과 동일 가격·사양. 초대 전용 제한 제공. ⚠️ Mythos 5.2로 대체
- **Claude Mythos 5** (`claude-mythos-5`): Project Glasswing 정식 모델, 2026-06-09 출시. Fable 5와 동일 가격($10/$50/MTok), 1M 컨텍스트, 128k 출력. 초대 전용 제한 제공. ⚠️ Mythos 5.2로 대체
- **Claude Mythos Preview** (`claude-mythos-preview`): Project Glasswing 방어 사이버보안 연구용, 초대 전용
- **Claude Design** (Anthropic Labs): 시각 디자인·프로토타입·슬라이드 생성

---

## Fast Mode

- **Fable 5.2** 지원 — Fast Mode $16/$80/MTok (2026-11-09)
- **Opus 5** 지원 — Fast Mode $10/$50/MTok (v2.1.219)
- ~~**Opus 4.8**~~: 2026-11-30 제거됨. `claude-opus-4-8` + `speed: "fast"` 요청 시 오류 반환 (표준 Opus 4.8 폴백 없음). **Opus 5.5 Fast Mode로 마이그레이션 필요**
- ~~Opus 4.7~~: 2026-07-24 제거됨 (v2.1.219) → `speed: "fast"` 요청 시 오류 반환. **Opus 5·4.8로 마이그레이션 필요**
- ~~Opus 4.6~~: 2026-06-29 제거됨
- 최대 2.5배 빠른 출력 토큰 생성 (프리미엄 가격)
- 파라미터: `speed: "fast"` + 헤더 `fast-mode-2026-02-01`
- 대기자 명단: https://claude.com/fast-mode
