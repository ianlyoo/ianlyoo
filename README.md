I build AI agent systems, evaluation harnesses, and specialized open-weight models end to end.<br>

<a href="https://dacon.io/competitions/official/236730/codeshare/14188"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/stat-scpc.dark.webp"><img alt="10th place in the Samsung SCPC AI Challenge, 2026. Opens the write-up." src="assets/stat-scpc.light.webp" width="272"></picture></a>
<picture><source media="(prefers-color-scheme: dark)" srcset="assets/stat-convenein.dark.webp"><img alt="45%+ operating efficiency gain from the automation I shipped at ConveneIn, 2026." src="assets/stat-convenein.light.webp" width="272"></picture>
<a href="https://github.com/lidge-jun/opencodex/pull/3403"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/stat-opencodex.dark.webp"><img alt="Open-source contributor to lidge-jun/opencodex, an LLM provider proxy with 19k+ stars. Opens the merged pull request." src="assets/stat-opencodex.light.webp" width="272"></picture></a>

<a href="https://github.com/ianlyoo/artemis"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-artemis.dark.webp"><img alt="Artemis: self-hosted home for AI agents, with the Artemis logo and a capture of the author's own Artemis (every name and line of text replaced by made-up ones) showing a morning report board beside chat and approval cards. App and CLI for PC and phone, 1 lead, independent judge. Opens the repository." src="assets/card-artemis.light.webp" width="416"></picture></a>
<a href="https://caseclerk.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-caseclerk.dark.webp"><img alt="CaseClerk: AI dispute desk for small PayPal sellers. Screenshot of the live demo, built for the PayPal AI Hackathon. Opens the live demo." src="assets/card-caseclerk.light.webp" width="416"></picture></a>
<a href="https://github.com/ianlyoo/investmcp"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-investmcp.dark.webp"><img alt="InvestMCP: read-only MCP server for your own accounts. 28 tools behind one auth boundary: 10 account and portfolio, 11 public data and status, 7 research. Opens the repository." src="assets/card-investmcp.light.webp" width="416"></picture></a>
<a href="https://ianlyoo.github.io/llm-eval-pipeline/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-llmeval.dark.webp"><img alt="llm-eval-pipeline: offline before and after checks for LLM and RAG changes, in four steps: synthetic QA, rule and proxy scoring, an optional LLM judge, lm-eval-harness before and after. Opens the project page." src="assets/card-llmeval.light.webp" width="416"></picture></a>
<a href="https://github.com/ianlyoo/latebris"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-latebris.dark.webp"><img alt="latebris: replays GPS, Wi-Fi and cell on Android. A preset holds a GPS position, a Wi-Fi scan list and an LTE serving cell, and Stop restores the real values. Verified on Android 14 with LSPosed 1.9.2. Apps outside the LSPosed scope keep their real Wi-Fi and cell data. Opens the repository." src="assets/card-latebris.light.webp" width="416"></picture></a>
<a href="https://github.com/ianlyoo/zoomcheck"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-zoomcheck.dark.webp"><img alt="zoomcheck: live Zoom attendance against an Excel roster, for Windows in Korean, English and Spanish. Roster upload, live participant sync, email-first name matching, and a review queue for ambiguous names only. The Pro relay holds no keys: an end-to-end encrypted bridge with P-256 ECDH and AES-256-GCM. Opens the repository." src="assets/card-zoomcheck.light.webp" width="416"></picture></a>

## Projects

