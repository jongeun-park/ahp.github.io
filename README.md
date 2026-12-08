# 재생에너지 핵심 품목 자원안보 진단·평가 지표 AHP 전문가 설문

에너지경제연구원 에너지안보정책연구실. GitHub Pages(설문 화면) + Supabase(응답 저장) 조합으로, 별도 서버 없이 동작합니다.

```
응답자 브라우저 ── index.html (GitHub Pages)
      │   쌍대비교 · CR 계산 · 가중치 산출은 모두 브라우저에서
      │   등록·임시저장·제출은 서버 함수(re_*) 호출로만 (publishable 키, 표 직접 접근 불가)
      ▼
Supabase 프로젝트 KEEI (도쿄 리전)
      ├─ re_responses · re_participants · re_drafts · re_sessions · re_login_fails
      ├─ v_re_weights · v_re_judgments · v_re_cr · v_re_group_weights(_wide) · v_re_progress · v_re_participants
      └─ ahp_* 표 · v_* 뷰 · ahp_* 함수  ← 이전 광물 설문 세트. 그대로 보존, 서로 건드리지 않음
```

## 1. 파일

| 파일 | 역할 |
|---|---|
| `index.html` | **설문 페이지** 전체. 설정·계산·화면·전송이 한 파일 |
| `robots.txt` | 검색엔진 수집 차단. `index.html`과 같은 위치에 업로드 |
| `supabase_renewable.sql` | **재생에너지 설문용 전체 스키마(`re_*`)**: 표 5개·함수 8개·뷰 7개. SQL Editor에서 1회 실행(반복 실행 가능). 광물 설문의 `ahp_*`는 건드리지 않음 |
| `supabase_renewable_reset.sql` | 재생에너지 설문 데이터만 초기화(`re_*`). 본 조사 직전 1회. 되돌릴 수 없음 |
| `export_csv.sh` | 표·뷰 10개를 CSV로 한 번에 내보내는 스크립트(psql 필요). 기본은 `re_*`, 인자 `ahp`를 주면 광물 세트. 비밀번호 해시·토큰은 제외 |
| `supabase.sql` `supabase_update.sql` `supabase_update_all.sql` `supabase_reset.sql` | **이전 광물 설문(`ahp_*`/`v_*`) 세트.** 재생에너지 설문에는 쓰지 않음. 광물 데이터를 다시 볼 때 참고용 |
| `README.md` | 이 문서 |

## 2. 설문 구성

평가 대상은 재생에너지 핵심 품목 **6종**입니다: 태양광 분야 **전지와 모듈**, 풍력 분야 **너셀, 타워, 해저케이블, 하부구조물**. 품목마다 같은 지표 체계로 설문을 한 번씩 하며, 품목별로 따로 제출되어 `re_responses`에 품목당 1행씩 쌓입니다(응답자 1명이 최대 6행).

> **광물 설문과의 분리**: 이전 광물 5종 설문의 데이터는 `ahp_*` 표·`v_*` 뷰·`ahp_*` 함수에 그대로 남아 있고, 재생에너지 설문은 **`re_*` 표 · `v_re_*` 뷰 · `re_*` 함수**를 따로 씁니다. 같은 Supabase 프로젝트 안에서 두 세트가 공존하며 서로 건드리지 않습니다. 페이지가 어느 세트를 쓰는지는 `CONFIG.fnPrefix`("re_")가 정합니다. 품목 이름은 `item` 열에 들어가고, 화면 문구의 호칭은 `CONFIG.subjectLabel`("품목")입니다.

### 2-1. 지표 체계

안정성과 대응력, 두 개의 독립된 계층입니다. 두 계층 사이는 비교하지 않고, 각 계층 안에서 ① 평가영역 간 비교 → ② 영역별 세부지표 간 비교를 합니다. 세부지표 16개(안정성 8 · 대응력 8), **품목당 20쌍 · 8단계, 약 8분**. 6종 전체는 약 50분이므로 안내 메일에 "나눠서 응답 가능"을 적어 두는 것이 좋습니다.

