# V3 — 약사 유튜브 리뷰 기반 제품 추천

> 담당: 영준(AI) · 설계 확정 2026-10-28 · 기준: 레포 코드 `domain/review/**` + `docs/prompts/V3-review-product-recommendation-prompt.md` · 관련: [AI 기능 개요](약쏙-‐-AI-기능-개요), [V1](약쏙-‐-AI-V1-설문-기반-성분-추천), [V4](약쏙-‐-AI-V4-증상-입력-챗봇)

## 1. 한 줄 요약

성분 카드의 **[제품 추천 보기]**를 누르면, 약사 유튜버들이 **그 성분 때문에** 많이 추천한 제품 중 **우리 규칙으로 안전이 확인된 제품만** 최대 3개 보여준다. 리뷰는 **한 달에 한 번 미리 정리**해 두고, **요청 때는 LLM을 부르지 않는다.**

```
설문·맞춤 질문(V1·V2) → 성분 카드 [마그네슘] → [제품 추천 보기] → 제품 1~3개
```

- **회원 전용** (2026-11-01부터, 비회원은 401 + 화면에서 가입 안내)
- 제품을 팔지 않음. 화면에는 제품만 보여주고 약사·채널 이름, 리뷰 요약, 영상은 노출하지 않음

---

## 2. 확정 결정

| # | 결정 |
|---|---|
| D1 | 후보는 **리뷰에 나온 제품만**. DB에서 제품을 확정 못 한 언급은 추천 제외 + 등록 대기 |
| D2 | **a 성분 카드 = 리뷰에서 a 성분 때문에 추천된 제품**, a 점수로 순위. 라벨에 a가 있어도 a로 추천한 리뷰가 없으면 후보 아님 |
| D3 | 순위에 사용자 상황(증상)은 쓰지 않음 → 점수는 import 때 미리 계산 (증상별은 V4) |
| D4 | 화면에는 제품만: 이름, 브랜드, 이미지, 같이 든 추천 성분, 안전 경고, 공통 주의점 |
| D5 | 협찬·자사 제품 구분 없이 `is_sponsored` 하나, 0.5배 |
| D6 | 같은 약사가 여러 번 추천 = 진짜 좋아함 → `1 + log2(영상 수)` |
| D7 | 안전 판단은 기존 `RuleEngine`을 **제품의 모든 라벨 성분**에 적용 (규칙 추가 없음) |
| D8 | 데이터 반영은 월 1회 개발자가 파이프라인 실행 → SQL import (관리자 기능 없음) |
| D9 | 청크 기준은 LLM: 자막을 시간·길이로 자르지 않고 **언급마다 "누구에게·왜"(context, 200자 이내)** 정리. 자막 원문은 서버에 저장 안 함 |
| D10 | context 임베딩은 V3에서 저장만 → **V4 대화창에서 사용** |
| D11 | 기존 구조 변경 최소: 테이블은 컬럼 추가, 서버는 JdbcTemplate 읽기 전용 |

---

## 3. 데이터 준비 파이프라인 (레포 밖, 개발자 PC, 월 1회)

```
[1] 영상 정보   YouTube Data API          제목·설명란·챕터·업로드일   (yt_collect.py meta)
[2] 자막        youtube-transcript-api    시간 + 문장 (집 PC·맥 키트, 서버 IP 차단 회피)
      ↓ 둘 다 LLM에 넣음
[3] LLM 추출    gpt-5-mini Batch API (실패만 gpt-5), 프롬프트 review-extract-v3
                (2026-10-30부터 새 쇼츠는 Claude 추출, review-extract-v3-claude)
[4] 제품 확정   DSLD(해외) / 식약처 I0030(국내) / 수동(manual_products.csv, manual_picks.csv, REJECT)
                → catalog_products id, 실패면 NULL + PENDING_REVIEW → 등록 대기 리포트
[5] 임베딩      context → text-embedding-3-small (1536차원)          (embed_context.py)
[6] SQL 생성    제품 + 라벨 성분 + 언급 + ★인기 점수 계산            (make_sql.py)
                → review_import_YYYY-MM.sql (Git 금지) / 현재 AI_SETUP.sql 4), AI_SETUP_2.sql
      ↓
[서버] 개발자가 import — 트랜잭션 1개, 다시 실행해도 결과 같음, 지금까지 모은 리뷰 전체로 통째로 다시 만듦
```

**LLM이 언급마다 뽑는 필드**

