# EcoSort (분리배출 맵) — PRD 및 변경 이력 관리

## 1. 현재 버전 PRD (Product Requirements Document — v2.1.0)

### 1.1 제품 개요
- **제품명:** EcoSort (분리배출 맵 2.0)
- **목표:** 일상생활에서 발생하는 폐기물의 재질별 배출 기준과 실제 오염도(잔여물·착색 정도)에 따른 세척 가이드를 제공하여 올바른 분리배출 및 재활용률 제고를 지원하는 모바일 퍼스트 웹 서비스
- **타깃 환경:** 모바일 뷰포트(`max-width: 390px` 모바일 셸 UI) 기반 반응형 웹 애플리케이션

### 1.2 핵심 기능 요구사항
- **통합 검색 및 카테고리 탐색 (`page-home`, `page-list`):** 품목명·키워드 실시간 검색 및 4대 핵심 카테고리(`배달용기/플라스틱`, `투명/유색 페트병`, `종이/택배상자`, `비닐/일반쓰레기`) 필터링
- **AI 카메라 스캐너 시뮬레이터 (`openCameraModal`):** 폐기물 촬영 및 인식 시뮬레이션을 통한 품목 자동 식별과 오염 상태 기반 상세 페이지 연동
- **오염도 3단계 진단 및 맞춤 세척 가이드 (`page-detail`, `selectPollutionLevel`):**
  - **Level 1 (양호, 오염 약 5% 이하):** 흐르는 물 가벼운 세척(약 0.5L) 후 재활용 분리수거함 배출
  - **Level 2 (보통, 기름기·착색 약 30~40%):** 주방세제 1~2펌프 및 미온수 세척(약 1.5L), 햇빛 건조 등 맞춤 세척 가이드 제공 후 재활용 배출
  - **Level 3 (심함, 오염·착색 약 70% 이상):** 재활용 불가(`canRecycle: false`) 판정 및 물·세제 낭비 방지를 위한 종량제 봉투(일반쓰레기) 배출 전환 안내
- **4단계 기본 배출 프로세스 & 예외 규칙:** `1. 비운다` → `2. 헹군다` → `3. 분리한다` → `4. 섞지않는다` 절차 및 세척 불가 오염물 일반쓰레기 전환 기준(`fallbackRule`) 명시
- **내 보관함 관리 (`page-my`):** `localStorage` 기반 북마크(즐겨찾기) 및 최근 조회 이력 영속 저장, 탭 전환, 개별/전체 삭제, 빈 상태(Empty State) UI 지원

---

## 2. 변경 이력 관리 (Changelog)

| 버전 | 일자 | 주요 변경 내용 |
| :--- | :--- | :--- |
| **v2.1.0** | 2026-11-16 | • `README.md` 문서 구조 개편 (PRD·변경 이력 상단 배치 및 기능우선순위, MVP, 사이트맵, Userflow, 데이터 정리, 생성형 AI 도구 섹션 반영)<br>• 루트 디렉토리 정리(`index.html`, `README.md`만 루트 유지, 리소스 하위 디렉토리 격리) |
| **v2.0.1** | 2026-11-16 | • 프로젝트 폴더 구조 재편 (`css/style.css`, `js/app.js`, `data/`, `pages/` 분리)<br>• `index.html` 내부 CSS/JS 참조 경로 동기화 |
| **v2.0.0** | 2026-02 | • `분리배출 맵 2.0` (`pages/ecosort_web_app.html`, `pages/ecosort_wireframe_updated.html`) 고도화<br>• 오염도 3단계(Level 1~3) 세척 가이드, AI 카메라 스캐너 모달, `localStorage` 기반 내 보관함 구현<br>• 300개 품목별 세척·배출 데이터셋(`data/ecosort_items_300.json`) 구축 |
| **v1.0.0** | 2026-02 | • 초기 와이어프레임 MVP(`index.html`, `css/style.css`, `js/app.js`, `data/items.json`) 제작<br>• 모바일 셸(`390x844`) 기반 4개 핵심 화면(홈, 목록, 상세, 내 보관함) 화면 전환 구현 |

---

## 3. 기능우선순위

| 우선순위 | 구분 | 기능명 | 설명 및 선정 사유 |
| :--- | :--- | :--- | :--- |
| **P0 (최우선)** | 핵심 가치 | **오염도 3단계(Level 1~3) 맞춤 세척 및 배출 판정** | 단순 재질 안내를 넘어 실제 오염 상태별 세척법과 재활용 가능 여부(`canRecycle`)를 판정하는 서비스의 핵심 차별화 기능 |
| **P0 (최우선)** | 핵심 탐색 | **품목 검색 및 4대 카테고리 필터링** | 사용자가 배출할 품목을 즉각 조회할 수 있는 필수 진입 경로 |
| **P1 (높음)** | 가이드 UX | **4단계 기본 배출 프로세스 & 예외 규칙(Fallback) 안내** | 비우기·헹구기·분리하기·섞지않기 표준 절차와 종량제 전환 기준 명확화 |
| **P1 (높음)** | 편의 기능 | **내 보관함 (북마크 & 최근 조회 이력)** | 자주 헷갈리는 배달용기·페트병 등을 `localStorage`에 저장하여 재검색 비용 절감 |
| **P2 (보통)** | 확장 UX | **AI 카메라 스캐너 시뮬레이터 모달** | 사진 촬영 기반 자동 인식 UX 검증 및 상세 가이드 직행 동선 제공 |