| 단계 | `section_id` | 비교 대상 | 항목 | 쌍 |
|---|---|---|---|---|
| 1 | A0 | 안정성 평가영역 | 공급 · 수요 · 시스템 | 3 |
| 2 | A1 | 공급 세부지표 | 부품소재 자립도 · 수입국 다양성 · 수출제한 이력 | 3 |
| 3 | A2 | 수요 세부지표 | 재생에너지 보급 전망 · 부품소재 글로벌 수요 · 가격 안정성 | 3 |
| 4 | A3 | 시스템 세부지표 | 정책 및 거버넌스 · 시장 정보 확보 및 점검 | 1 |
| 5 | B0 | 대응력 평가영역 | 상시 대응력 · 비상 대응력 · 인프라 | 3 |
| 6 | B1 | 상시 대응력 세부지표 | 수입국 다변화 · 대체 기술/소재 준비도 · 관련 R&D 규모 | 3 |
| 7 | B2 | 비상 대응력 세부지표 | 국내 생산 · 수출 비중 · 위기 대응 숙련도 | 3 |
| 8 | B3 | 인프라 세부지표 | 비상 대응 시스템 · 안정적 인적자원 공급 | 1 |

지표 이름·정의(평가영역 6개, 세부지표 16개)는 `index.html`의 `CONFIG.trees`에 있으며, 각 단계 화면의 계층도 아래에 해당 단계의 정의가 표시됩니다.

### 2-2. 응답 화면

- **척도**: 5점. Saaty 척도의 다섯 언어적 등급(1 동등 · 3 약간 · 5 더 · 7 매우 · 9 절대적으로). 1~5 정수 척도로 바꾸는 방법은 `CONFIG.scale` 주석에 있습니다.
- **일관성 검증**: 항목이 3개인 단계는 모든 쌍을 응답하는 즉시 고유벡터법으로 CR을 계산합니다. **CR > 0.2 → 오류, 그 단계는 미완료로 유지**(수정해야 ✓), 0.1 < CR ≤ 0.2 → 주의(완료 처리). 오류 시 가장 어긋나는 쌍을 붉은 바탕으로 표시만 하고 어느 값으로 고치라는 안내는 하지 않습니다. 항목이 2개인 단계(4·8)는 검증 대상이 아니며 CR 상자 자체를 표시하지 않습니다.
- **단계 이동**: 8개 단계는 원하는 순서로 응답할 수 있습니다. 상단의 단계 표시를 누르면 어느 단계로든 이동하고, 완료된 단계(모든 쌍 응답 + CR ≤ 0.2)에는 ✓가 붙습니다. 결과·제출은 모든 단계가 완료되어야 열립니다.
- **계층도**: 각 단계 상단에 지표 계층도를 그려 비교 중인 지표를 강조합니다. 설정의 지표 이름에서 자동 생성됩니다.
- **결과 화면**: 영역 가중치 × 영역 내 가중치 = 종합 가중치를 표로 보여준 뒤 제출. 계층별 세부지표 종합 가중치 합 = 100%.
- **화면**: 검정 글씨, 각진 모서리, 불필요한 테두리 없음, KoPubWorld 돋움(CDN 웹폰트). PC·모바일 모두 대응. 제목(상단 h1)을 누르면 안내 화면으로 돌아갑니다.

### 2-3. 응답자 확인과 진행 저장