| 필드 | 설명 |
|---|---|
| 제품명(한·영), 브랜드 | 해외 브랜드는 `product_name_en` 필수. 자막 오인식은 제목·설명란으로 보정 |
| `ingredients` | **그 성분 때문에 추천·비추천한 성분만** (같이 들었다고만 말한 성분 제외) |
| `stance` | RECOMMEND / NOT_RECOMMEND / NEUTRAL |
| `is_sponsored` | 협찬·자사 제품 |
| `purpose_tags` | SLEEP, FATIGUE, BONE … (현재 순위에는 안 씀) |
| `cautions` | [{category, text}], 숫자 없음, 비추천 이유는 넣지 않음 |
| `context` | "누구에게·왜" 200자 이내 — 영상에서 말한 내용만, 효능 창작·숫자 금지 |
| `start_sec`, `evidence_quote` | 검수용 (화면·레포 SQL에 넣지 않음) |

**제품 확정 개선 (2026-10-28)**: 한→영 사전 확장, `B-12`=`B12`, 브랜드 정리, DSLD 캐시 → 확정률 16% → 36%. DSLD 혼합물(Blend) 안쪽 성분까지 읽기, 단종 라벨이면 판매 중 라벨로 교체, 식약처는 4자 미만 영문 키워드 매칭 금지, `비타민B1` ≠ `비타민B12`, 여러 제품을 묶어 말한 언급은 확정하지 않음

---

## 4. 테이블 (STEP17 → 현재 `AI_SETUP.sql`)

```
                 ┌──────────────────────┐
                 │ catalog_products     │  제품 (기존 + 컬럼 추가)
                 └──────────┬───────────┘
        ┌───────────────────┼─────────────────────────┐ 1:N
        ▼                   ▼                         ▼
 product_ingredients   review_mentions          review_product_scores
 라벨 성분 (안전 필터)   언급 1건 = 1행 (+벡터)    성분 × 제품 인기 점수
```

**`catalog_products` 추가 컬럼**: `name_ko`(화면 이름), `brand`, `data_source`(DSLD/MFDS/MANUAL/SAMPLE), `external_id`, `is_active`(단종·비노출), `blocked_kr`(국내 반입 차단 성분 포함), `image_key`(S3, TODO), `updated_at`, UNIQUE(`data_source`, `external_id`)

**`product_ingredients`** (제품 1 : 성분 N): `catalog_product_id`, `ingredient_code`(24개 + **OTHER**), `ingredient_name`(라벨 원래 이름), `amount_per_day`(NULL = "들어 있음"만), `unit`, `source` — UNIQUE(제품, 코드, 이름)

**`review_mentions`** (언급 1건 = 1행)

| 컬럼 | 설명 |
|---|---|
| `video_id` + `mention_no` | UNIQUE, 재import 키 |
| `channel_id` | 약사 (점수 계산용, 화면 비노출) |
| `published_at` | 최신성 |
| `catalog_product_id` | 확정 못 하면 NULL |
| `resolve_status` | RESOLVED / PENDING_REVIEW |
| `ingredients` JSON | 추천 이유가 된 성분 |
| `stance`, `is_sponsored`, `purpose_tags`, `cautions` | |
| `context` VARCHAR(400) | "누구에게·왜" |
| `embedding` MEDIUMBLOB | float32 × 1536 (little-endian) |
| `embedding_model` | text-embedding-3-small |
| `prompt_version` | review-extract-v3 |

**`review_product_scores`** (PK = 성분, 제품 / import 때 통째로 다시 계산, 서버는 읽기만)

| 컬럼 | 설명 |
|---|---|
| `base_score` DECIMAL(8,3) | 인기 점수 |
| `recommend_channels`, `not_recommend_channels` | 동점 처리 |
| `last_published_at` | 동점 처리 |
| `common_cautions` JSON | **약사 2명 이상**이 같은 분류로 말한 주의점만 (그중 가장 짧은 문장) |
| `mention_ids` JSON | 근거 언급 |
| `computed_at` | 데이터 버전 (V4 벡터 인덱스 갱신 신호) |
| INDEX(`ingredient_code`, `base_score` DESC) | "마그네슘 상위 N개"를 한 번에 |

> 점수를 제품 테이블에 넣지 않는 이유: 제품 : 점수 = 1 : N (B 컴플렉스는 성분마다 1행), 매달 통째로 다시 만드는 데이터

**예시 행**

| ingredient_code | 제품 | base_score | 추천 약사 | 비추천 약사 | mention_ids |
|---|---|---|---|---|---|
| MAGNESIUM | 나우 마그네슘 | 3.000 | 2 | 0 | [m1, m2, m3] |
| VITAMIN_B12 | 쏜 B 컴플렉스 | 2.000 | 2 | 0 | [m6, m14] |
| VITAMIN_B6 | 쏜 B 컴플렉스 | 2.000 | 2 | 0 | [m6, m14] |

---

## 5. 점수