---

## 4. MVP (Minimum Viable Product)

### 4.1 MVP 범위 정의
- **목표:** 별도 백엔드 서버 없이 정적 웹 환경(`HTML5`, `Tailwind CSS`, `Vanilla JS`, `JSON`)만으로 핵심 사용자 여정(탐색 → 오염도 진단 → 배출 방법 확인 → 보관함 저장)을 완결성 있게 검증
- **포함 기능 (In-Scope):**
  1. 모바일 프레임(`390x844`) 기반 SPA형 4개 핵심 뷰(`홈`, `목록/검색`, `상세 2.0`, `내 보관함`) 전환
  2. `ecosort_items_300.json` 기반 300개 품목 키워드 검색 및 4개 카테고리 필터링
  3. 품목별 오염도 Level 1 / Level 2 / Level 3 탭 전환에 따른 세제량·물 사용량·세척 팁·최종 배출처(`플라스틱 수거함` vs `종량제 봉투`) 동적 렌더링
  4. `localStorage`를 활용한 북마크 추가/해제, 최근 본 항목 자동 기록, 전체 비우기 및 빈 상태(Empty State) 토글
  5. AI 카메라 스캔 시뮬레이터 모달을 통한 샘플 품목 인식 체험
- **제외 기능 (Out-of-Scope):** 실제 비전 AI 추론 서버 연동, 회원가입/로그인 인증, 지자체별 수거 요일 알림 푸시

---

## 5. 사이트맵 (Sitemap)

```text
EcoSort (분리배출 맵)
├── 1. 홈 (page-home)
│   ├── 통합 검색바 (키워드 입력 후 목록 페이지 연동)
│   ├── AI 카메라 스캐너 모달 (camera-modal: 촬영 시뮬레이션 및 인식 결과 실행)
│   └── 4대 주요 카테고리 바로가기 (배달용기/플라스틱, 투명/유색 페트병, 종이/택배상자, 비닐/일반쓰레기)
├── 2. 검색 및 AI 분석 결과 목록 (page-list)
│   ├── AI 분석 결과 배너 (스캔 직후 감지 품목 요약 및 상세 바로가기)
│   ├── 실시간 검색창 & 카테고리 필터 칩 & 필터 초기화
│   └── 필터링된 분리배출 품목 카드 리스트 (300종 데이터 연동)
├── 3. 배출 가이드 상세 2.0 (page-detail)
│   ├── 품목 기본 정보 (품목명, 카테고리, 재질, 북마크 저장 버튼)
│   ├── 4단계 기본 배출 프로세스 (1. 비운다 → 2. 헹군다 → 3. 분리한다 → 4. 섞지않는다)
│   ├── 오염도 3단계 진단 탭 (Level 1 양호 / Level 2 보통 / Level 3 심함)
│   │   └── 단계별 상세 지표 (오염 상태 설명, 재활용 가능 배지, 권장 세제, 물 사용량, 세척 팁, 최종 배출처)
│   └── 예외 처리 규칙 안내 (Fallback Rule: 세척 불가 오염물 종량제 배출 기준)
└── 4. 내 보관함 (page-my)
    ├── 보관함 서브 탭 (북마크 목록 / 최근 조회 이력)
    ├── 저장된 품목 리스트 (상세 이동, 개별 삭제, 전체 비우기)
    └── 빈 상태 안내 뷰 (Empty State: 저장 항목 없을 시 탐색 유도)
```

---

## 6. Userflow

```text
[서비스 진입: 홈 (page-home)]
       │
       ├──▶ (경로 A: 직접 검색) 검색어 입력 ──────────────────────┐
       ├──▶ (경로 B: 카테고리 선택) 4대 카테고리 중 택 1 ──────────┤
       └──▶ (경로 C: AI 스캔) 카메라 버튼 클릭 ──▶ [AI 스캐너 모달] ──▶ 품목 스캔 실행 ──┐
                                                                                   │
       ┌───────────────────────────────────────────────────────────────────────────┘
       ▼
[검색/필터 결과 목록 (page-list)] (※ AI 스캔 시 상단 분석 결과 배너 노출 및 상세 직행 가능)
       │
       └──▶ 원하는 폐기물 품목 카드 선택
              │
              ▼
[배출 가이드 상세 2.0 (page-detail)]
       │
       ├──▶ 1. 4단계 기본 배출 프로세스 확인 (비우기→헹구기→분리하기→섞지않기)
       ├──▶ 2. 현재 폐기물의 오염도 단계 선택 (Level 1 / Level 2 / Level 3)
       │         ├──▶ [Level 1·2] 권장 세제·물 사용량·세척 팁 확인 ──▶ 재활용 수거함 배출
       │         └──▶ [Level 3]   재활용 불가 판정 및 Fallback Rule 확인 ──▶ 종량제 봉투 배출
       └──▶ 3. (선택) 상단 별표(☆) 클릭 ──▶ 내 보관함 북마크 저장 (localStorage)
              │
              ▼
[내 보관함 (page-my)] ──▶ 북마크 / 최근 조회 품목 재열람 또는 삭제 관리
```