- **등록·로그인 통합**: 폼은 이름·소속·비밀번호(숫자 4자리) 하나뿐입니다. **처음 보는 이름**이면 그 비밀번호로 등록되고, **이미 있는 이름**이면 비밀번호가 맞을 때 그 계정으로 들어가 하던 품목의 다음 단계로 바로 이동합니다(소속은 새로 적은 값으로 갱신). 이름 비교는 띄어쓰기·대소문자를 무시합니다("홍 길동" = "홍길동"). 비밀번호가 틀리면 거절하고 새 계정을 만들지 않으므로 같은 이름으로 계정이 둘로 갈리는 일은 없습니다. 동명이인은 이름 뒤에 소속을 붙여 구분합니다(예: 홍길동-KEEI).
- **차단**: 같은 이름으로 15분 안에 10회 틀리면 15분간 차단됩니다(해제 SQL은 7절).
- **세션**: 로그인 토큰은 창을 닫으면 사라지는 sessionStorage에만 두므로 **브라우저를 닫으면 자동 로그아웃**됩니다(같은 탭 새로고침은 유지). 서버 토큰은 12시간 미사용 시 만료. 브라우저·기기 정보는 수집하지 않습니다.
- **이어서 응답**: 응답·진행 상태가 서버에 사람별로 저장되므로 **다른 기기·다른 브라우저**에서 들어와도 그대로 이어집니다. 로그인하면 안내 화면 상단에 "홍길동 님 진행 상황: 너셀 응답 중(3/8) · ✓ 전지"와 「이어서 응답」 버튼이 보입니다.
- **품목 카드**: 미응답 / 응답 중(n/8단계 완료, 한 단계도 못 끝냈으면 "1단계 진행") / ✓ 제출 완료[(n차 제출)]. 버튼은 평가 시작 / 이어서 응답 / 검토 및 수정.
- **자동 임시저장(응답 중인 품목)**: 응답을 누를 때마다 서버(`re_drafts`)에 저장합니다(0.4초 묶음 전송, 단계 이동·탭 전환·창 닫기 때 즉시 전송). 상단 띠에 "저장 중… → 자동저장 14:32"가 표시되고, 실패하면 "저장 실패"가 뜨며 다음 응답 때 재시도합니다. 제출되면 임시저장은 삭제됩니다.
- **상단 띠**: 설문 중에는 「태양광 **전지** · 자동저장 14:32 · 1 / 6 · 로그아웃」 띠가 스크롤해도 고정됩니다(흰 바탕). 저장 표시는 저장 중이거나 저장된 뒤에만 나타납니다. 로그아웃 버튼으로 어느 단계에서든 나갈 수 있습니다(나가기 전에 저장).
- 특정 품목만 평가하게 하려면 링크 뒤에 `?m=너셀`처럼 붙이면 그 품목만 보입니다(선택 사항).
- 품목 목록은 `CONFIG.minerals`에서 바꿉니다(`symbol`은 카드·상단 띠에 붙는 분류: 태양광/풍력). 품목을 바꾸면 `v_re_group_weights_wide`의 열(SQL의 filter 절)도 맞춰야 합니다.

### 2-4. 검토 및 수정 제출

- 제출한 품목의 카드에는 「검토 및 수정」이 붙고, 누르면 제출했던 응답이 채워진 채 1단계부터 열립니다.
- **수정 중에는 자동 임시저장을 하지 않습니다.** 고친 내용은 그 브라우저 창 안에서만 유지되고(상단 띠에 "자동 저장되지 않음. 최종 제출 시 반영", 카드에 "제출 완료 · 수정 중(미제출)"), 새로고침·로그아웃하면 제출본으로 돌아갑니다. 서버 함수 `re_save_draft`도 이미 제출된 품목의 임시저장 요청은 무시합니다.
- 결과 화면의 버튼은 「수정 제출」로 바뀌며, 이것을 눌렀을 때만 **서버의 기존 행이 새 내용으로 갱신**됩니다(`revision` +1, `revised_at` 기록). 이전 내용은 남지 않습니다. 응답자 × 품목은 항상 1행이므로 가중치 계산은 자동으로 최신 응답 기준입니다. `v_re_participants`의 `submitted`에 "타워(2차)"처럼 표시됩니다.

### 2-5. 제출 완료와 PDF