### 5-1. 인기 점수 `base_score` (import 때, `make_sql.py`)

```
base_score(성분, 제품) = Σ 추천 약사 [ (1 + log2 추천 영상 수) × 협찬 보정 × 최신성 ]  −  1.0 × 비추천 약사 수
```

| 항목 | 값 |
|---|---|
| 추천 약사 1명 | `1 + log2(그 약사의 추천 영상 수)` → 1편 1.0, 2편 2.0, 4편 3.0 |
| 협찬 | 그 약사의 추천 영상이 **전부** 협찬이면 × 0.5 |
| 최신성 | × 0.5^(마지막 추천 후 경과 연수 ÷ 2), 최소 0.35 (약사별) |
| 비추천 약사 | 1명당 −1.0 |
| 중립 | 0 |
| 후보 조건 | 추천 약사 ≥ 1 그리고 `base_score > 0` |

예: A(2편, 1년 전) 2 × 0.71 = 1.41 + B(1편, 전부 협찬) 0.5 − C(비추천) 1.0 = **0.91**

### 5-2. 최종 점수 (요청 때, 저장 안 함 — `ReviewProductRecommendationService.evaluate`)

```
최종 = base_score + 1.0 × 커버리지(최대 2) − 0.5 × (찾는 성분에 WARN)     (소수 셋째 자리)
```
- **커버리지**: 같은 추천 결과의 **다른 추천 성분**(제외 안 된 것)이 제품 라벨에 같이 든 수 → 응답 `alsoContains`, 화면 "추천 성분 중 비타민 B6도 함께 들어 있어요"
- 설정 기본값(`ReviewProductProperties`): `review.score.coverage-weight=1.0`, `warn-penalty=0.5`, `coverage-max=2`, `review.products.max=3`, `max-per-brand=2`, `candidates=30`

### 5-3. 동점 처리 (`ORDER`, public — V4가 재사용)
최종 점수 → 추천 약사 수 많은 순 → 마지막 추천일 최신 → 비추천 적은 순 → 경고 없는 제품 → `catalog_product_id` 작은 순

### 5-4. 개수 (`pick`)
최대 **3개**, 같은 브랜드 최대 **2개**(trim·소문자 비교, 브랜드 없으면 제한 없음), 부족하면 있는 만큼 (채워 넣지 않음)

---

## 6. 2차 안전 필터 (`ProductSafetyFilter`)

제품 **라벨 성분 전체**를 `RuleEngine.applyPost`에 넣어 판단 (사용자 조건은 추천 결과의 입력으로 다시 만듦)

| 경우 | 처리 |
|---|---|
| 라벨 성분이 비어 있음 (성분 미상) | 제외 (`unknown_ingredients`) |
| 찾는 성분 EXCLUDE | (성분 단계에서 이미 제외 → 카드 없음) |
| 찾는 성분 WARN | 경고 + 감점 0.5 |
| **같이 든 다른 성분**에 EXCLUDE·WARN | **제품 제외** (사용자가 모르고 고를 수 있어서) |
| TIMING·ADJUST·ASK | 무시 (성분 카드에 이미 표시) |
| 성분 조합 규칙(R-21 철분+칼슘, R-22 철분+아연) | 제외 사유 아님. 둘 다 제품 안 → 무시, 조건 성분이 제품 밖(같은 추천의 다른 성분·현재 섭취) → 경고만 |
| `OTHER` 성분 + 복용 약·질환 있음 | 제외 (`other_ingredient`) — 확인 못 하는 성분 |
| `OTHER` 성분 + 약·질환 없음 | 통과 (원래 "일부 성분은 확인하지 못했어요" 경고였으나 2026-11-01 제거) |
| `blocked_kr`, `is_active=0` | 후보 SQL에서 제외 |

예: 와파린 + D3/K2 제품 → 제외 / 신장 질환 + 마그네슘 제품 → 경고 / 임신 + 루테인 복합 → 제외

---

## 7. 처리 순서 (요청 때, LLM 0회)

1. 추천 결과 조회(`RecommendationConditionLoader`) → 사용자 조건 재구성: V1 `assemble(responseId)` / V2 `assembleForMember` / V4 트랙 2 `ChatInputAssembler.forSession` (**지금 프로필 기준**)
2. 요청 성분이 그 추천 결과의 items(제외 안 된 것)에 없으면 빈 목록
3. 후보: `review_product_scores JOIN catalog_products WHERE ingredient_code=? AND is_active AND NOT blocked_kr ORDER BY base_score DESC, catalog_product_id LIMIT 30`
4. 라벨 성분을 `IN` 한 번으로 일괄 조회 (N+1 없음)
5. 안전 필터 → 커버리지 → 최종 점수 → 정렬 → 브랜드 제한 → 상위 3

