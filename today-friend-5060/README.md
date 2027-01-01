# 오늘친구 5060 — 실시간 회원제 웹 서비스

5060 중장년을 위한 **동네·취미 건전한 친목 친구 매칭** 웹 서비스입니다.
이성 소개·결혼 중개가 아닌 **등산·낚시·라이딩·파크골프·걷기·맛집·카페** 취미 친구를 찾는 흐름을 제공합니다.

- 라이브: https://spaceid-interior.github.io/today-friend-5060/
- 배포 위치: `spaceid-interior/spaceid-interior.github.io` 저장소의 `today-friend-5060/` 폴더
- 파일: 단일 `index.html` (인라인 CSS/JS) + `favicon.svg` · `og-image.png` · `robots.txt` · `sitemap.xml`
- 백엔드: **Supabase 무료(Free $0) 플랜** — 프로젝트 `today-friend-5060` (리전 Northeast Asia (Seoul), `ap-northeast-2`)
  - Project URL(공개): `https://jawmucjadnivngmjgxqb.supabase.co`
  - 프론트에는 공개 publishable 키만 포함(service_role 키 없음). 스키마·RLS는 `supabase_schema.sql` 참고.

## 구현 기능 (실시간 · Supabase 저장)

1. **실시간 연결** — 상단 안내 “실시간 연결됨: 실제 회원 가입 · 프로필 등록 · 친구 신청이 가능합니다”.
   Supabase Auth 이메일 가입/로그인, `profiles`·`profile_contacts`·`friend_requests`·`reports` 테이블 + 모든 테이블 RLS 적용.
2. **친구 찾기** — 실제 가입 회원(`회원` 배지)과 체험용 예시 프로필 16명(`예시` 배지, 가상 인물 — 7개 취미 모두 `인천 부평`·`부천` 각 1명 이상 유지)을 함께 표시.
   지역·취미 칩 필터, `함께해요!` 신청 모달(인사 3종/직접 입력), 신고 모달.
   - 회원 카드: 로그인 필요, 신청 상태(신청 보냄 / 받은 신청 확인 / 다시 신청 / 수락 시 카카오톡 오픈채팅 링크 버튼) 반영.
   - 예시 카드: 기존처럼 로컬 체험 신청·취소 가능.
3. **이메일 가입/로그인 모달** — 큰 글씨의 쉬운 한국어(“이메일 · 비밀번호 6자리 이상”), 로그인/회원가입 탭, 오류는 모달 안에 표시(`alert`/`confirm` 미사용).
4. **내 프로필 등록·수정·삭제** — 로그인 후 닉네임·출생연대·지역·관심 취미(1~3)·한 줄 소개·카카오톡 오픈채팅 링크를 Supabase에 저장.
   카카오톡 오픈채팅 링크는 **선택** 항목 — 비워 두고 저장할 수 있고(이때 `profile_contacts` row 없음/기존 row 삭제), 적었다면 `https://open.kakao.com/` 형식만 검증한다. 나중에 추가·삭제할 수 있다.
   상대가 수락했는데 링크를 아직 등록하지 않았으면 오류 대신 "상대방이 아직 오픈채팅 링크를 등록하지 않았어요. 프로필에 등록되면 바로 열려요." 안내를 보여 준다.
   다른 기기·새로고침에서도 유지, `친구 찾기` 맨 위 `내 프로필` 카드로 표시.
5. **받은 신청 · 보낸 신청 · 알림**
   - 받은 신청: 수락/거절, 수락하면 서로 카카오톡 오픈채팅 링크 공개.
   - 보낸 신청: 상태(답장 기다리는 중/수락됨/거절됨) 확인, 신청 취소(삭제), 거절 시 다시 신청.
   - 신고: 회원 신고는 `reports` 테이블에 저장, 예시 프로필 신고는 로컬 기록.
6. **안내·설정** — 신뢰·안전 배너, 안전 수칙·신고 안내 모달, 글씨 크기 보통/크게/아주 크게(기기 저장), 2단계 유료화 미리보기 한 줄.

## 프라이버시 · RLS 요약

- `profiles`: 누구나 공개 프로필(닉네임·출생연대·지역·취미·소개) 열람, 쓰기/수정/삭제는 `auth.uid() = id` 본인만.
- `profile_contacts`(카카오톡 오픈채팅 링크, 선택 항목): **본인 또는 `accepted` 상태 친구 신청 상대만** SELECT 가능(그 외에는 비공개). 쓰기는 본인만. 링크가 비어 있으면 row를 만들지 않고 기존 row도 지운다(빈 문자열 저장 금지 CHECK).
- `friend_requests`: 당사자(보낸 사람/받은 사람)만 SELECT, INSERT는 `from_user = auth.uid()`, UPDATE(수락/거절)는 받은 사람만, DELETE(취소)는 보낸 사람만.
- `reports`: INSERT는 `reporter_id = auth.uid()`, SELECT는 본인 신고만.
- Auth 설정: Site URL `https://spaceid-interior.github.io/today-friend-5060/`, Redirect 허용 목록 동일 경로. 이메일 제공자 활성화, **Confirm email OFF**(가입 즉시 로그인 가능 — 5060 가입 이탈 방지 목적), 비밀번호 최소 6자리.

## 디자인·접근성

- 밝은 크림 배경 `#FAF8F4` · 딥그린 `#1E5A47` · 코랄/오렌지 `#D96B43`(버튼은 대비 4.9:1 이상인 `#B94F2B`)
- 기본 본문 18px(글씨 크기 최대 23px), 버튼 높이 48~58px, 모바일 세로 우선(최대 폭 780px, 640px 이상 2단 카드)
- Pretendard 웹폰트(CDN) + 시스템 한글 폰트 폴백, `@supabase/supabase-js@2` CDN
- `alert()` / `confirm()` 미사용 — 토스트·자체 모달로 구현, ESC/배경 클릭 닫기·포커스 트랩·`aria-*` 적용

## 검증

- `test_supabase.py` — Playwright E2E(모바일 390px): 비로그인 둘러보기·예시 신청, 회원 2명 실제 가입→프로필 등록→신청→취소→거절→다시 신청→수락→오픈채팅 링크 공개→신고→수정→새로고침 유지→삭제, REST RLS 확인(비인가 수정·위조 신고 차단 등).
- `test_optional_kakao.py` — 카카오톡 오픈채팅 링크 '선택' 항목 전용 E2E: 라벨·안내 문구, 빈 링크로 저장(`profile_contacts` row 없음), 잘못된 링크 형식 오류, 상대가 수락했는데 링크 미등록일 때 안내 문구, 나중에 링크 추가·삭제(DB row 생성·삭제). 결과물: `proof/opt_local/`(로컬), `proof/opt_live/`(라이브).
- 결과물: `proof/supa_local/` (로컬), `proof/live_supa/` (라이브), 대표 스크린샷 `proof/live_supabase_ready.png`.

## 주의

- 예시 프로필 16명은 모두 가상 인물입니다. 특정 업체 상호·개인 전화번호·개인 이름은 넣지 않았습니다.
- 테스트로 만든 회원 계정(`tf5060.*@example.com`)은 검증 후 삭제했습니다.