- 한 품목을 제출하면 「다음 품목 평가」 아래 남은 품목 카드가 나와 바로 이어갈 수 있습니다. 중간에 다른 품목으로 옮겨도 각 품목의 응답은 따로 저장됩니다.
- **품목 6종을 모두 제출하면** 완료 화면과 안내 화면에 「전체 응답 PDF로 저장」 버튼이 나타납니다. 서버에서 본인 응답을 모두 받아(`re_my_responses`) 한 문서로 만들며, 앞에 **요약표(지표 × 품목 6종 종합 가중치)**, 뒤에 품목별 상세(가중치·CR·쌍대비교 20건)가 품목마다 새 페이지로 이어집니다. 브라우저 인쇄 대화상자에서 "PDF로 저장"을 고르면 됩니다. 나중에 다시 로그인해서 받아도 되고, 수정 제출 뒤에 받으면 최신 내용으로 나옵니다. 품목별 개별 PDF는 없습니다.

## 3. 현재 설정 상태

- Supabase 프로젝트: **KEEI** (`https://ocigorjuluhoylpnthbi.supabase.co`, Northeast Asia/Tokyo, 무료 플랜)
- `index.html`의 `CONFIG.supabase`에 Project URL과 publishable 키가 입력되어 있음
- 광물 설문 세트(`ahp_*`, `v_*`)는 적용되어 있고 데이터가 남아 있음(건드리지 않음)
- **재생에너지 설문을 쓰려면 `supabase_renewable.sql`을 1회 실행**(`re_*` 표·함수·뷰 생성). 이미 실행했더라도 **이 버전의 파일을 한 번 더 실행**하면 바뀐 함수·뷰만 교체되고 데이터는 그대로입니다. 미실행 시 페이지 상단에 "서버에 로그인 함수가 없습니다. supabase_renewable.sql 을 실행해 주세요" 띠가 뜸

페이지를 열면 자동으로 연결을 점검합니다. 상단에 아무 띠도 뜨지 않으면 정상, 붉은 띠가 뜨면 6절(문제 해결)을 보세요. `CONFIG.supabase`가 비어 있으면 **테스트 모드**로 동작해 등록·저장·제출을 그 브라우저 안에서만 흉내 냅니다.

## 4. GitHub Pages 배포

1. GitHub **New repository** → 이름 예: `ahp-survey`, Public → Create
2. **Add file → Upload files** → `index.html`, `robots.txt` 두 파일 업로드 (저장소 루트) → Commit changes
3. 저장소 **Settings → Pages** → Source: *Deploy from a branch* → Branch: **main**, 폴더: **/ (root)** → Save
4. 1~2분 뒤 접속 주소: `https://<계정명>.github.io/ahp-survey/`

수정본을 올릴 때는 같은 이름으로 다시 업로드(덮어쓰기)하면 1~2분 뒤 반영됩니다. 브라우저 캐시 때문에 바로 안 보이면 새로고침(Ctrl+F5)하세요.

## 5. 응답 데이터

### 5-1. 저장 구조

데이터가 실제로 저장되는 곳은 `re_responses`(제출본)와 `re_drafts`(응답 중인 임시저장)입니다. `v_re_`로 시작하는 일곱은 뷰(view), 즉 표를 분석하기 좋은 모양으로 실시간 변환해 보여주는 저장된 조회식입니다. 표에 응답이 쌓이면 뷰에도 즉시 반영되고, 표에서 행을 지우면 뷰에서도 사라집니다. 뷰는 읽기 전용입니다.

**`re_responses`** — 응답자 × 품목 = 1행