> "라벨에 마그네슘이 든 제품 전부"가 아니라 "약사가 **마그네슘 때문에** 추천한 제품"만 후보다.

---

## 8. API (`ReviewProductController`, 회원 전용)

`GET /api/v1/recommendations/{recommendationId}/products?ingredient=MAGNESIUM`
```json
{
  "ingredient": "MAGNESIUM",
  "products": [
    { "catalogProductId": 12, "productName": "나우 마그네슘 글리시네이트", "brand": "NOW", "imageUrl": null,
      "price": { "amount": null, "packageSize": null, "source": null, "sourceUrl": null, "checkedAt": null },
      "alsoContains": ["VITAMIN_B6"], "cautions": ["알약이 클 수 있어요"], "warnings": [] }
  ],
  "excludedCount": 1,
  "notice": "입력하신 약·질환 기준으로 주의 성분이 확인되지 않은 제품이에요. 복용 전 의사·약사와 상담하세요.",
  "message": null
}
```

`GET /api/v1/recommendations/{recommendationId}/products/availability` → `{ "MAGNESIUM": true, "VITAMIN_D": false }` (같은 필터, 화면은 true일 때만 버튼)

| 상황 | 응답 |
|---|---|
| 비회원 | 401 `E003` (`requireMember()`가 소유권 확인보다 먼저 → 존재 여부도 숨김) |
| 남의 추천·없는 id | 404 `R001` |
| ingredient 누락·잘못된 코드 | 400 |
| 0개 | `products: []` + "지금은 추천할 제품이 없어요" |
| PENDING·FAILED 추천 | 빈 목록 / availability `{}` |
| 제외 제품 | 이름 없이 개수만 (`excludedCount`) |

메트릭: `review.products.request`(Timer), `review.products.result{outcome=ok|empty|all_excluded}`, `review.safety.excluded{reason=rule|other_ingredient|unknown_ingredients, track}`

---

## 9. 데이터 규모

| 시점 | 영상 | 언급 | 확정 | 제품 | 점수 행 | 비고 |
|---|---|---|---|---|---|---|
| 설계 (10-28) | 32 | 92 | 32 | 31 | — | 추천 언급 확정 13개 |
| 10-29 (`AI_SETUP.sql`) | 60 | 227 | 103 (45%) | 87 (DSLD 82, 식약처 5) | 78 | 라벨 성분 725행, 추천 가능 성분 16종 |
| 10-30 (`AI_SETUP_2.sql`) | 73 (약사 58 + 쇼츠 15) | 249 | 131 (53%) | 98 | 92 | 제품 있는 성분 16 → 18 (밀크씨슬·글루코사민), 비약사 채널 제외 |

- 비용: 32개 영상 재추출 약 $0.10 (시험 포함 약 $0.35), 임베딩 87개 약 $0.0001, **요청 비용 0**
- 등록 대기 상위: 락토핏, 덴마크 유산균이야기, 여에스더 유산균 (국내 유산균 — 식약처 이름 중복)
- `MULTIVITAMIN` 언급 36건은 enum 밖이라 카드가 안 됨

---

## 10. 테스트

- `ProductSafetyFilterTest` 14, `ReviewProductRecommendationServiceTest` 12, `ReviewProductApiTest` 6 → 9, `GuestProductRestrictionTest` 4
- 같은 SQL 2번 import → 행 수 동일, 점수 = 파이썬 시뮬레이션 값

---

## 11. 알려진 한계·TODO

- 인기 점수는 상황을 구분하지 않음 (스트레스로 많이 추천된 마그네슘 = 수면에도 1등) → V4로 보완
- 데이터가 적어(약사 1~2명) 순위가 흔들림 → 자막 수집 확대가 우선
- 국내 제품 확정률이 낮음 → 수동 등록 의존
- `OTHER` 성분 제외 범위가 넓음: 약·질환 있는 회원에게 종합비타민·B 컴플렉스가 대부분 빠짐 (안전 우선으로 수용)
- 국내 반입 차단 목록이 멜라토닌 하나 (식약처 위해식품 목록으로 확정 필요)
- 제품 이미지 없음(S3 TODO), 관리자 제품 등록 화면 없음(`manual_products.csv` 수동)
- 단종 라벨만 있는 제품은 `is_active=false`로 빠짐
- [제품 추천 보기] 버튼이 안 보이면 대부분 그 성분의 `review_product_scores` 데이터가 없는 것 (2026-11-01 버그 원인)
- TODO: 이미지 업로드(S3), 관리자 등록, 월 1회 수집 자동화, 추천 성분 전체 한 번에 보기