---

## 7. 데이터 정리 (JSON, API 등)

### 7.1 정적 JSON 데이터셋 구조
1. **`data/ecosort_items_300.json` (v2.0 메인 데이터셋, 총 300개 품목)**
   - **최상위 구조:** `{ "items": [ ... ] }`
   - **품목 객체 스키마:**
     - `itemId` (`string`): 품목 고유 식별자 (예: `"item_001"`)
     - `name` (`string`): 품목명 (예: `"떡볶이 용기"`)
     - `category` (`string`): 4대 분류 (`"배달용기/플라스틱"`, `"투명/유색 페트병"`, `"종이/택배상자"`, `"비닐/일반쓰레기"`)
     - `material` (`string`): 세부 재질 표기 (예: `"플라스틱 (PP)"`)
     - `imageUrl` (`string`): 품목 이미지 경로
     - `basicSteps` (`string[]`): 4단계 기본 배출 절차 배열
     - `pollutionGuides` (`object`): `level1`, `level2`, `level3` 키별 상세 가이드 객체
       - `level` (`number`), `levelLabel` (`string`), `statusDescription` (`string`), `canRecycle` (`boolean`), `recommendedDetergent` (`string`), `waterUsage` (`string`), `cleaningTip` (`string`), `finalDisposal` (`string`)
     - `fallbackRule` (`string`): 오염 미제거 시 일반쓰레기 전환 예외 규칙
2. **`data/items.json` (v1.0 초기 MVP 샘플 데이터셋, 2개 샘플 품목)**
   - **최상위 구조:** `{ "categories": [...], "items": [ { "id", "title", "category", "guide" } ] }`

### 7.2 클라이언트 스토리지 및 내부 인터페이스 (API)
- **브라우저 Web Storage (`localStorage`):**
  - 별도 외부 REST API 서버 없이 클라이언트 로컬 스토리지에 사용자 북마크 목록 및 최근 조회 품목 ID 배열을 영속 저장(`saveStorage`)
- **주요 UI 제어 및 데이터 조회 함수 (`pages/ecosort_web_app.html`, `js/app.js`):**
  - `switchPage(pageId)`: 페이지 뷰 전환 및 하단 내비게이션 활성 상태 동기화
  - `handleHomeSearch()` / `filterByCategory(category)` / `handleListSearch()` / `resetFilters()`: 검색어 및 카테고리 조건 기반 품목 필터링
  - `openItemDetail(itemId)` / `renderDetailView(item)` / `selectPollutionLevel(level)`: 품목 상세 데이터 바인딩 및 오염도 단계별 UI 동적 갱신
  - `toggleBookmarkCurrentItem()` / `switchMyTab(tab)` / `removeBookmarkItem(id)` / `clearAllBookmarks()`: 내 보관함 CRUD 처리
  - `openCameraModal()` / `simulateScan(itemId)` / `executeScanResult()`: AI 카메라 인식 시뮬레이션 처리

---

## 8. 생성형 AI 도구

| 구분 | 사용 도구 | 활용 영역 및 상세 내용 |
| :--- | :--- | :--- |
| **기획 및 데이터 생성** | **Gemini** | • 서비스 PRD 작성, 사용자 여정(Userflow) 및 사이트맵 설계<br>• 300개 분리배출 품목별 재질·오염도 3단계(Level 1~3) 세척법·예외 규칙을 포함한 구조화 데이터셋(`ecosort_items_300.json`) 생성 |
| **UI 프로토타이핑 및 프론트엔드 개발** | **Gemini** | • 모바일 셸(`390x844`) 기반 와이어프레임 MVP(`index.html`, `ecosort_wireframe_updated.html`) 및 인터랙티브 웹 앱(`ecosort_web_app.html`) HTML/CSS/JS 코드 생성<br>• 오염도 탭 전환, 검색/카테고리 필터, AI 카메라 스캐너 시뮬레이터, `localStorage` 보관함 로직 구현 |
| **프로젝트 구조 정리 및 문서화** | **Gemini** | • 루트 디렉토리 리소스(`css/`, `data/`, `js/`, `pages/`) 아키텍처 정비 및 `README.md` 버전별 변경 이력·PRD 문서화 |
