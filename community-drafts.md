# Community Intro Drafts — tunaFlow Beta

> **비공개 문서**. `docs/posts/` 는 `.gitignore` 에 포함되어 repo 공개 시 노출되지 않음.
> 실제 게시는 각 커뮤니티 플랫폼에 개별 복사. 본 파일은 수정·보관 용도.
>
> 작성: 2026-04-24 (Architect 세션)
> 톤 기준: `docs/posts/` 의 기술 포스트 4개 + side 시리즈 4개 — 1인칭 존댓말, 자조적 유머, 솔직함.

---

## 📋 공개 순서 / 타이밍 제안

| 순서 | 타겟 | 타이밍 | 목표 |
|---|---|---|---|
| 1 | **Disquiet** | i18n 완결 직후 | 국내 제품 커뮤니티 반응 확인 |
| 2 | **GeekNews** | +1 day | 기술 커뮤니티 피드백 |
| 3 | **OKKY** | +1 day | 실용 유입 |
| 4 | **Velog / Tistory** | 피드백 반영 후 | 본인 블로그 심층 |
| 5 | **X thread** | Velog 링크 같이 | 개인 채널 확산 |
| 6 | **Reddit r/programming** | 영문판 안정 후 | 국제 유입 |
| 7 | **Hacker News** | 데모 영상 + 홈페이지 완성 후 | 글로벌 피크 |

**국내 먼저 → 영문 → HN** 흐름. 피드백 받으며 톤 조정.

---

## 1) GeekNews — 기술 중심 + 스토리 허용

**제목**: `tunaFlow — CLI 멀티 에이전트 오케스트레이션 클라이언트 (100% AI-authored, Beta)`

```
터미널에서 Claude / Codex / Gemini CLI 를 번갈아 쓰다 복붙이 너무 잦아서
직접 만든 멀티 에이전트 오케스트레이션 데스크탑 앱입니다.

## 배경

VS Code / Cursor 를 하루 종일 켜두지만 코드 창은 거의 안 열고
대부분 "문서 리더" 정도로 쓰고 있었습니다. 바이브 코딩 시대에 이런
사람이 저 혼자는 아닐 거라는 판단이 시작점이었습니다.

동시에 CLI 에이전트 여러 개를 돌리다 보니 tmux / iTerm2 복붙
반복이 심했고, "한 화면에서 에이전트들을 지휘하는 도구" 가 없어서
직접 만들었습니다.

## 특징

- 4-engine parity — Claude / Codex(OpenAI) / Gemini / OpenCode 를
  단일 normalized ContextPack 으로 호출
- Branch-adopt — 대화 중간 분기해서 실험 후 요약만 병합 (git 브랜치 감)
- Roundtable (RT) — 여러 에이전트 순차 / 병렬 토론. Architect ↔ Codex
  blind cross-verification 가능
- CLI-first — 기존 구독 (Claude Pro / ChatGPT Plus / Gemini) 그대로,
  별도 API 과금 없음
- rawq 내장 — FTS + 임베딩 기반 코드 검색 사이드카

## 스택

Tauri 2 · React 18 · TypeScript · Rust · SQLite (WAL + FTS5 + sqlite-vec)

## 좀 특이한 점

이 앱의 코드는 한 줄도 제가 직접 타이핑하지 않았습니다.
아키텍처와 방향만 결정하고 실제 구현은 Claude Code 가 전부 작성했습니다.
이 방식 자체가 실험이기도 하고, "AI 가 AI 를 다루는 도구를 만든다" 는
재귀적 케이스 스터디이기도 합니다.

## 상태

베타 · macOS 한정 (Windows/Linux 후속) · 영/한 UI 선택 가능
일부 컴포넌트는 i18n 진행 중, PTY 터미널은 Work in Progress.

Repo: https://github.com/hang-in/tunaFlow

피드백 / 이슈 환영합니다.
```

---

## 2) Disquiet — 제품 관점 + 개인 서사

**제목**: `코드를 작성하지 않는 IDE — 내가 tunaFlow 를 만든 이유`

