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
| 🗂️ 작업실 | 지시 칸반(대기·진행·완료) + 📊 설문 현황판 |
| 👥 비서현황 | 빵이·호두 상태·활동량·한도 표시 + 새 식구 슬롯 |
| 📝 메모 | 대장님·비서 공용 메모장 |
| 🏢 오피스맵 | 기본(SVG 평면도) / 클레이(3D 이미지) 뷰 + '지금 본부에서는' |

### 지휘실 (카톡형)
- 발신 칩 `👑 은주(대장님)` `🥐 빵이` `🐿️ 호두`, 호출 칩 `@all` `@빵이` `@호두`(입력창에 자동 삽입)
- 대장님 글이 올라가면 곧바로 `office_tasks` 행(`status=todo`)이 되어 말풍선 아래에서 `대기 / 진행 / 완료`를 바꿀 수 있고, 작업실 칸반과 같은 행을 공유합니다.
- 사진은 420px로 줄여 JPEG(base64)로 함께 올립니다(`role=hq_photo` 행).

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
| (첨부 사진) | `hq_photo` | — |

5분 자동 감시(`scheduled-actions/💬-합동-비서실-감시`)는 `role in (boss, meet_boss)` 메시지와 새 `office_tasks` 행을 봅니다.
