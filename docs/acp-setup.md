# ACP Multi-Agent Setup Guide

openclaw + Claude Code CLI (ACP)로 Discord 멀티에이전트 시스템 구성하는 전체 과정.

## 개요

**ACP (Agent Control Protocol)**: openclaw gateway가 Claude Code CLI 인스턴스를 제어하는 프로토콜.
각 에이전트(CEO, CMO, CTO)는 독립적인 Claude Code 세션으로 실행되며, 각자의 workspace와 identity를 가진다.

## 아키텍처

```
Discord (3 Bot Accounts)
    │
    ▼
openclaw Gateway (LaunchAgent)
    │
    ├── acpx backend
    │       ├── CEO agent ─── claude CLI (workspace/)
    │       ├── CTO agent ─── claude CLI (workspace-cto/)
    │       └── CMO agent ─── claude CLI (workspace-cmo/)
    │
    └── bindings (채널-에이전트 라우팅)
```

## 핵심 개념

### bindings
메시지를 어느 에이전트로 라우팅할지 결정. `type: "acp"`로 명시해야 ACP 세션이 생성됨.

```json
{
  "type": "acp",
  "agentId": "main",
  "match": {
    "channel": "discord",
    "accountId": "default",
    "peer": { "kind": "channel", "id": "CHANNEL_ID" }
  },
  "acp": { "mode": "persistent", "label": "unique-label" }
}
```

**주의**: `type: "acp"` 없는 general binding은 ACP 세션을 생성하지 않는다.
각 채널-에이전트 조합마다 명시적 ACP binding이 필요하다.

### spawnAcpSessions: false
반드시 false로 설정. true이면 채널당 추가 ACP 세션이 생성되어 이중 응답 발생.

```json
"threadBindings": { "spawnAcpSessions": false }
```

### requireMention
채널에서 봇이 멘션 없이도 응답할지 여부.
- `true`: @멘션 시에만 응답 (기본 권장)
- `false`: 모든 메시지에 응답

## 채널-에이전트 매핑

| 채널 | CEO | CMO | CTO |
|------|-----|-----|-----|
| #ceo | ✅ ACP | — | — |
| #cmo | ✅ ACP | ✅ ACP | ✅ ACP |
| #cto | ✅ ACP | ✅ ACP | ✅ ACP |
| #roundtable | ✅ ACP | ✅ ACP | ✅ ACP |
| #general | ✅ ACP | — | — |

## 설정 순서

1. Discord Developer Portal에서 봇 3개 생성 (CEO/CMO/CTO)
2. 각 봇을 서버에 초대
3. `openclaw.example.json` 복사 → `openclaw.json`
4. 모든 `YOUR_*` placeholder를 실제 값으로 교체
5. 각 workspace 디렉토리 생성 + SOUL.md/IDENTITY.md 작성
6. `openclaw gateway start`

## 설정 변경 시 주의사항

**게이트웨이가 설정을 덮어씀**: `openclaw gateway stop` 시 메모리 상태를 `openclaw.json`에 기록.
설정 파일 직접 편집 시 반드시:
1. `openclaw gateway stop`
2. `openclaw.json` 편집
3. `openclaw gateway start`