| 열 | 내용 |
|---|---|
| `submission_id` | 응답 고유 ID |
| `item` | 평가 품목 (전지·모듈·너셀·타워·해저케이블·하부구조물) |
| `participant_id` | 응답자 계정 ID (`re_participants.id`). 같은 사람·같은 품목은 1행만 허용 |
| `created_at` / `submitted_at` | 서버 최초 기록 시각 / 마지막 제출 시각 |
| `revision`, `revised_at` | 제출 횟수(1 = 최초)와 마지막 수정 제출 시각 |
| `affiliation`, `name` | 소속, 이름 |
| `duration_sec` | 설문 시작부터 제출까지 초 |
| `scale` | 사용한 척도 (`1,3,5,7,9`) |
| `cr` | 단계별 CR (JSON) |
| `weights` | 가중치 (JSON 배열) → `v_re_weights`로 펼쳐 봄 |
| `judgments` | 쌍대비교 값 (JSON 배열) → `v_re_judgments`로 펼쳐 봄 |
| `answers` | 버튼 선택 원본. 재계산·검증용 보관, 검토·수정 화면에 채워 넣는 데도 사용 |
| (수집 안 함) | 브라우저·기기 정보(user agent)는 저장하지 않음 |

**그 밖의 표**: `re_participants`(이름·소속·비밀번호 해시·최근 로그인), `re_drafts`(응답 중인 품목의 임시저장; 제출하면 삭제), `re_sessions`(로그인 토큰), `re_login_fails`(비밀번호 실패 기록, 15분 뒤 자동 삭제).

**뷰 7개**

| 뷰 | 한 행 | 주요 열 | 쓰임 |
|---|---|---|---|
| `v_re_weights` | 응답자 × 품목 × 지표 | `item`(품목), `level`(area/item), `area`, `indicator`(지표명), `local_w`(영역 내), `global_w`(종합), `cr` | 개별 가중치. 가장 많이 쓰는 뷰 |
| `v_re_judgments` | 응답자 × 품목 × 비교쌍 | `left_item`, `right_item`, `value`(a_ij), `choice`(L5·R3 등 원선택) | 쌍대비교 원자료. AIP 재계산용 |
| `v_re_cr` | 응답자 × 품목 × 단계 | `section_id`, `cr` | 일관성 점검, 사후 필터링 |
| `v_re_group_weights` | 품목 × 지표 (집계) | `item`, `n_respondents`, `group_local`, `group_global` | **품목별** 집단 가중치 (개별 가중치의 기하평균, AIJ). 세로 형식 |
| `v_re_group_weights_wide` | 지표 (집계) | `전지`·`모듈`·`너셀`·`타워`·`해저케이블`·`하부구조물` (종합 가중치), `n_*` (응답자 수) | 같은 내용을 **지표 1행 × 품목 6열**로 펼친 보고서용 표. 품목 목록을 바꾸면 SQL의 filter 절도 수정 |
| `v_re_progress` | 품목 | `n_responses`, `respondents` | 품목별 응답 현황 |
| `v_re_participants` | 응답자 | `name`, `affiliation`, `last_login`, `submitted`, `in_progress`, `n_submitted` | **응답자별 진행 현황** (누가 어느 품목을 제출했고 어디서 멈췄는지, 수정 제출은 "타워(2차)") |

- `v_re_weights`의 `level = 'area'`가 평가영역, `'item'`이 세부지표. 지표명은 `indicator` 열, 품목은 `item` 열. 세부지표 `global_w`는 품목·계층(A/B)별 합 1.
- `v_re_group_weights.group_local`은 같은 영역 안 세부지표끼리 합 1(영역 내 가중치), `group_global`은 품목·계층·수준별 합 1(종합 가중치). 모든 뷰에 `item` 열이 있으므로 품목별로 걸러서 봅니다.
- `section_id`: A0 안정성 영역, A1 공급, A2 수요, A3 시스템, B0 대응력 영역, B1 상시 대응력, B2 비상 대응력, B3 인프라.
- 수정 제출은 같은 행을 덮어쓰므로 모든 뷰가 자동으로 최신 응답만 집계합니다.

### 5-2. 내려받기