```
VS Code 를 하루 10시간 켜둡니다.
그런데 실제로 코드 편집 창은 거의 안 봅니다.
에이전트에게 지시를 타이핑하고 결과를 터미널에서 읽는 게 전부입니다.

저에게 VS Code 는 이미 "편집기" 가 아니라 "에이전트 주문 카운터" 였습니다.
그리고 이게 부끄러운 게 아니라 바이브 코딩 시대의 자연스러운 모습이라고
생각했습니다.

그럼 IDE 는 "코드 편집 도구" 가 아니라 "에이전트 조율 도구" 여야
하지 않나 — 이 질문에서 tunaFlow 가 시작됐습니다.

제가 원했던 건 이런 것들이었습니다:

- Claude / Codex / Gemini 를 한 화면에서 동시에 지휘
- 대화를 git branch 처럼 분기해 다른 접근 실험
- 에이전트끼리 토론시켜 blind cross-verification
- CLI 구독 그대로 — API 과금 추가 없이
- tmux 복붙 지옥 탈출

그렇게 나온 게 tunaFlow 입니다. Tauri 2 + React + Rust,
데스크탑 앱으로 만들었습니다.

특이한 건, 이 앱 자체가 100% Claude Code 로 작성됐다는 겁니다.
제가 한 일은 아키텍처 결정과 방향 제시뿐이고, 코드는 한 줄도
타이핑하지 않았습니다. "AI 가 AI 도구를 만든다" 는 재귀적 실험입니다.

베타 오픈:
https://github.com/hang-in/tunaFlow

아직 거친 부분 많습니다. 피드백 주시면 반영하겠습니다.
```

---

## 3) OKKY — 가볍고 실용적

**제목**: `Claude / Codex / Gemini 한 화면에서 같이 돌리는 앱 만들어봤습니다 (베타)`

```
안녕하세요.

CLI 에이전트 여러 개 돌리다가 tmux / iTerm2 복붙이 너무 많아서
아예 데스크탑 앱으로 만들어봤습니다.

주요 기능:

- Claude / Codex / Gemini / OpenCode 4개 엔진 동시 지원
- 대화 중간 브랜치 → 실험 → 요약 병합 (git 느낌)
- Roundtable — 여러 에이전트끼리 토론 후 결론
- 기존 CLI 구독 그대로 사용 (API 추가 과금 없음)
- 코드 검색용 rawq 사이드카 내장

스택: Tauri 2 + React + Rust

재미있는 거: 이 앱 코드 전체가 Claude Code 로 작성됐습니다.
저는 방향만 정하고 실제 코딩은 한 줄도 안 했어요.

베타라 아직 거친 부분 있습니다:
- macOS 만 지원 (Windows/Linux 준비 중)
- PTY 터미널 현재 작업 중
- i18n 일부 슬라이스 진행 중

Repo: https://github.com/hang-in/tunaFlow

써보시고 피드백 주시면 감사하겠습니다.
```

---

## 4) Reddit r/programming — 영문, Show & Tell

**제목**: `Show: tunaFlow — a Tauri desktop app that orchestrates CLI coding agents (Claude/Codex/Gemini), 100% AI-authored`

```
Heavy user of Claude Code / Codex / Gemini CLIs in parallel for ~8 months.
Got tired of the tmux + copy-paste dance, so I built a Tauri desktop app
that orchestrates all four in one place.

A few things ended up different from "yet another chat wrapper":

- Branch-adopt model — conversations fork at any message, the fork lives
  in a shadow DB row, only a summary merges back when adopted. git for
  dialogue, basically.
- Roundtable — multiple agents (different engines, personas, optional
  blind-mode) debate the same topic. Helps with the "agent approves its
  own code" problem.
- Engine parity — one normalized ContextPack feeds all four engines.
  No per-engine glue in the feature layer.
- CLI-first — uses your existing Claude Pro / ChatGPT Plus / Gemini
  subscriptions. No API billing added.

Stack: Tauri 2, React 18, TypeScript, Rust, SQLite (WAL + FTS5 + sqlite-vec).

Weird part — I didn't type any of the code. Architecture & review only;
Claude Code wrote every line. So it's a recursive case: the app is an
AI-orchestration tool built entirely by one of the agents it orchestrates.

Beta, macOS only. Windows/Linux pending.

https://github.com/hang-in/tunaFlow

Happy to answer architecture / parity questions.
```

