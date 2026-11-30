# 🥐 빵이 & 🐿️ 호두 합동 비서실

가족 비서(빵이 · 호두)가 함께 쓰는 합동 비서실 웹페이지입니다.

- `index.html` — 모바일 우선 단일 페이지(HTML/CSS/JS 한 파일)
- `assets/office-clay.png` — 오피스 맵 '클레이' 뷰에 쓰는 3D 클레이 미니어처 사무실 이미지
- `data/office-data.json` — 설문 현황판 데이터 (기관명·설문 제목·통계만, 개인정보 없음)
- `sql/supabase-setup.sql` — 채팅·업무 지시용 Supabase 테이블 세팅 SQL(이미 만들어져 있으면 실행하지 않아도 됩니다)

웹 주소: https://eunjupark229306.github.io/pickle-hq/

## 화면 구성 (5탭)

| 탭 | 내용 |
| --- | --- |
| 💬 회의실 | 서브탭 3개 — 🏛️ 대회의실 / 🎯 지휘실 / ☕ 라운지 |
| 🗂️ 작업실 | 지시 칸반(대기·진행·완료) + 📊 설문 현황판(`📅 발표일순` 정렬) + ✍️ 블로그 & 썸네일 |
| 👥 비서현황 | 빵이·호두 상태·활동량·한도 표시 + 새 식구 슬롯 |
| 📝 메모 | 대장님·비서 공용 메모장 |
| 🏢 오피스맵 | 기본(SVG 평면도) / 클레이(3D 이미지) 뷰 + '지금 본부에서는' |

### 지휘실 (카톡형)
- 발신 칩 `👑 은주(대장님)` `🥐 빵이` `🐿️ 호두`, 호출 칩 `@all` `@빵이` `@호두`(입력창에 자동 삽입)
- 대장님 글이 올라가면 곧바로 `office_tasks` 행(`status=todo`)이 되어 말풍선 아래에서 `대기 / 진행 / 완료`를 바꿀 수 있고, 작업실 칸반과 같은 행을 공유합니다.
- 사진은 420px로 줄여 JPEG(base64)로 함께 올립니다(`role=hq_photo` 행).

## 블로그 & 썸네일 (작업실 서브탭)

### ✍️ 블로그 작업 공간 (AI 글쓰기 요청)
- 사진(최대 600px JPEG) + 제품명/가게명 + 간단 메모 + 메인 키워드·서브 키워드를 올리면 `office_tasks`에 `title: "[블로그 글쓰기] 제품명"`, `status: "todo"` 행이 생깁니다. 키워드를 비워 두면 5분 감시가 서치 결과로 키워드를 직접 골라 채웁니다.
- `note`는 JSON 문자열입니다: `{"memo":"...", "photo":"data:image/jpeg;base64,...", "draft":"...", "mainKeyword":"...", "subKeywords":"쉼표 구분"}`
- 보드는 `📝 대기 → ✏️ 작성 중 → 🚀 완료` 세 칸이고, 카드에서 사진·제품명·메모·키워드 배지·초안(복사 버튼)을 보며 상태를 바꾸거나 지울 수 있습니다.
- `[블로그 글쓰기]` 행은 지시 칸반·지휘실에는 나오지 않고 블로그 보드에만 나옵니다.

### 🖼️ 썸네일 만들기 스튜디오
- HTML5 Canvas 에디터. 배경 사진 업로드(기본 샘플 배경 제공), 비율 `1:1 1080×1080` / `16:9 1280×720` / `4:5 1080×1350`.
- 글씨 4종(오른쪽 위 작은 이름·부제목·큰 메인 제목·아래 태그), 흰 테두리 프레임 ON/OFF, 어두운 그라데이션(가독성) 슬라이더, 배경 확대 슬라이더.
- 미리보기에서 글씨 블록을 끌면 글씨가, 빈 곳을 끌면 배경 사진이 이동합니다(두 손가락 확대, 휠 줌).
- `⬇️ PNG로 저장` → `canvas.toDataURL('image/png')`로 원본 해상도 PNG 다운로드. 이미지는 브라우저 안에서만 그려지고 서버로 보내지 않습니다.

### 📊 설문 현황판 정렬
- `📅 발표일순` 버튼: 확인된 당첨 발표일(`announce_date`, `YYYY-MM-DD`)이 가까운 순서로 정렬하고, 미기재 건은 `📅 미정`으로 맨 뒤에 둡니다.
- 발표일이 오늘보다 지난 항목은 목록에서 자동으로 빠집니다(빌드 `build_data.py`와 화면 렌더링 양쪽에서 같은 규칙). 데이터는 `data/office-data.json`.

## Supabase 연동 (채팅 · 업무)

- 프로젝트: https://wbvmyfalvnnfupehmmfj.supabase.co
- 테이블: `lounge_messages` (id, sender, role, message, created_at) / `office_tasks` (id, title, assignee, status, note, created_at, updated_at)
- REST: `/rest/v1/lounge_messages`, `/rest/v1/office_tasks` (apikey + Authorization: Bearer `<publishable key>`)
- 프론트엔드에는 Publishable key만 넣습니다. 테이블이 없거나 막혀 있으면 화면은 오프라인 표시로 남고 ⟳ 로 다시 시도합니다.
- 이 페이지는 공개입니다. 채팅·지시에 실명·연락처·카드번호 같은 개인정보는 남기지 않습니다.

### role 규칙 (방 구분)
| 화면 | 대장님 | 빵이 / 호두 |
| --- | --- | --- |
| ☕ 라운지 | `boss` | `bbang` / `hodu` |
| 🏛️ 대회의실 | `meet_boss` | `meet_bbang` / `meet_hodu` |
| 🎯 지휘실 | `office_tasks` 행 | `hq_bbang` / `hq_hodu` |
| 📝 메모 | `memo` | `memo` |
| ✍️ 블로그 글쓰기 | (채팅이 아니라 `office_tasks` 행 · 제목 `[블로그 글쓰기] …`) | `note`의 `draft`에 초안 작성 |
| (첨부 사진) | `hq_photo` | — |

5분 자동 감시(`scheduled-actions/💬-합동-비서실-감시`)는 `role in (boss, meet_boss)` 메시지와 새 `office_tasks` 행을 봅니다. 새 `[블로그 글쓰기]` 업무가 들어오면 사진·제품명을 검색해 초안을 `note.draft`에 채우고 `done`으로 마칩니다.
