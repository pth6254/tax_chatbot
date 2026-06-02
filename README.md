# Tax Chat (Streamlit) — n8n 세무 AI 챗봇

대한민국 세무 법령 문서를 RAG(Retrieval-Augmented Generation) 기반으로 검색하고 답변하는 n8n 자동화 워크플로우입니다.

---

## 전체 구성 개요

두 개의 독립 파이프라인으로 구성됩니다.

| 파이프라인 | 역할 |
|---|---|
| 문서 업로드 파이프라인 | PDF 세무 문서를 벡터 DB에 저장 |
| 채팅 파이프라인 | 사용자 질문에 대해 RAG + 웹 검색으로 답변 |

---

## 파이프라인 1 — 문서 업로드 & 인덱싱

```
파일업로드 (Webhook)
  → 파일 추출기 (PDF → 텍스트)
  → 파일 제목 내용 분류기 (파일명·텍스트 분리)
  → AI 분류기 (카테고리·세목 분류)
      ├── 분류 AI 모델 (GPT-5.2)
      └── 분류 답변 구조화 (Structured Output)
  → Supabase 문서 저장소 (벡터 저장)
      ├── 문서 불러오기 (메타데이터 포함 로딩)
      ├── Recursive Character Text Splitter (청크 분할, overlap 100)
      └── RAG 저장 임베딩 (OpenAI Embeddings)
```

### 주요 노드 설명

| 노드 | 타입 | 역할 |
|---|---|---|
| 파일업로드 | Webhook (`/file_upload`) | PDF 파일 수신 |
| 파일 추출기 | Extract from File | PDF → 텍스트 변환 |
| 파일 제목 내용 분류기 | Set | 파일명(`source`)과 본문(`text`) 분리 |
| AI 분류기 | LangChain Agent | GPT-5.2로 문서 성격·세목 분류 |
| 분류 답변 구조화 | Structured Output Parser | `category`, `law_name` JSON 추출 |
| Supabase 문서 저장소 | Vector Store (insert) | `documents` 테이블에 임베딩 저장 |

### 문서 분류 기준

- **category** (문서 성격): `법령` / `시행령` / `시행규칙` / `집행기준` / `기타`
- **law_name** (세목명): `소득세법`, `부가가치세법`, `법인세법`, `상속세및증여세법`, `지방세법` 등 / 특정 불가 시 `공통`

분류 결과는 Supabase 벡터 저장 시 메타데이터로 함께 저장되어 이후 필터링 검색에 활용됩니다.

---

## 파이프라인 2 — 채팅 질의응답

```
Chat Trigger (Webhook POST /chat)
  → 질문 추출
  → 메타 데이터 필터링 판단 (세목 식별)
      ├── OpenAI 메타데이터 필터링 (GPT-4.1-mini)
      └── 메타데이터 필터링 구조화 (Structured Output)
  → 자료 검색기 (RAG Agent)
      ├── OpenAI RAG 데이터 (GPT-5.2)
      ├── 문서 조회기 (Supabase Vector Store, Top-K=10, 메타데이터 필터)
      │     └── RAG 조회 임베딩 (OpenAI Embeddings)
      └── Postgres Chat Memory (chat_logs, 대화 3턴 유지)
  → 웹 검색기 (Gap Analysis Agent)
      ├── OpenAI 웹 검색 (GPT-5.2)
      ├── Tavily Search (advanced depth)
      └── Postgres Chat Memory (공유)
  → 최종 답변 요약기 (Synthesis Agent)
      ├── OpenAI 답변 요약 (GPT-4.1-mini)
      └── Postgres Chat Memory (공유)
  → Respond to Webhook (JSON 반환)
```

### 주요 노드 설명

