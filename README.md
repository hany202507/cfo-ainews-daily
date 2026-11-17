# CFO AI Daily

매일 KST 07:00에 AI·CFO·재무 채용 동향을 한국어 다이제스트(10개 항목, 2–3개 카테고리)로
Slack에 자동 발송하는 에이전트.

전체 명세: [`cfo-ai-daily-spec.md`](./cfo-ai-daily-spec.md)
운영 가이드: [`CLAUDE.md`](./CLAUDE.md)

> **공인회계사 박상정(Hany)이 만들고 계속 고쳐요([만든 사람](#만든-사람)).** 써 보다 막히면 재무 · 회계 · 세무 실무자 1,200명 넘게 모인 카카오톡 [재무 AI 오픈채팅방](https://open.kakao.com/o/gAUK185h)에서 물어보세요. 재무 업무를 AI 로 자동화하는 과정은 유튜브 [AI CFO Lab](https://www.youtube.com/@AICFOLab)에 올려요. 강의 · 기업 교육 문의는 [hello@kernelspace.io](mailto:hello@kernelspace.io) 로 보내 주세요.

## 빠른 시작

```bash
# 1) 의존성 설치 (Python 3.12+)
pip install -e ".[dev]"

# 2) 환경변수 설정
export SLACK_BOT_TOKEN="xoxb-..."
export SLACK_CHANNEL_ID="C..."
export ANTHROPIC_API_KEY="sk-ant-..."

# 3) 발송 없이 미리보기
python -m scripts.main --dry-run

# 4) 실제 발송
python -m scripts.main
```

## 일시 정지 / 재개

```bash
# 정지 — 다음 cron부터 발송 스킵
touch PAUSE && git add PAUSE && git commit -m "pause" && git push

# 재개
rm PAUSE && git commit -am "resume" && git push
```

## 테스트 / 린트

```bash
pytest tests/ -q
ruff check . && black --check .
```

## 아키텍처

GitHub Actions cron(22:00 UTC = KST 07:00) → `scripts/main.py` →
RSS fetch(PAR:10) → dedupe → LLM curate(BATCH:1) → 조건부 fact-check(PAR:3) →
Slack 발송 → 상태 영속화(git push).

LLM 호출은 큐레이션 1회 + 조건부 사실확인 N회. 나머지는 결정론적 코드.

## 만든 사람

**박상정(Hany), 공인회계사.** 회계 실무를 하면서 재무 업무를 AI 에이전트로 자동화하고, 그 방법을 강의해요.

- **주식회사 커널스페이스 대표.** 결산 · 부가세 · 원천세 · 세법자문을 하는 AI ERP [Gridie](https://gridie.ai) 를 만들어 운영해요.
- **한국공인회계사회 AI 자문위원.** 전에는 KPMG 와 법무법인 세종에서 일했어요.
- **강의.** 한국공인회계사회 실전AI활용 부트캠프, 세종대 AI 재무분석 실전캠프, 패스트캠퍼스 「재무/회계 실무자를 위한 AI 업무자동화」. 실무자를 위한 AI 강의는 [Kernelacademy](https://kernelacademy.io) 에서 열어요.
- **공개 스킬.** 법인세 · 부가세 · 원천세 · 현금흐름표 · 감사 실무 스킬은 [finance-ai-skills](https://github.com/hany202507/finance-ai-skills) 에 있어요.

### 커뮤니티 · 유튜브 · 문의

- **카카오톡 오픈채팅 [「재무•회계•세무 전문가의 AI성장기」](https://open.kakao.com/o/gAUK185h).** 재무 · 회계 · 세무 실무자 1,200명 넘게 모인 재무 AI 커뮤니티예요. AI 를 실무에 쓴 사례와 질문을 나눠요. 유튜브 편마다 쓴 설계서도 이 방에 올려요.
- **유튜브 [AI CFO Lab](https://www.youtube.com/@AICFOLab).** 회계사가 Claude 로 회사 장부 프로그램을 만들고 세금 신고를 자동화하는 과정을 보여 드려요. 통합고용세액공제 · 경정청구 검토 · 양도세 · 원천세 신고 자동화 편이 올라가 있어요.
- **메일 [hello@kernelspace.io](mailto:hello@kernelspace.io).** 강의 · 기업 교육 · 협업 문의를 받아요.

## 라이선스

MIT
