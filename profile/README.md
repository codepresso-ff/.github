<div align="center">

# 제안 Agent

**공공 교육 용역 제안서, 공고 수집부터 회고까지 Agent 13개와 사람 판단 지점으로.**

러닝메이트랩(가명) 사업 제안 업무 자동화 · RNG FDE 과정 문제 03 · 2026.11 ~ 12

### 👉 [codepressorunningmate.web.app](https://codepressorunningmate.web.app/)

</div>

---

## 왜 만들었나

비효율은 반복이 아니라 **흩어진 정보**에서 생깁니다.

| 현재 업무의 문제 | 이렇게 바꿨습니다 |
|---|---|
| 담당자 1명이 주 1~2회 공고 약 50건을 훑어봄, 우선순위 기준 없음 | 매일 08:00 자동 수집 → 적합도·우선순위로 1~3순위 추천 |
| 자격·실적·강사·커리큘럼이 여러 담당자와 문서에 흩어짐 | 기업 공통 DB(LLM Wiki) 한 곳에, 근거 원문까지 연결 |
| 초안이 다른 제안서의 매출·수강생 수·실적 숫자를 섞어 씀 | **숫자는 확정된 DB에서만** 가져오고, 제출 전 숫자 검증 |
| 신용평가 확인서·투찰 입력 누락으로 탈락 | 제출 전 고정 검수 항목 + 마감 D-3·D-1 재점검 |
| 결과가 다음 제안에 반영되지 않음 | 개찰 결과 자동 조회 → 회고 DB → 다음 제안서 차별화 후보 |

> 숫자는 만들지 않고, 확정된 DB에서 가져옵니다. 결정은 사람이 합니다.

---

## 한 흐름: STEP 00 ~ 07

```mermaid
flowchart TB
  S0[(STEP 00 · 기업 공통 DB<br/>LLM Wiki)]
  subgraph PRE[결정 전 · 매일 자동]
    direction LR
    S1[STEP 01<br/>공고 선별<br/>A01·A12·A13] --> S2[STEP 02<br/>자격 검토<br/>A02·A03] --> S3[STEP 03<br/>RFP 분석<br/>A04]
  end
  D{{대표 · 매니저<br/>참여 결정}}
  subgraph POST[결정 후 · 팀별 작성]
    direction LR
    S4[STEP 04<br/>작성 · 통합<br/>A05~A08] --> S5[STEP 05<br/>숫자 검증<br/>A09] --> S6[STEP 06<br/>제출 검수<br/>A10] --> S7[STEP 07<br/>회고<br/>A11]
  end
  S0 -. 확정 값만 .-> PRE
  PRE --> D --> POST
  S0 -. 확정 값만 .-> POST
  POST -. 회고 DB .-> S0
```

| STEP | Agent | 하는 일 | 사람이 정하는 곳 |
|---|---|---|---|
| 00 | 기업 공통 DB | 회사 자료를 고정·누적·갱신 성격대로 위키에 저장, 원문 청크까지 추적 | 값 충돌 확정 |
| 01 | A01 공고 수집 · A12 직접 추가 · A13 낙찰 이력 | 나라장터 매일 수집, 적합도·우선순위, 링크로 공고 추가, 비슷한 사업 낙찰 결과 | |
| 02 | A02 문서 변환 · A03 자격 검토 | HWP·HWPX·PDF·DOCX·XLSX → Markdown, 참가자격·제출서류 검토표 | |
| 03 | A04 RFP 분석 | 평가기준표 검산, 요구사항·발주처 연락처·질의 마감, 공고 요약 | **참여 결정** |
| 04 | A05 커리큘럼 · A06 증빙·서류 · A07 제안서 작성+질의 · A08 통합 | 팀별 카드로 나눠 쓰고 확정본만 통합 | **차별화 방향** · 발주처 전화 |
| 05 | A09 수치 검증 | 제안서 숫자를 회사 DB와 하나씩 대조 | |
| 06 | A10 제출 검수 | 서류 누락·파일 규격·대표 숫자 확인 | **최종 승인** |
| 07 | A11 회고 | 개찰 결과·점수 차 분석, 회고 DB | |

**우선순위** = 적합도 × 60% + 결정 시급도 × 25% + 예산 규모 × 15% (적합도 80점 이상만 추천, 계산식을 공고마다 화면에 표시)

---

## 시스템 구성

```mermaid
flowchart TB
  subgraph SRC[원천]
    G2B[나라장터 Open API<br/>공고 · 첨부 · 낙찰]
    DOCS[회사 자료<br/>HWP · PDF · DOCX]
  end
  subgraph BE["backend (Python)"]
    AG[Agent A01~A13<br/>매일 08:00 systemd / 작업 스케줄러]
    DB[(SQLite<br/>proposal.db)]
    SYNC[firestore_sync<br/>바뀐 문서만 업로드]
  end
  subgraph WK["wiki (Markdown + git)"]
    WIKI[(LLM Wiki<br/>98쪽 · 각주 407)]
  end
  subgraph FB[Firebase]
    FS[(Firestore<br/>화면용 사본)]
    HOST[Hosting<br/>front]
  end
  G2B --> AG --> DB --> SYNC --> FS
  DOCS --> WIKI -->|확정 값 fact:ID| AG
  FS <--> HOST
  USER([대표 · 매니저 · 팀장]) --> HOST
  HOST -->|결정 · 업무 입력| FS -->|다음 실행에 반영| AG
```

| 구분 | 내용 |
|---|---|
| 문서 변환 | **LLM 호출 0회.** olefile(HWP) · ZIP XML(HWPX, 병합 셀 복원) · pdfplumber · python-docx · openpyxl, SHA-256로 같은 파일 건너뜀 |
| 위키 형상관리 | 새 문서는 diff로 제안 → 사람이 승인해야 적용 → 커밋 · 푸시. log.md는 추가만, 페이지는 삭제 대신 폐기 표시 |
| 웹앱 | Firebase Hosting + Firestore(`proposal_` 접두어로 분리). 접속 1회 약 100건 읽기 → 무료 한도로 하루 약 500회 |
| 보안 | 인증키 · 원본 자료 커밋 차단(pre-commit), 대외비 원문은 화면 배포에서 제외, 검색 노출 차단(noindex) |

---

## 저장소

| 저장소 | 내용 |
|---|---|
| [backend](https://github.com/codepresso-ff/backend) | Agent A01~A13 (Python), 매일 실행 스크립트, Firestore 동기화, 테스트 |
| [front](https://github.com/codepresso-ff/front) | 제안 데스크 웹앱 (홈 · 공고 · 제안 진행 · 자료 DB), Firebase Hosting |
| [wiki](https://github.com/codepresso-ff/wiki) | 기업 공통 DB(LLM Wiki), 변환 · 청크 · 검사 스크립트 |

---

## 성과

| Agent | 위키 페이지 | 테스트 | 숫자 오류 검출 |
|:---:|:---:|:---:|:---:|
| **13개** · STEP 01~07 전 구간 | **98쪽** · 각주 407 · 검사 문제 0 | **43개 통과** | **9종 9/9** |

## 팀

| | 맡은 일 |
|---|---|
| **차봉준** · STEP 00 | LLM Wiki · 근거 등급 · 정합성 관리 체계, Firebase 시스템 설계 · 자료 DB 화면 |
| **이민지** · STEP 01 ~ 07 | 요구사항 도출 · 제안 데스크 IA · 업무 규칙, Claude Code 협업 구현 · 실제 공고로 검증 |

<sub>러닝메이트랩은 가명입니다.</sub>