| 노드 | 모델 | 역할 |
|---|---|---|
| 메타 데이터 필터링 판단 | GPT-4.1-mini | 질문에서 관련 세목 추출 (소득세법, 부가가치세법 등 / 불명확 시 ALL) |
| 자료 검색기 | GPT-5.2 | 세무 전문가 역할로 벡터 DB 검색 후 1차 답변 생성 |
| 문서 조회기 | Supabase Vector Store | law_name 메타데이터 필터로 상위 10개 청크 검색 |
| 웹 검색기 | GPT-5.2 | 1차 답변의 정보 결손을 분석해 Tavily 검색 쿼리 생성 및 보완 |
| 최종 답변 요약기 | GPT-4.1-mini | 내부 DB 결과 + 웹 검색 결과 통합 후 최종 답변 합성 |
| Postgres Chat Memory | PostgreSQL | `chat_logs` 테이블에 대화 이력 저장 (3턴 컨텍스트) |

### 답변 생성 전략 (3단계)

1. **자료 검색기**: 벡터 DB에서 세목 필터링 후 관련 법령·조문 검색 → 세법 일반 원칙 기반 1차 답변 작성
2. **웹 검색기**: 1차 답변의 모호한 부분·근거 부족 항목 식별 → Tavily로 국세청(`nts.go.kr`), 법제처(`law.go.kr`), 기재부(`moef.go.kr`) 우선 검색
3. **최종 답변 요약기**: 내부 DB 결과(우선) + 웹 검색 보완 → 구조화된 최종 답변 반환

### 최종 답변 형식

```
1. 💡 결론 요약
2. 📖 상세 내용
3. ⚖️ 법적 근거 및 상세 결과
4. 👤 맞춤형 조언 (대화 이력 기반)
```

---

## 사용 기술 스택

| 구분 | 서비스 | 용도 |
|---|---|---|
| LLM | GPT-5.2 | 문서 분류, RAG 검색, 웹 검색 에이전트 |
| LLM | GPT-4.1-mini | 메타데이터 필터링, 최종 답변 합성 |
| Embedding | OpenAI Embeddings | 문서 저장 및 검색 시 벡터 변환 |
| Vector DB | Supabase (`documents` 테이블) | 세무 문서 임베딩 저장 및 유사도 검색 |
| Memory DB | Supabase PostgreSQL (`chat_logs` 테이블) | 대화 이력 저장 |
| 웹 검색 | Tavily API | 최신 세법 유권해석·판례 보강 검색 |
| 워크플로우 | n8n | 전체 파이프라인 자동화 |
| 프론트엔드 | Streamlit | 챗봇 UI |

---

## API 엔드포인트

| 엔드포인트 | 메서드 | 용도 |
|---|---|---|
| `/webhook/file_upload` | POST | PDF 문서 업로드 및 인덱싱 |
| `/webhook/chat` | POST | 세무 질의응답 |

### 채팅 요청 Body 예시

```json
{
  "userId": "user_001",
  "name": "홍길동",
  "query": "부가세법 시행령에서 간이과세자 기준 알려줘"
}
```

### 채팅 응답 예시

```json
{
  "output": "## 1. 💡 결론 요약\n간이과세자 기준은 직전 연도 공급대가 합계액이 1억 400만원 미만인 개인사업자입니다.\n..."
}
```

---

## 필수 자격증명 (n8n Credentials)

| 자격증명명 | 종류 | 필요 노드 |
|---|---|---|
| OpenAI Account | OpenAI API Key | 분류 AI 모델, RAG 임베딩, 자료 검색기 등 |
| Supabase account | Supabase API | 문서 저장소, 문서 조회기 |
| Supabase Connection DB account | PostgreSQL | Postgres Chat Memory |
| Tavily account | HTTP Bearer Auth | Tavily Search |

---

## Supabase 테이블 구성

### `documents` 테이블 (Vector Store)

세무 법령 문서가 청크 단위로 저장되며, 각 청크에 아래 메타데이터가 포함됩니다.

| 메타데이터 필드 | 설명 | 예시 |
|---|---|---|
| `source` | 원본 파일명 | `소득세법_시행령.pdf` |
| `law_name` | 세목명 | `소득세법` |
| `category` | 문서 성격 | `시행령` |

### `chat_logs` 테이블 (Memory)

사용자별 대화 이력이 저장됩니다. `userId`를 세션 키로 사용하며, 최근 3턴의 대화를 컨텍스트로 유지합니다.