- **[Culprit-9B](https://github.com/ianlyoo/culprit)**: an open-weight 9B model (Qwen3.5-9B LoRA) for multi-agent failure attribution. Given a failed LLM multi-agent run, it identifies the responsible agent, decisive failure step, and error type as JSON—scoring **81.2%** decisive-step accuracy on 400 held-out Who&When Pro runs vs. 75.2% for the best frontier model tested (74.0% vs. 64.0% on long logs >12k tokens). [Hugging Face](https://huggingface.co/ianlyoo/Culprit-9B)
- **[Artemis](https://github.com/ianlyoo/artemis)**: self-hosted home for AI agents running across PC, Mac, and mobile browsers. One lead coordinates parallel coding and research agents with an independent judge checking each result, approval cards for spending/deletes/external sends, and a feedback loop that turns rejected runs into standing lessons. The open-source release ([v0.4.2](https://github.com/ianlyoo/artemis/releases/tag/v0.4.2), Python + SQLite, local demo `artemis demo`) is extracted from the harness I run every day. [Film](https://youtu.be/RgBakPTUm2A) · [2-min demo](https://youtu.be/Boa71DiH6yY)
  - That multi-host production harness runs on a PostgreSQL 17 ledger with 6,000+ automated tests, at a ~0.35% human intervention rate across ~10,000 daily operational events.
- **[CaseClerk](https://github.com/ianlyoo/caseclerk)**: an AI agent that resolves PayPal disputes for small sellers. It reads each dispute, files evidence through PayPal's Disputes API, answers small cases before the deadline on its own, and escalates anything over the seller's limits. Built for the PayPal AI Hackathon. [Live demo](https://caseclerk.vercel.app) · [Video](https://youtu.be/Z-NBssV4bSk)
- **[InvestMCP](https://github.com/ianlyoo/investmcp)**: a read-only MCP server that lets any MCP client answer questions about brokerage and crypto-futures accounts alongside public market data and ticker research: 28 tools unified inside one process and one auth boundary.
- **[llm-eval-pipeline](https://github.com/ianlyoo/llm-eval-pipeline)**: a before/after evaluation pipeline for LLM and RAG changes: synthetic QA, rule and proxy scoring, an optional LLM judge, and lm-eval-harness. It reports only measured improvements. [Project page](https://ianlyoo.github.io/llm-eval-pipeline/)
- **[latebris](https://github.com/ianlyoo/latebris)**: an Android app that replays a saved location environment (GPS, Wi-Fi scan, and LTE cells). On stock Android it moves GPS via mock location; with Magisk and LSPosed it scopes all three signals strictly to chosen apps while keeping real values outside. Verified on Android 14 and 15 emulators with a separate probe app.
- **[zoomcheck](https://github.com/ianlyoo/zoomcheck)**: a Windows app that matches an Excel roster against live Zoom meetings (Korean, English, and Spanish), routing only ambiguous names to review, with a verified auto-updating installer and an end-to-end encrypted Zoom Pro relay (P-256 ECDH, AES-256-GCM) that handles ciphertext only. Deployed at the Korean Society of Radiology (H2 2026, 150+ concurrent doctors), cutting dedicated live-monitoring staff from 6+ to 3 alongside real-time vision tooling. [Project page](https://ianlyoo.github.io/zoomcheck/)

<details>
<summary>More work</summary>

- **[rag-ops-console](https://github.com/ianlyoo/rag-ops-console)**: a self-correcting RAG console paired with llm-eval-pipeline that grades retrieval and rewrites queries on misses. [Project page](https://ianlyoo.github.io/rag-ops-console/)
- **[GeminiContextPack](https://github.com/ianlyoo/GeminiContextPack)**: packs long text as a native PDF to reduce model input token count. [Project page](https://ianlyoo.github.io/GeminiContextPack/)
- **[Removing the Human Bottleneck Without Losing Authorship?](https://github.com/ianlyoo/authorisation-evidence-audit)**: data, rubric, and recount script for a policy-versioned audit of approval records in a multi-agent organisation (Apart Swarm Alignment Hackathon 2026, Track 4).

</details>

## Work

- **Appier** · Account Operations Intern · Dec 2026 – Present.
- **ConveneIn Co., Ltd.** · Cloud Automation Engineer (Contract) · Jul – Oct 2026. Automated invitations, scheduling, and lodging coordination for hundreds of medical-conference faculty and maintained the system in production over three months, raising department operating efficiency by 45%+. Also designed a two-stage privacy-preserving pipeline for a medical society where a local model masks sensitive patient data before a commercial model analyzes it, restarting a stalled project.
- **Freelance (SMEs)** · AI Workflow Automation Engineer · Sep 2023 – Feb 2024. Delivered workflow-automation projects for small and mid-sized businesses and built a lightweight internal ERP system.

## Education & Military Service

- **University of California, Irvine (UCI)** · B.S. in Computer Engineering, expected June 2028 · SAT 1530/1600.
- **Hanyang University** · Exchange Student, Computer Science · Spring 2024.
- **Military service** · Completed after the Hanyang exchange, before joining ConveneIn.

## Contests

- **Samsung Collegiate Programming Challenge (SCPC), AI Challenge** · 2026, solo: 10th place. [Write-up](https://dacon.io/competitions/official/236730/codeshare/14188)
- **Korea University Startup Institute × Hashed AI NATIVE Hackathon** · 2026, solo: 3rd place. Built Buy the Dip (저점매수), an MCP shopping agent powered by a quant-based demand forecasting model.
- **Build with Qwen: AutoRAG Hackathon** · 2026: Finalist, Open Source Contribution track (COEX, Seoul). My [pull request to AutoRAG](https://github.com/Marker-Inc-Korea/AutoRAG/pull/2383) takes a citation from the PDF page to the exact table cell: local code checks the cell the model proposes against the PDF's own text and the question before outlining it, and abstains otherwise.

## Open source

- Contributor to [lidge-jun/opencodex](https://github.com/lidge-jun/opencodex) (19k+★), a universal LLM provider proxy: [tool-name namespace handling in the proxy](https://github.com/lidge-jun/opencodex/pull/3403).

## Stack

Python · TypeScript · C#/.NET · Kotlin · PyTorch · LoRA/PEFT · PostgreSQL · MCP · LangGraph · RAGAS · lm-eval-harness · Next.js · SQLite · GitHub Actions

<details>
<summary>한국어</summary>

**유영인 (Youngin Lyoo)** · AI 에이전트 시스템·LLM 평가 엔지니어 · 경기 수원

**한눈에**
- 삼성 SCPC AI 챌린지 10위 (2026, 개인)
- 고려대 스타트업연구원 × Hashed AI NATIVE 해커톤 3위 (2026, 개인)
- 멀티에이전트 오류 귀인 오픈웨이트 모델 Culprit-9B 개발 (Who&When Pro 81.2%)
- 컨빈인 자동화 시스템 구축·운영으로 부서 운영 효율 45% 이상 개선
- 오픈소스 LLM 프록시 lidge-jun/opencodex (19k+★) 기여자

**프로젝트**
- **Culprit-9B**: 실패한 멀티에이전트 실행 기록에서 원인 에이전트·결정적 단계·오류 유형을 JSON으로 지목하는 Qwen3.5-9B LoRA 오픈웨이트 모델입니다. 학습에 쓰지 않은 Who&When Pro 400건에서 81.2%를 기록해 비교한 프론티어 모델 최고치(75.2%)를 앞섰습니다(12k 토큰 초과 긴 로그 74.0% vs 64.0%). [GitHub](https://github.com/ianlyoo/culprit) · [Hugging Face](https://huggingface.co/ianlyoo/Culprit-9B)
- **Artemis**: PC·맥·폰 브라우저에서 운영하는 셀프호스팅 멀티에이전트 하네스입니다. 리드 에이전트가 병렬 작업자를 지휘하고, 비용·삭제·외부 발송은 승인 카드로 제어하며, 독립 판정자의 반려를 다음 실행의 교훈으로 환류합니다. 공개 오픈소스판([v0.4.2](https://github.com/ianlyoo/artemis/releases/tag/v0.4.2), Python·SQLite, 로컬 데모 `artemis demo`)은 제가 매일 운영하는 하네스에서 단일 기기용으로 추출한 릴리스입니다. [소개 영상](https://youtu.be/RgBakPTUm2A) · [2분 시연 영상](https://youtu.be/p9mA0unU3Z0)
  - 그 실제 멀티호스트 운영 하네스는 PostgreSQL 17 원장과 6,000+ 자동 테스트로 돌아가며, 하루 ~10,000건 이벤트 기준 사람 개입률은 ~0.35%입니다.
- **CaseClerk**: 소규모 PayPal 판매자의 분쟁을 처리하는 AI 에이전트입니다. PayPal Disputes API로 증거를 제출하고, 소액 분쟁은 기한 안에 자동 대응하며 한도 초과 건만 판매자에게 올립니다. PayPal AI Hackathon 출품작입니다.
- **InvestMCP**: 증권·크립토 선물 계좌 조회, 공개 시장 데이터, 종목 리서치 도구 28개를 단일 프로세스·단일 인증 경계로 통합한 읽기 전용 MCP 서버입니다.
- **llm-eval-pipeline**: LLM·RAG 변경 전후를 합성 QA, 규칙·프록시 채점, LLM 판정, lm-eval-harness로 검증하는 오프라인 평가 파이프라인입니다.
- **latebris**: GPS·Wi-Fi·LTE 기지국 위치 환경을 재생하는 안드로이드 앱입니다. Magisk·LSPosed 환경에서 선택한 앱 내부에만 신호를 적용하고, Android 14·15 에뮬레이터에서 별도 프로브 앱으로 검증했습니다.
- **zoomcheck**: 실시간 Zoom 회의 참가자를 엑셀 명단과 대조해 애매한 이름만 검토로 보내는 윈도우 앱입니다. 한·영·스페인어 대시보드, 검증된 자동 업데이트, Zoom Pro 종단 간 암호화 릴레이(P-256 ECDH, AES-256-GCM)를 갖췄으며, 대한영상의학회(2026 하반기, 동시 150명 이상) 실운영에 실시간 비전 도구와 함께 투입해 전담 인력을 6명 이상에서 3명으로 줄였습니다.

**경력**
- **Appier** · Account Operations Intern · 2026.12 – 현재.
- **(주)컨빈인 ConveneIn** · 클라우드 자동화 엔지니어(계약직) · 2026.07 – 2026.10. 의학 컨퍼런스 교수 수백 명의 초청·일정·숙박 조율을 자동화하고 3개월간 실운영 유지보수를 맡아 부서 운영 효율을 45% 이상 높였습니다. 또한 의학회를 위해 로컬 모델이 환자 데이터를 먼저 마스킹한 뒤 상용 모델이 분석하는 2단계 파이프라인을 설계해 중단됐던 프로젝트를 재개했습니다.
- **프리랜서(중소기업)** · AI 워크플로우 자동화 엔지니어 · 2023.09 – 2024.02. 중소기업 업무 자동화 개선 프로젝트 다수를 수행하고 경량 내부 ERP 시스템을 구축했습니다.

**학력·병역**
- **UC Irvine** · Computer Engineering 학부, 2028년 6월 졸업 예정 (SAT 1530/1600)
- **한양대학교** · 컴퓨터공학 교환학생 · 2024년 1학기
- **병역** · 이행 완료 (한양대 교환학생 이후, 컨빈인 합류 전)

**대회**
- **삼성전자 대학생 프로그래밍 챌린지(SCPC) AI 챌린지** · 2026, 개인: 10위
- **고려대 스타트업연구원 × Hashed AI NATIVE 해커톤** · 2026, 개인: 3위. 퀀트 기반 수요 예측 모델을 적용한 자동화 쇼핑 에이전트 저점매수(Buy the Dip) 제작
- **Build with Qwen: AutoRAG 해커톤** · 2026: 오픈소스 기여 트랙 본선 진출 (서울 코엑스). [AutoRAG 풀 리퀘스트](https://github.com/Marker-Inc-Korea/AutoRAG/pull/2383)로 인용을 PDF 쪽에서 표의 정확한 셀까지 잇고, 모델이 제안한 셀을 PDF 원문과 질문에 맞춰 코드로 확인한 뒤에만 표시하며 확인되지 않으면 표시하지 않습니다.

</details>

[LinkedIn](https://www.linkedin.com/in/younginlyoo/)
