# Orca Agent Tips for Claude

[English](README.md) | **한국어**

Claude가 Orca에서 다른 에이전트를 만들 때 참고하는 짧은 Claude Code 스킬입니다. 어디에서 실행할지, 어떤 모델을 쓸지, 노력 정도(effort)를 얼마로 할지 고르도록 돕습니다.

엄격한 규칙이 아니라 팁입니다. 프로젝트의 `CLAUDE.md`와 역할 문서가 항상 우선합니다.

## 만든 이유

세션 하위 에이전트는 모델과 노력 정도를 지정하지 않으면 대체로 부모의 설정을 물려받습니다. 저희 프로젝트에서는 Fable `xhigh` 세션이 부른 하위 에이전트 중 12개가 똑같이 Fable `xhigh`로 실행되었고, 이 12개가 4일 동안 출력 토큰을 110만 개 넘게 썼습니다.

이 스킬은 Claude가 이런 설정을 의식하고 고르게 합니다.

## 담긴 내용

- 모델과 노력 정도를 매번 지정하기
- 새 에이전트가 정말 필요한지 판단하기
- 에이전트를 실행하는 세 가지 방식 중에서 고르기
- 작업별로 본 Opus 5.5와 Fable 5.2의 강점
- 짧고 분명하게 지시하기
- 자주 하는 실수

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
git clone https://github.com/Michael3252/orca-agent-tips.git "$HOME\.claude\skills\orca-agent-tips"
```

**macOS / Linux**

```bash
git clone https://github.com/Michael3252/orca-agent-tips.git ~/.claude/skills/orca-agent-tips
```

이렇게 설치하면 모든 프로젝트에서 쓸 수 있습니다. 한 프로젝트에서만 쓰려면 그 프로젝트의 `.claude/skills/`에 폴더를 넣으세요.

Claude가 스킬을 찾지 못하면 새 세션을 시작해 보세요.

## 사용법

에이전트를 만들 상황이 되면 Claude가 스스로 스킬을 불러올 수 있습니다. 직접 부를 수도 있습니다.

```text
/orca-agent-tips
```

스킬은 안내문이므로 Claude가 항상 읽거나 따르지는 않을 수 있습니다. 하위 에이전트의 기본 모델을 확실히 정해 두려면 Claude Code 설정에도 지정하세요.

## 적용 범위와 한계

- **Claude 전용입니다.** 모델 이름, 노력 정도, 강점은 Codex나 Gemini 같은 다른 에이전트에는 맞지 않습니다.
- **2026년 12월에 확인한 내용입니다.** Opus 5.5와 Fable 5.2 기준이며, 새 모델이 나오면 다시 확인해야 합니다.
- **근거의 수준이 다릅니다.** 작업별 표에서 출처를 찾은 항목에는 출처를 달았고, 찾지 못한 항목에는 "Suggestion only"(제안일 뿐)라고 적었습니다. 일부 점수는 Anthropic이 직접 발표한 것입니다.
- **효과는 측정하지 않았습니다.** 이 스킬로 토큰 사용량이나 품질이 얼마나 달라지는지는 시험하지 않았습니다.

## 파일

| 파일 | 내용 |
|---|---|
| [`SKILL.md`](SKILL.md) | 스킬 본문과 출처 (영어) |
| [`README.md`](README.md) | 영어 안내 |
| `README_ko.md` | 이 문서 |
| [`LICENSE`](LICENSE) | MIT 라이선스 |

## 기여

잘못된 내용을 바로잡거나 새로 알게 된 점을 알려 주시면 좋습니다. 모델에 관한 내용에는 출처와 모델 버전을 함께 적어 주세요.

---

비공식 커뮤니티 프로젝트이며, Anthropic이나 Orca와 관련이 없습니다.