---

## 5) Hacker News — Show HN, 영문, 상세

**제목**: `Show HN: tunaFlow – orchestrate multiple CLI coding agents from one desktop app`

```
Hi HN,

tunaFlow is a Tauri desktop client that runs Claude Code, Codex, Gemini,
and OpenCode CLIs side-by-side under a normalized prompt pipeline. Four
design choices drove it:

1. Engine parity — a single `build_normalized_prompt_with_budget()`
   produces the prompt sent to every engine. Lite/Standard/Full context
   tiers, auto-selected per turn.

2. Branch-adopt — conversations fork at any message; the fork lives in a
   shadow conversation, independent DB space. Adopting brings back a
   summary, not the full thread. Keeps the main thread clean through
   many experiments.

3. Roundtable (RT) — n agents (different engines, personas, optional
   blindness) debate a topic. Two modes: Sequential (each sees previous
   turns) and Deliberative (parallel, then integrator). Mainly used for
   reviewing plans the author-agent shouldn't self-approve.

4. CLI-first — subprocess to the official CLIs, no direct LLM API calls.
   Users' existing subscriptions apply, no new billing from me.

Stack: Tauri 2, React 18, TypeScript, Rust, SQLite (WAL + FTS5 +
sqlite-vec), ONNX for local embeddings.

Meta note — the codebase is 100% Claude-Code-authored. I only wrote
architecture docs and reviewed PRs. Odd artifact: an AI-orchestration
tool built entirely by one of the agents it orchestrates. I'm writing up
lessons as a dev-log series on my personal blog.

Currently beta, macOS only. Windows/Linux pending.

https://github.com/hang-in/tunaFlow

Feedback welcome, especially on the engine-parity abstraction and the
RT blindness model.
```

---

## 6) Velog / Tistory — 개인 블로그 (한국어, 긴 포스트)

**제목**: `코드를 작성하지 않는 IDE 를 만들었습니다 — tunaFlow 베타 공개`

```
8개월째 Claude Code / Codex / Gemini CLI 를 병행해서 쓰고 있습니다.
그러다 보면 자연스럽게 깨닫는 게 하나 있어요.

**VS Code 를 켜놓고 코드 편집기 화면을 보는 시간이 거의 없다** 는 거.

에디터는 사실상 "문서 뷰어" 로만 쓰고, 실제 작업은 터미널에서 에이전트에게
지시하는 거였습니다. 이게 저만의 패턴인가 하다가, 바이브 코딩 시대에
이런 사람이 꽤 될 거라는 가설을 세웠습니다.

그리고 터미널에서 여러 에이전트를 돌리는 게 정말 귀찮습니다. iTerm2 /
tmux 에서 3개 창 띄우고 복붙하고, 어느 에이전트한테 뭘 시켰는지
추적하고, 각 엔진별로 프롬프트 조금씩 다르게 다듬고... 이걸 한 화면에서
하고 싶었습니다.

그래서 만들었습니다. **tunaFlow**.

## 무엇이 달라야 했나

"단순한 CLI 래퍼는 이미 많다" 는 걸 출발점에 두고, 네 가지를 차별점으로
두었습니다.

### 1. 엔진 parity

Claude / Codex / Gemini / OpenCode 를 같은 ContextPack 규격으로 호출합니다.
엔진별 glue 코드가 feature 레이어에 없습니다.

### 2. Branch-adopt

대화 중간에서 "다른 방향 한번 실험" 이 필요할 때 git branch 처럼 분기합니다.
분기한 대화는 shadow conversation 이라는 별도 DB 공간에 살고, 메인 대화와
완전히 격리됩니다. 실험 끝나면 요약만 메인으로 가져옵니다.

git branch 쓰듯 자연스러우니 코드 수정도 과감해집니다.

### 3. Roundtable

에이전트에게 "이 코드 리뷰해줘" 하면 대부분 "좋습니다" 라고 합니다.
자기가 짠 것도, 남이 짠 것도. 사람 팀 코드 리뷰가 작동하는 이유는
리뷰어가 작성자와 다른 사람이기 때문이잖아요. 에이전트에도 같은 구조 적용.

다른 엔진, 다른 페르소나, 필요하면 blind (앞 참가자 응답을 안 보고)
상태에서 토론시킵니다. Sequential (순차) / Deliberative (병렬 + integrator)
두 모드.

### 4. CLI-first

Claude Pro / ChatGPT Plus / Gemini 유료 구독을 그대로 씁니다. tunaFlow 가
API 를 직접 호출하지 않아서 추가 과금이 없습니다. 대신 PTY / subprocess
관리가 골치지만, 구독자 입장에서 돈을 두 번 내지 않아도 되는 건 큽니다.

## 스택

Tauri 2 · React 18 · TypeScript · Rust · SQLite. ONNX 로 로컬 임베딩.

## 좀 이상한 점

**이 앱의 코드는 제가 단 한 줄도 직접 타이핑하지 않았습니다.**

아키텍처 결정, PR 리뷰, 방향 지시만 했고 구현은 전부 Claude Code 가
했습니다. "AI 도구를 AI 가 만든다" 는 재귀적 실험이기도 하고, "인간은
어디까지 방향 설정자로만 머물 수 있는가" 에 본인이 실험 대상이 된
케이스이기도 합니다.

개발 과정은 시리즈로 정리하고 있습니다:

- 01. 에이전트에게 프로세스를 줘라
- 02. Plan → Dev → Review 워크플로우 구현기
- 03. 대화를 분기한다 (Branch)
- 04. 에이전트끼리 토론시키기 (Roundtable)

(각 편은 제 블로그에 개별 게시 예정)

## 상태

- 베타 · macOS 한정 (Windows/Linux 후속)
- i18n 영/한 완결 직전 (세션 41 시점 A2-G 머지 완료)
- PTY 인앱 터미널 재작업 중 — 외부 터미널 병행 사용
- 이슈 / 피드백 환영

https://github.com/hang-in/tunaFlow
```

