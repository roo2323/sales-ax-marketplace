# sales-ax-marketplace — D2C영업담당 AX 스킬 (영업 전용)

D2C영업담당 **전체**를 위한 Claude 스킬 마켓플레이스입니다. 회의록·주간보고를 노션 "회의록" DB에 표준 포맷으로 적재하고, 그 위에서 자연어로 질의합니다.

> **그룹장 매출 AX 스킬(별도 마켓플레이스)과는 분리된 영업 전용 마켓플레이스입니다.** 이 repo에는 영업담당용 `sales-ax` 플러그인만 들어 있고 그룹장용 스킬은 포함되지 않습니다. 영업담당 PC에는 이 마켓플레이스만 추가하면 됩니다.

## 용도

| 스킬 | 하는 일 | 트리거 예 |
|---|---|---|
| **sales-meeting-log** | 회의록을 **회의 1건 = 페이지 1개**로 노션 회의록 DB에 적재. 지시·결정·미결은 본문 고정 섹션(🎯 회의 목적·🧾 핵심 요약·💬 안건별 논의·✅ 결정사항·❓ 미결 사항)에 글로 남김 | "오늘 회의 정리해서 노션에", "회의록 적재" |
| **sales-weekly-report** | 주간보고를 회의록 DB에 `회의유형=주간 + 소분류=주간보고`로 최소 흡수 | "이번주 주간보고 노션에", "N주차 보고 정리" |
| **sales-status-query** | 회의록 DB를 조건 필터(팀·회의일·상태·분류)로 조회하고 본문 결정/미결·AI 요약을 추출해 답 | "이번 주 팀별 결정사항", "{팀} 최근 한 달 미결" |
| **sales-mail-collect** | 본인 메일 커넥터(Outlook/Gmail)로 최근 영업메일을 읽어 요약·구조화 → 노션 허브에 중복 없이 append. **평일 오전 예약 실행** 지원 | "메일 적재", "오늘 메일 정리 적재", "정기 메일 수집" |

- 대상: **D2C영업담당 전체** — 팀은 노션 DB `팀` 값으로만 다루며 특정 팀 집합에 한정하지 않습니다(팀이 늘거나 줄어도 동작).
- 전제: Claude 앱 **Notion 커넥터** 연결 + 영업담당 "회의록" DB 공유. mail-collect는 추가로 **메일 커넥터(Outlook/Gmail)** 연결 필요.

## 평일 오전 자동 메일 적재 (예약 세팅)
각 담당자 PC에서 **평일 오전 9시 1회**, 본인 메일을 자동으로 노션에 적재하도록 예약할 수 있습니다(서버 불필요). 30초 복붙 가이드: [`plugins/sales-ax/SETUP-예약.md`](plugins/sales-ax/SETUP-예약.md).
- 핵심: 예약됨 → 새 작업 → 평일 09:00 · 이 컴퓨터에서만 · 절전 중 깨우기 ON → 프롬프트 복붙(가이드 참조) → 저장.
- 중복은 자동 방지(같은 날짜·제목·메일은 다시 안 쌓임).

## 설치법

### 1) Claude 앱 UI에서
설정 → 플러그인/마켓플레이스 → **마켓플레이스 추가**에서 이 저장소를 추가한 뒤 `sales-ax` 플러그인을 설치합니다.

### 2) CLI에서
```bash
claude plugin marketplace add roo2323/sales-ax-marketplace
claude plugin install sales-ax@sales-ax-marketplace
```

설치 후 Claude 앱에서 위 트리거 문구로 바로 사용합니다.

## 구성
```
.claude-plugin/marketplace.json   # sales-ax 플러그인만 등록
plugins/sales-ax/
  .claude-plugin/plugin.json      # sales-ax v0.3.0
  SETUP-예약.md                   # 평일 오전 자동 메일 적재 세팅(복붙)
  skills/                         # meeting-log / weekly-report / status-query / mail-collect
  references/                     # db-schema / format-mapping / team-structure
```

## 안내
- 이 저장소의 문서·예시는 전부 **더미 플레이스홀더**(`{팀}`·`{회의명}`·`{값}`)입니다. 실제 회의명·매출·고객·개인정보는 담겨 있지 않습니다.
- 노션 DB 좌표·분류 사전은 런타임에 조회하며, 분류/팀 옵션을 임의로 생성하지 않습니다.