**방법 A — 대시보드에서 표 하나씩** (설정 불필요)
- 표: **Table Editor** → 표 선택 → 오른쪽 위 `…` → **Export → Download as CSV**
- 뷰(v_re_로 시작): **SQL Editor**에서 `select * from v_re_weights;` 실행 → 결과 창 **Download CSV** (뷰는 Table Editor에 안 보이므로 이 방법)
- 대시보드 CSV를 엑셀에서 바로 열면 한글이 깨질 수 있음 → 엑셀 **데이터 → 텍스트/CSV 가져오기**에서 원본 파일 인코딩을 UTF-8로 지정하거나, 방법 B 사용

**방법 B — 전부 한 번에** (`export_csv.sh`, psql 설치된 PC)
1. Project Settings → **Database** → Connection string → **URI** 복사 (Session pooler). `[YOUR-PASSWORD]`를 DB 비밀번호로 바꿈
2. `./export_csv.sh "postgresql://postgres.xxxx:비밀번호@aws-0-ap-northeast-1.pooler.supabase.com:5432/postgres"`
3. `re_export_날짜_시각/` 폴더에 responses · participants · drafts · v_weights · v_judgments · v_cr · v_group_weights · v_group_weights_wide · v_progress · v_participants 10개 CSV 생성 (UTF-8 BOM, 엑셀에서 한글 바로 열림)
- 광물 세트를 내보내려면 `./export_csv.sh "<URI>" ahp`
- DB 비밀번호는 프로젝트 만들 때 정한 것. 잊었으면 Database 설정에서 **Reset database password**
- 응답 표의 `cr`·`weights`·`judgments`·`answers` 열은 JSON 문자열로 들어감. 분석용으로는 펼쳐진 `v_re_weights`·`v_re_judgments`·`v_re_cr`를 쓰면 됨

SQL Editor에서 직접 조회할 때:

```sql
select * from v_re_weights;                                 -- 응답자별 가중치
select * from v_re_judgments;                               -- 쌍대비교 원자료
select * from v_re_cr;                                      -- 응답자별·단계별 CR
select * from v_re_group_weights where item = '해저케이블';  -- 품목 하나의 집단 가중치 (세로)
select * from v_re_group_weights_wide where level = 'item'; -- 세부지표 × 품목 6종 종합 가중치 (가로, 보고서용)
select * from v_re_progress;                                -- 품목별 응답 현황
select * from v_re_participants;                            -- 응답자별 진행 현황 (독촉 대상 확인)

select * from v_re_weights where cr <= 0.1;                 -- CR 0.1 이하 응답만
select name, item, revision, submitted_at, revised_at
  from re_responses order by submitted_at;                  -- 제출 현황 (수정 제출은 revision > 1)
```

- 테스트 응답 제거: **Table Editor → re_responses**에서 해당 행 삭제, 또는 `supabase_renewable_reset.sql` 실행. 뷰에도 즉시 반영.
- 테스트 계정 정리: `supabase_renewable_reset.sql`의 선택 삭제(소속에 '테스트'가 들어간 계정과 그 응답) 또는 id 지정. 계정을 지우면 임시저장·토큰은 함께 삭제되지만 제출된 응답은 남으므로 응답을 먼저 지워야 함(파일에 순서대로 적혀 있음).
- `v_re_group_weights.n_respondents`가 지표마다 다르면 지표 구성이 다른 옛 응답이 섞인 것. 현재 구성은 `jsonb_array_length(weights) = 22`(영역 6 + 세부지표 16)이며, 다른 행을 지우면 됨.
- AIP 방식(응답자별 쌍대비교 값을 기하평균해 하나의 행렬로 만든 뒤 고유벡터 산출)은 `v_re_judgments`를 R/Python으로 내려받아 계산.

### 5-3. 무료 플랜 주의

무료 프로젝트는 **일주일간 요청이 없으면 일시정지**됩니다. 설문 기간 중 응답이 뜸한 주에는 대시보드를 한 번 열어 두세요. 일시정지되면 대시보드의 **Restore**로 바로 복구되고 데이터는 유지됩니다.

