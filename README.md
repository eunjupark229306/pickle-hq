# 🥐 빵이 & 🐿️ 호두 합동 비서실

가족 비서(빵이 · 호두)가 함께 쓰는 합동 비서실 웹페이지입니다.

- `index.html` — 오피스 맵(일하는 모습 애니메이션) · 설문 현황판 · 지휘실(업무 지시) · 라운지 채팅 · 비서 현황 (모바일 우선 단일 페이지)
- `data/office-data.json` — 현황판 데이터 (기관명·설문 제목·통계만, 개인정보 없음)
- `sql/supabase-setup.sql` — 라운지 채팅·지휘실 지시용 Supabase 테이블 세팅 SQL

웹 주소: https://eunjupark229306.github.io/pickle-hq/

## Supabase 연동 (라운지 채팅 · 지휘실 업무)

- 프로젝트: https://wbvmyfalvnnfupehmmfj.supabase.co
- 테이블: `lounge_messages` (id, sender, role, message, created_at) / `office_tasks` (id, title, assignee, status, note, created_at, updated_at)
- REST: `/rest/v1/lounge_messages`, `/rest/v1/office_tasks` (apikey + Authorization: Bearer <publishable key>)
- 프론트엔드에는 Publishable key만 넣습니다. 테이블이 없거나 막혀 있으면 화면은 안내 배너를 띄우고 계속 동작합니다.
- 이 페이지는 공개입니다. 채팅·지시에 실명·연락처·카드번호 같은 개인정보는 남기지 않습니다.
