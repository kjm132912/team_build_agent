# team_build_agent

좋은 모델은 설계와 코드 검토를, 저렴한 모델은 단순 작성을 맡는 Claude Code 에이전트 팀입니다.

## 구성

| 항목 | 모델 | 역할 |
|------|------|------|
| `/team-build` 명령 | opus | 지휘자. 설계 → 승인 → 위임 → 검토 → 수정 루프(최대 2회) → 보고 |
| `code-writer` | sonnet | 스펙이 확정된 단순 작성. 도구: Read, Write, Edit, Grep, Glob, Bash |
| `code-reviewer` | opus | 읽기 전용 코드 검토. 도구: Read, Grep, Glob |

서브에이전트는 다른 서브에이전트를 부를 수 없어서, 지휘는 메인 세션이 맡습니다.

## 설치

```
/plugin marketplace add kjm132912/team_build_agent
/plugin install team-build@team-build-agent
```

설치 후 Claude Code를 재시작하면 `team-build:code-writer`, `team-build:code-reviewer`가 에이전트 목록에 나타납니다.

## 사용

```
/team-build 작업 설명
```

계획을 먼저 보여 주고 승인받은 뒤에 작성을 시작합니다.

## 라이선스

MIT
