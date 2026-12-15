# Orca Agent Skills for Claude

[English](README.md) | **한국어**

Orca에서 에이전트와 일할 때 쓰는 짧은 Claude Code 스킬 두 개입니다. 하나만 설치해도 되고 둘 다 설치해도 됩니다.

| 스킬 | 돕는 일 |
|---|---|
| [`orca-agent-tips`](skills/orca-agent-tips/SKILL.md) | 에이전트 만들기: 언제, 어디에, 어떤 모델과 노력 정도(effort)로 만들지 |
| [`orca-team-tips`](skills/orca-team-tips/SKILL.md) | 여러 에이전트를 팀으로 운영하기: 작업 나누기, 메시지, 결과 확인, 인수인계 |

이미 나만의 팀 운영 방식이 있다면 `orca-agent-tips`만 설치하세요.

엄격한 규칙이 아니라 팁입니다. 프로젝트의 `CLAUDE.md`와 역할 문서가 항상 우선합니다.

## 만든 이유

Claude가 에이전트를 명확하고 효율적으로 만들도록 돕기 위한 스킬입니다. 꼭 필요할 때만, 알맞은 곳에, 작업에 맞는 모델과 노력 정도로 만들게 합니다. 만든 에이전트들이 함께 잘 일하도록 돕기도 합니다.

## 담긴 내용

**`orca-agent-tips`**

- 작업이 아니라 포지션 단위로 에이전트를 만들고 다시 쓰기
- 에이전트를 실행하는 세 가지 방식 중에서 고르기
- 작업에 맞는 모델과 노력 정도 고르기
- 프롬프트 쓰기: 포지션을 정하는 양식과 작업을 맡기는 양식

**`orca-team-tips`**

- 맡을 파일을 나누고 서로 만나는 API 먼저 정하기
- 쉬던 에이전트에게 바뀐 내용 알려 주기
- 메시지, 언어, 긴 결과를 전달하는 방법
- 끝난 일을 확인하고 인수인계하기

### 에이전트를 실행하는 세 가지 방식

| 방식 | 잘 맞는 일 | 주의할 점 |
|---|---|---|
| Orca 에이전트, 새 워크트리 | 독립된 기능, 위험한 변경 | 나중에 합쳐야 함 |
| Orca 에이전트, 같은 워크트리 | 한 결과물을 나눠 만들기 | 서로 덮어쓸 수 있음 |
| 세션 하위 에이전트 | 짧은 조사, 검색, 검토 | 비싼 모델을 물려받을 수 있음 |

## 설치

Claude Code와 Orca가 필요합니다. 정확한 명령어는 Orca의 `orca-cli`, `orchestration` 스킬을 참고하게 되어 있으니 두 스킬도 설치해 주세요.

**Windows (PowerShell)**

```powershell
git clone https://github.com/Michael3252/orca-agent-skills.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse -Force orca-agent-skills\skills\* "$HOME\.claude\skills\"
```

**macOS / Linux**

```bash
git clone https://github.com/Michael3252/orca-agent-skills.git
mkdir -p ~/.claude/skills
cp -r orca-agent-skills/skills/* ~/.claude/skills/
```

이 명령은 두 스킬을 모든 프로젝트에서 쓸 수 있게 설치합니다. 하나만 설치하려면 `skills/`에서 그 폴더만 복사하세요. 한 프로젝트에서만 쓰려면 그 프로젝트의 `.claude/skills/`에 복사하세요.

업데이트하려면 내려받은 폴더에서 `git pull`을 실행한 뒤 다시 복사하세요.

Claude가 스킬을 찾지 못하면 새 세션을 시작해 보세요.

## 사용법

상황에 맞으면 Claude가 스스로 스킬을 불러올 수 있습니다. 직접 부를 수도 있습니다.

```text
/orca-agent-tips
/orca-team-tips
```

스킬은 안내문이므로 Claude가 항상 읽거나 따르지는 않을 수 있습니다. 하위 에이전트의 기본 모델을 확실히 정해 두려면 Claude Code 설정에도 지정하세요.

## 적용 범위와 한계

- **Claude 전용입니다.** 모델 이름, 노력 정도, 강점은 Codex나 Gemini 같은 다른 에이전트에는 맞지 않습니다.
- **2026년 12월에 확인한 내용입니다.** Opus 5.5와 Fable 5.2 기준이며, 새 모델이 나오면 다시 확인해야 합니다.
- **근거의 수준이 다릅니다.** [`model-evidence.md`](skills/orca-agent-tips/references/model-evidence.md)에서 출처를 찾은 항목에는 출처를 달았고, 찾지 못한 항목에는 "Suggestion only"(제안일 뿐)라고 적었습니다. 일부 점수는 Anthropic이 직접 발표한 것입니다.
- **효과는 측정하지 않았습니다.** 이 스킬로 토큰 사용량이나 품질이 얼마나 달라지는지는 시험하지 않았습니다.

## 파일

```text
orca-agent-skills/
├── skills/
│   ├── orca-agent-tips/
│   │   ├── SKILL.md
│   │   └── references/model-evidence.md
│   └── orca-team-tips/
│       ├── SKILL.md
│       └── references/teamwork-evidence.md
├── README.md
├── README_ko.md
└── LICENSE
```

`references` 파일에는 근거, 한계, 출처가 있습니다. 스킬과 근거 파일은 영어로 되어 있습니다.

## 기여

잘못된 내용을 바로잡거나 새로 알게 된 점을 알려 주시면 좋습니다. 모델에 관한 내용에는 출처와 모델 버전을 함께 적어 주세요.

---

비공식 커뮤니티 프로젝트이며, Anthropic이나 Orca와 관련이 없습니다.
