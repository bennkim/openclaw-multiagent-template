# Troubleshooting

## 이중 응답 (Double Response)

### 증상
에이전트가 같은 메시지에 두 번 응답.

### 원인 1: spawnAcpSessions: true
게이트웨이가 채널당 ACP 세션을 추가로 생성 → binding + spawn = 2회 dispatch.

**해결**: 모든 계정에 `spawnAcpSessions: false` 설정.
```json
"threadBindings": { "spawnAcpSessions": false }
```

### 원인 2: 중복 binding
같은 채널-에이전트 조합에 `type: "acp"` binding + general binding이 동시에 존재.

**해결**: general binding 제거, 채널별 명시적 ACP binding만 사용.

---

## "Something went wrong" / Extra Usage 에러

### 증상
Discord에서 에이전트가 "⚠️ Something went wrong..." 응답.
로그: `LLM request rejected: You're out of extra usage.`

### 원인
claude.ai OAuth 계정의 Pro 플랜 한도 초과. 동시 세션이 많을 때 발생 가능.

### 해결
- 세션 수 최적화 (채널당 하나의 ACP binding만 유지)
- 잠시 대기 후 자동 복구됨
- 근본 해결: Anthropic API key 사용

---

## 에이전트가 특정 채널에서 응답 안 함

### 원인 1: binding 없음
해당 채널-에이전트 조합의 `type: "acp"` binding이 없음.

**확인**: `openclaw.json`의 `bindings` 배열에 해당 조합 있는지 확인.

### 원인 2: requireMention: true
에이전트가 멘션받지 않으면 응답 안 함.

**확인**: 해당 계정의 guilds 채널 설정에서 `requireMention` 값 확인.

### 원인 3: allowFrom 미포함
메시지 발신자가 `allowFrom` 목록에 없음.

**확인**: 해당 계정의 `allowFrom` 배열에 발신자 ID 포함 여부 확인.

---

## Dead Session / Session Recovery

### 증상
로그: `acpx ensureSession repairing dead named session`

### 원인
Claude Code CLI 프로세스가 종료되어 세션이 dead 상태.

### 해결
자동 복구됨. 보통 새 세션으로 재시작. 반복적이면 gateway restart.

---

## IDENTITY.md가 잘못된 에이전트 identity 로드

### 증상
CEO가 CTO identity로 응답하거나 반대.

### 원인
workspace 디렉토리의 IDENTITY.md가 symlink로 연결되어 같은 파일을 가리킴.

### 해결
각 workspace에 실제 파일로 IDENTITY.md 생성 (symlink 금지).
