# 플러그 연계 스킬

플러그(Pluuug)와 외부 SaaS를 AI로 함께 쓰게 해 주는 스킬 모음입니다. 플러그 MCP와 그 SaaS의 MCP를 둘 다 연결한 AI(Claude 등)가 이 스킬을 읽고 설정·업무를 대신합니다.

- 플러그 쪽 규칙(API 키 다루기, 고객·의뢰 등록 방식, 기록 형식)은 플러그 MCP의 `work_guide`(`topic=external_integration`)가 정본입니다. 스킬은 그 규칙을 받아 따르고, 각 SaaS 쪽 절차만 담습니다.
- 이 스킬은 해당 SaaS를 이미 쓰는 업체용입니다.

## 스킬 목록

| 폴더 | SaaS | 하는 일 |
|---|---|---|
| [`vox`](vox/skills/vox-pluuug/SKILL.md) | vox.ai (AI 전화) | 걸려 온 전화 문의를 플러그 고객·의뢰로 등록, 플러그 고객에게 확인 전화를 걸고 결과를 의뢰에 남김 |

## 설치

먼저 AI 앱에 플러그 MCP(`https://mcp-api.pluuug.com/mcp`)와 그 SaaS의 MCP를 둘 다 연결해 두세요. claude.ai 무료 플랜은 커스텀 커넥터를 1개만 추가할 수 있어 유료 플랜이 필요합니다.

### claude.ai (웹·데스크톱)
1. [Releases](../../releases)에서 스킬 zip을 내려받습니다.
2. 설정 → 기능(Capabilities) → 스킬에서 zip을 올립니다.

### Claude Code
```
/plugin marketplace add postoo-io/pluuug-integrations
/plugin install <폴더 이름>@pluuug-integrations
```

## 새 연계 추가
폴더 하나(`<saas>/`)에 `.claude-plugin/plugin.json`과 `skills/<스킬 이름>/SKILL.md`를 두고, `.claude-plugin/marketplace.json`과 위 목록에 한 줄씩 더합니다. 플러그 쪽 규칙이 모자라면 스킬에 쓰지 말고 플러그 `work_guide`를 고칩니다.

## 배포
`<폴더>-v<버전>` 태그(예: `vox-v1.0.0`)를 올리면 그 폴더의 스킬마다 zip을 만들어 Release에 붙입니다.
