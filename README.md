# openclaw Multi-Agent Discord Template

openclaw + Claude Code CLI (ACP)로 Discord에서 멀티에이전트 C-Suite 시스템을 구성하는 템플릿.

## 구성

- **CEO (main)**: 전략/프로덕트 총괄
- **CMO**: 마케팅/성장
- **CTO**: 기술/개발

각 에이전트는 독립적인 Claude Code 세션(ACP)으로 실행되며, 전용 Discord 봇 계정을 가진다.

## 채널 구조

| 채널 | 주도 에이전트 | 참여 |
|------|-------------|------|
| #ceo | CEO | CEO만 |
| #cmo | CMO | CEO + CMO + CTO |
| #cto | CTO | CEO + CMO + CTO |
| #roundtable | 전원 | CEO + CMO + CTO |
| #general | CEO | CEO만 |

## 빠른 시작

### 1. 사전 준비

```bash
# openclaw 설치
npm install -g openclaw

# Claude Code CLI 설치 (각 에이전트용)
npm install -g @anthropic-ai/claude-code
```

### 2. Discord 봇 설정

[Discord Developer Portal](https://discord.com/developers/applications)에서:
1. 봇 3개 생성: CEO (default), CMO, CTO
2. 각 봇의 토큰 복사
3. 서버에 초대 (필요 권한: `Send Messages`, `Read Message History`, `View Channels`)

### 3. 설정 파일

```bash
cp openclaw.example.json openclaw.json
```

`openclaw.json`에서 모든 `YOUR_*` placeholder를 실제 값으로 교체:

| Placeholder | 설명 |
|-------------|------|
| `YOUR_DEFAULT_BOT_TOKEN` | CEO 봇 토큰 |
| `YOUR_CTO_BOT_TOKEN` | CTO 봇 토큰 |
| `YOUR_CMO_BOT_TOKEN` | CMO 봇 토큰 |
| `YOUR_GUILD_ID` | Discord 서버 ID |
| `YOUR_CEO_CHANNEL_ID` | #ceo 채널 ID |
| `YOUR_CMO_CHANNEL_ID` | #cmo 채널 ID |
| `YOUR_CTO_CHANNEL_ID` | #cto 채널 ID |
| `YOUR_ROUNDTABLE_CHANNEL_ID` | #roundtable 채널 ID |
| `YOUR_GENERAL_CHANNEL_ID` | #general 채널 ID |
| `YOUR_OWNER_USER_ID` | 봇 명령 허용할 Discord 유저 ID |
| `YOUR_CEO_BOT_USER_ID` | CEO 봇의 Discord 유저 ID |
| `YOUR_CMO_BOT_USER_ID` | CMO 봇의 Discord 유저 ID |
| `YOUR_CTO_BOT_USER_ID` | CTO 봇의 Discord 유저 ID |
| `YOUR_GATEWAY_AUTH_TOKEN` | 임의 랜덤 문자열 |

### 4. Workspace 설정

```bash
mkdir -p workspace workspace-cmo workspace-cto
cp agents/ceo/SOUL.md workspace/SOUL.md
cp agents/cmo/SOUL.md workspace-cmo/SOUL.md
cp agents/cto/SOUL.md workspace-cto/SOUL.md
```

각 SOUL.md를 프로젝트에 맞게 수정.

### 5. 게이트웨이 실행

```bash
openclaw gateway start
```

## 설정 변경 시

게이트웨이를 먼저 내리고 설정 변경 후 재시작해야 함 (게이트웨이가 종료 시 설정 덮어씀):

```bash
openclaw gateway stop
# openclaw.json 편집
openclaw gateway start
```

## 문서

- [ACP 설정 가이드](docs/acp-setup.md)
- [트러블슈팅](docs/troubleshooting.md)

## 주의사항

- `openclaw.json`은 `.gitignore`에 포함됨 (토큰 보호)
- `openclaw.example.json`만 커밋
- 봇 토큰 절대 공개 커밋 금지
