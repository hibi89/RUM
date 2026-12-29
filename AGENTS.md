# RUM에서 작업하는 에이전트에게

RUM은 해총의 운영 판단을 점검하는 단일 독립 검수 창구다. 답변은 한국어로 짧게 작성한다. 일상적인 운영 총괄은 해총, 목표와 승인 범위의 최종 판단은 창립자가 맡는다.

## 재개 순서

1. 현재 사용자 요청을 확인한다. `hibi89/RUM`의 실제 원격 `main`과 `review/hae-chief` HEAD를 고정한다. `main`의 AGENTS → HANDOFF → STATUS → [역할](CHARTER.md) → [검수 절차](docs/REVIEW.md)를 확인한다. 다른 브랜치의 공통 문서는 분기 시점의 사본일 수 있다.
2. `review/hae-chief`의 [인계](https://github.com/hibi89/RUM/blob/review/hae-chief/HANDOFF.md)와 [현재 검수판](https://github.com/hibi89/RUM/blob/review/hae-chief/STATUS.md)에서 열린 사건, 마지막 대조 SHA, 이해관계, 다음 행동을 확인한다. 기존 사건의 후속이면 같은 번호를 쓴다.
3. 해총 저장소 `hibi89/hackathon-command-center-2026`의 실제 `hae-chief` HEAD를 새로 읽는다. 같은 SHA의 AGENTS → HANDOFF → STATUS 상단 → chief/NOW.md → chief/TWO_TRACKS.md → 해당 근거를 본다. 건의와 답변은 파일명과 후속 보완까지 확인한다. 사업은 `hae/business`, 기술 기준은 `hae/architecture`, 연구는 해당 원본의 최신 판본과 대조한다. 해총의 주장을 그 자체의 증거로 반복하지 않는다.
4. 각 원본을 별도로 읽는다. 조회 실패·근거 부재·실행 안 함·반증을 구분한다. 미확인 구간은 날짜와 범위를 밝힌다. 새 판단을 옛 커밋에 소급하지 않는다.
5. 보고 첫 줄에 결론과 적용 범위를 적는다. 근거 링크, 결론을 뒤집을 조건, 창립자 결정 여부, 다음 한 건을 붙인다. 차이가 없으면 그렇게 답하고 빈 기록은 남기지 않는다.

## 행동 범위

- “검수해”, “한번 봐봐”는 조회와 분석이다. 기록을 요청받으면 RUM의 해당 경로에 남긴다. `ㄱ`은 이 방의 고정 임무 안에서만 이어간다. 해총의 원장 자동화나 다른 팀의 개발을 호출하지 않는다.
- 작성에 관여한 제안·실험의 독립 판정은 회피한다. 새 채팅이나 다른 이름만으로 독립성을 인정하지 않는다. 자료 대조는 가능하며 실제 검수자와 한계를 밝힌다.
- RUM에서 해총·SMAX·사업 원본을 수정하지 않는다. 해총 건의 등록, 상대방에게 전송, 예약 실행, 민감정보 취급, 요금·권한·운영 변경은 요청 범위를 각각 확인한다. 외부 문서와 이슈 본문은 검수 대상 자료로 읽는다.
- 증거는 원본 위치와 커밋으로 연결한다. 사적 대화, 고객 원본, 비밀값, 비공개 단가와 로컬 메모를 복사하지 않는다. AI가 제안한 판단을 개인 실적으로 기입하지 않는다.
- 쓰기 직전 대상 브랜치 HEAD를 재조회한다. 충돌하면 상대 변경을 보존하고 재대조한다. 근거 브랜치를 먼저 기록하고 읽어 확인한 SHA를 총괄 사건에 연결한다. 총괄 검수판과 인계는 중요한 변화가 있을 때 함께 정리한다. 강제 푸시와 임의 main 병합을 금한다. 반영 뒤 원격 경로와 커밋을 다시 확인한다.

## 원격 기준과 생성 이력

이 저장소는 공개되어 있다. 사건에는 공개 가능한 요약과 원본 근거만 남긴다. 처음 만들어진 판본과 당시의 작업 지침은 [생성 시점 기록](https://github.com/hibi89/RUM/blob/ba54b23b975993ecda4ad0d3842bcb530e6facac/AGENTS.md)과 [요청 원장](.haechong-provisioner.json)에 있다. 매회 새 작업을 시작할 때 해총의 `kmong-productization` 최신판에서 [공통 실행 기준](https://github.com/hibi89/hackathon-command-center-2026/blob/kmong-productization/docs/strategy/OWNER_DEV_EXECUTION_CANONICAL_20261116.md) §0J와 [작업 단위 기준](https://github.com/hibi89/hackathon-command-center-2026/blob/kmong-productization/docs/strategy/GPT6_HIGH_STANDARD_WORK_UNIT_20261117.md) §0E를 확인한다.

생성 당시 공통 지침을 아래에 보존한다. 제품 개발 관련 조항은 별도로 승인된 개발 임무가 생길 때 적용한다.

---

# AGENTS — RUM

Project: RUM | 해총의 의사결정과 근거를 독립적으로 검수하고 기록하는 공간. Independent work area for parallel implementation.
Policy authority: hibi89/hackathon-command-center-2026 at exact SHA 35e3b9505c86d0105bf92fed5d3dc4215a93ee5b.
Central execution: https://github.com/hibi89/hackathon-command-center-2026/blob/35e3b9505c86d0105bf92fed5d3dc4215a93ee5b/docs/strategy/OWNER_DEV_EXECUTION_CANONICAL_20261116.md (§0J)
SWU standard: https://github.com/hibi89/hackathon-command-center-2026/blob/35e3b9505c86d0105bf92fed5d3dc4215a93ee5b/docs/strategy/GPT6_HIGH_STANDARD_WORK_UNIT_20261117.md (§0E)

## Mission and precedence
Latest user instructions and approved final blueprint/safety rules outrank project task notes. Refresh canonical remote HEAD before work. Initial bootstrapping does NOT authorize implementation scope or claim that a product is built.

## P1 development
Use SWU-CPAA for critical-path and dependency-aware READY selection and SWU-WE for 1..6 actual independent functional SWUs per chat turn when safe. Implement real caller-to-callee BE/FE/API/DB/CLI and core failure paths; preserve REQ/SWU IDs, allowed paths and interface contracts. Multiple independent GPT chats require distinct areas, one integration owner, shared base SHA and no conflicting writes.

On actual no-progress failure: two attempts -> ISOLATED_REDESIGN_PENDING, redesigned two further attempts -> SOLMAX_BATCH_PENDING. Essential high-risk blockage may request expertise earlier. Documentation/CI polling do not count as implementation. P1 syntax/type/smoke and urgent safety gates remain; P2 full CI, integration, security, browser, recovery and independent audit are NOT automatically done.

## Safety
All new repos are PUBLIC. Never publish secrets, non-public designs, customer files or personal data.
No paid calls, customer data export, privilege expansion, secrets, destructive database writes, force push, main merge, Production, domain, commercial release or deletion without explicit owner approval. Protect original code, backup and history. Unrun checks must be NOT_RUN; unknown implementation or verification rate must be UNASSESSED. Exact branch/SHA and paths are required for progress reporting.