## 6. 문제 해결

페이지를 열 때와 제출할 때 오류 원인을 화면에 표시합니다.

| 메시지 | 원인 | 조치 |
|---|---|---|
| `Failed to fetch` | URL에 `https://` 누락, 또는 supabase.co 접속 차단 | 현재 파일은 `https://` 누락을 자동 보정함. 그래도 나오면 네트워크 문제 |
| `Invalid API key` | 키가 이 프로젝트 것이 아니거나 재발급됨 | 대시보드 **Connect** 창에서 URL과 키를 함께 복사해 둘 다 교체 |
| 상단 띠 "서버에 로그인 함수가 없습니다" / `Could not find the function` | `supabase_renewable.sql` 미실행 | SQL Editor에서 실행 |
| "이름을 2자 이상 입력해 주세요" | 이름이 너무 짧음 | 이름 입력 |
| "처음 접속이시군요. 소속을 입력해 주세요" | 새 이름인데 소속 비움 | 소속 입력 |
| "비밀번호는 숫자 4자리로 입력해 주세요" | 형식 오류 | 숫자 4자리 |
| "이 이름은 이미 등록되어 있는데 비밀번호가 다릅니다" | 비밀번호 오타, 또는 동명이인 | 등록 때 비밀번호 입력. 동명이인은 이름 뒤에 소속을 붙임. 분실은 관리자가 재설정(7절) |
| "비밀번호를 여러 번 틀려 잠시 막혔습니다" | 15분 내 10회 실패 | 15분 대기 또는 관리자 해제(7절) |
| "접속이 만료되었습니다" | 세션 토큰 삭제·만료(12시간 미사용, 관리자가 계정 삭제 등) | 다시 로그인하면 하던 곳부터 이어짐 |
| 응답자가 "이전 응답이 사라졌다"고 함 | 계정이 둘로 갈림(다른 이름으로 등록) | `select * from v_re_participants;`로 비슷한 이름 두 줄 확인 → `select re_merge_participants(KEEP_ID, DROP_ID);` |
| 상단 띠 "저장 실패" | 임시저장 요청이 네트워크에서 막힘 | 다음 응답 때 자동 재시도. 계속되면 네트워크 확인 |
| `permission denied for table` (제출 시) | 함수 실행 권한 누락 | `supabase_renewable.sql` 재실행 |
| `Could not find the table` | 다른 프로젝트에 SQL을 실행했거나 미실행 | Table Editor에 `re_responses`가 있는 프로젝트의 URL·키를 사용 |
| 붉은 띠 "연결 불가" | 기관 네트워크가 supabase.co 차단 | 휴대폰 테더링으로 확인. 외부 응답자는 영향 없음 |

- 기관 보안장비가 `apikey` 헤더를 제거하는 네트워크에서는 키를 주소에 붙이는 방식으로 자동 전환해 전송합니다.
- 제출 실패 시 응답자는 **응답 파일(JSON)을 내려받아** 담당자에게 보낼 수 있습니다. 담당자는 그 파일 내용을 SQL Editor로 직접 넣을 수 있습니다.
- `/rest/v1/` 루트 주소는 publishable 키로 열리지 않습니다(`Secret API key required`). 정상이며, 연결 점검은 `re_login` 함수 주소로 합니다.

## 7. 보안

### 검색 노출 차단
- `index.html`의 `<meta name="robots" content="noindex, nofollow, noarchive">`와 저장소 루트의 `robots.txt`(전체 Disallow)로 구글 등 검색엔진 수집을 막습니다. 두 파일을 함께 올려야 합니다.
- 그래도 주소를 아는 사람은 누구나 열 수 있으므로, 설문 링크는 안내 메일로만 보내고 게시판·SNS 등 공개된 곳에 올리지 마세요.
- 저장소 자체(소스)도 공개되지 않게 하려면 GitHub Pro 이상에서 저장소를 Private로 두고 Pages를 켜면 됩니다(무료 계정은 Public 저장소에서만 Pages 가능). 저장소에는 설문 페이지와 공개용 키뿐이므로 Public이어도 응답 데이터가 노출되지는 않습니다.