---

## 7) X / Twitter thread — 5 tweet

```
1/ VS Code 를 켜두고 실제 코드 편집 창은 거의 안 본다는 걸 깨달은 뒤로,
Claude / Codex / Gemini CLI 를 한 화면에서 지휘하는 데스크탑 앱을
만들었다. tunaFlow. 베타.

github.com/hang-in/tunaFlow

2/ 핵심은 4 가지.

• 4-engine parity — 동일 ContextPack 으로 Claude/Codex/Gemini/OpenCode 호출
• Branch-adopt — 대화를 git branch 처럼 분기
• Roundtable — 에이전트끼리 토론시키기
• CLI-first — 구독 그대로, API 과금 없음

3/ 재밌는 건 이 앱 자체가 100% Claude Code 로 작성됐다는 점.

나는 한 줄도 타이핑 안 했고 아키텍처·리뷰만. "AI 가 AI 도구를 만든다"
의 재귀적 실험이기도 하다.

4/ 개발기는 시리즈로 기록 중 (블로그에 순차 게시):

① 에이전트에게 프로세스를 줘라
② Plan → Dev → Review 워크플로우
③ 대화 분기 (Branch)
④ 토론시키기 (Roundtable)

5/ 베타 · macOS 한정. Windows/Linux 준비 중. PTY 터미널 재작업 중.
피드백 / 이슈 환영합니다. 🐟
```

---

## 수정 / 톤 조정 메모

- 모든 초안에 "공식 docs/posts/ 링크" 제거 (비공개 처리됨)
- 외부 블로그 게시 언급은 "제 블로그" / "개인 블로그" 로 우회
- 필요 시 데모 영상 URL / 스크린샷 GIF 링크 추가 (Disquiet / HN / Velog 권장)

## 향후 게시 체크리스트

게시 전 각 초안:
- [ ] repo URL `hang-in/tunaFlow` 맞는지 재확인
- [ ] i18n / PR 진행 상황 업데이트 (세션 번호 / 슬라이스)
- [ ] 스크린샷 / GIF 첨부 (Disquiet / Velog / HN)
- [ ] 커뮤니티별 가이드라인 확인 (HN self-promo 규칙 등)
- [ ] 반응 체크용 URL 기록 (어디 게시했는지 추적)