### 키와 권한
GitHub Pages에 올리면 페이지 소스가 공개되므로 Project URL과 publishable 키도 공개됩니다. 이 둘은 **원래 공개용**이며, 보안은 키가 아니라 데이터베이스 권한 정책이 담당합니다.

- publishable(익명) 키로 가능한 일: `re_*` 함수 7개(`re_enter`·`re_login`·`re_state`·`re_save_draft`·`re_submit`·`re_my_responses`·`re_logout`) 호출뿐. 어떤 표도 직접 읽거나 쓸 수 없고, 저장·제출은 로그인 토큰이 있는 본인 계정에만 가능. 다른 응답자의 이름·소속·응답·비밀번호를 읽어 갈 수 없음.
- 비밀번호(숫자 4자리)는 bcrypt 해시로만 저장되어 관리자도 볼 수 없음. 잊은 전문가가 있으면 SQL Editor에서 재설정: `update re_participants set pw_hash = crypt('1234', gen_salt('bf')) where name = '홍길동' and affiliation = '○○대학교';`
- 4자리 숫자는 경우의 수가 1만 개이므로, 틀릴 때마다 0.5초 지연 + 같은 이름 15분 내 10회 실패 시 15분 차단으로 무차별 대입을 막음. 차단 해제: `delete from re_login_fails where name_key = regexp_replace(lower('홍길동'), '\s+', '', 'g');` 남는 위험은 링크를 알게 된 제3자가 계정을 만들어 응답하는 것이며, `v_re_participants`에서 명단에 없는 이름을 걸러낼 수 있음.
- **절대 올리면 안 되는 것**: `sb_secret_` 키, `service_role` 키, 데이터베이스 비밀번호. 권한 정책을 무시하므로 노출 시 전체 데이터를 읽고 지울 수 있음. 실수로 올렸다면 대시보드에서 즉시 재발급.
- 응답 데이터를 읽을 수 있는 유일한 경로는 Supabase 대시보드 로그인이므로, **Supabase 계정에 2단계 인증**을 켜 두는 것을 권장.
- 수집 항목은 이름·소속·응답·제출 시각·소요 시간뿐이며 브라우저·기기 정보는 수집하지 않음. 응답에 이름·소속이 포함되므로 개인정보 안내 문구를 설문 안내 메일에 넣는 것을 권장.

## 8. 설문 내용 수정

모두 `index.html` 상단 `CONFIG` 블록에서 바꿉니다. 지표를 바꾸면 비교 단계·계층도·결과표·전송 데이터가 자동으로 따라옵니다.

```js
crLimit: 0.2,     // 오류 기준 (초과 시 그 단계 미완료)
crWarn:  0.1,     // 주의 기준 (진행은 가능)
showHint: true,   // CR 초과 시 가장 어긋난 쌍을 붉게 표시할지

scale: { values: [1, 3, 5, 7, 9], labels: { 1:"동등하게 중요", … } },

minerals: [ { name: "전지", symbol: "태양광" }, … ],   // 품목 목록 (symbol = 분류 표시)

trees: [
  { id: "A", name: "안정성",
    areas: [
      { name: "공급", def: "…", items: ["부품소재 자립도", …], itemDefs: { "부품소재 자립도": "…", … } },
      …
    ] },
  { id: "B", name: "대응력", … }
]
```

- 지표 이름을 바꾸면 이미 제출된 응답과 지표 이름이 달라지므로, 본 조사 시작 전에 확정하세요. 품목을 바꾸면 `supabase_renewable.sql`의 `v_re_group_weights_wide` filter 절도 같이 고친 뒤 재실행합니다.
- 항목이 10개를 넘으면 RI표를 벗어나므로 계층을 나누는 편이 좋습니다.
