# 운니 시험 연습 (학과 모의고사 · 기능연습 · 취득순서 · 일정관리)

운전면허를 준비하는 초보 운전자를 위한 웹앱입니다. `index.html` 하나로 동작하는 단일 HTML 앱이며, 외부 CDN·폰트 없이 열립니다(문제 이미지는 파일 안에 내장, 쿠팡 파트너스 상품 이미지만 쿠팡 공식 affiliate 배너 URL을 불러옴).

## 5대 메뉴

1. **취득순서 · 준비물** — 면허 취득 6단계 큰 카드형 타임라인(교통안전교육 → 신체검사 → 학과시험 → 장내기능 → 연습면허·도로연수 → 도로주행·면허 발급), 단계별 일러스트 SVG·준비물·응시료·합격기준, 교통안전교육·학과·기능·도로주행 단계에 **안전운전 통합민원 예약 ↗**(`https://www.safedriving.or.kr/main.do`) 버튼
2. **학과시험** — 기존 146문항 기반 실전 모의고사(40문항·40분), 유형별 풀어보기(문장형 / 표지판·그림형), 오답노트·복습, 1·2종 보통 선택, 응시 통계
3. **기능연습** — 장내기능 8단계 21문항 시뮬레이터(연습·실전 모드, 감점·실격 자동 채점), **3D 체험**(`sim3d/index.html` — 실제 운전석 시야·전자채점판 3D 장내기능 시뮬레이터, 상단 `← 운니로 돌아가기`로 `?tab=sim` 복귀), **자주 나오는 감점·실격 포인트** 카드, **운니 유튜브(@운니tv)** 쇼츠 링크(기기조작·경사로·가속구간·도봉 직각주차·어이없는 실격 TOP3)
4. **연습면허 · 도로주행연습** — 도로연수 시작 전 체크포인트 6가지 + **쿠팡 파트너스 도로연수 필수 준비물 3종**(보조브레이크·주행연습 스티커·차폭감 가이드라인) + 상품별 상세 가이드 모달(활용 도식 SVG·추천 3줄·팁/주의사항 3줄) + `쿠팡에서 현재 가격·후기 보기 ↗`
5. **일정관리하기** — 교통안전교육·학과시험·장내기능·도로주행 날짜 입력 → D-day 자동 계산, 완료 체크, 메모, **시험 당일 준비물 체크리스트** (모두 `localStorage` 전용 저장, 서버 전송 없음)

## 첫 진입 경험

- **로딩 스플래시**(노랑 배경, 약 0.8초 후 페이드아웃, 클릭하면 즉시 닫힘)
- **오픈 인트로 팝업** — 「도로주행 시험 독학 필수템 TOP3」(큰 제목). 대가성 문구는 볼드 없는 얇은 회색 작은 글씨로 표시(문구 유지). 공식 썸네일 3종 카드는 실제 쿠팡 파트너스 링크로 바로 이동하는 `<a target="_blank" rel="noopener noreferrer" referrerpolicy="unsafe-url">`(이미지 속 파란 `쇼핑하기`를 눌러도 즉시 쿠팡으로 이동) · `필수템 자세히 보기`(상세 모달) · 하단에 얇은 `오늘 하루 보지 않기` 1곳(`localStorage` `cp_popup_hide_date` 하루 숨김)
- **홈** — 📲 바탕화면에 저장 + D-day 요약 배지(일정 입력 시) + 상단 `필수템 3가지` 띠 배너 + 2×2 대형 카테고리 카드 4개 + 5번째 와이드 카드(일정관리하기) + 쿠팡 파트너스 3종 가이드 섹션 + 면허 취득 6단계 한눈에 + 지점 안내 배너
- **📲 바탕화면에 저장** — 홈 화면에는 `바탕화면에 저장` 버튼이 1곳(상단 헤더의 `📲 저장` pill은 홈에서 숨김, 다른 탭에서는 유지). `beforeinstallprompt`가 있으면 네이티브 설치 프롬프트(`prompt()`) 호출, 없으면 기기별(인스타·카카오톡 인앱 → 외부 브라우저 / 안드로이드 Chrome·삼성 인터넷 / 아이폰 Safari / PC) 2~3단계 안내 모달
- **PWA 메타** — `manifest.json`(이름 `운니 시험 연습`, 테마 `#FFD60A`), `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`
- **카테고리별 공유하기** — `취득순서 공유하기` · `학과 모의고사 공유하기` · `기능연습 공유하기` · `도로주행 연습 공유하기` · `시험 일정 공유하기` 버튼. 딥링크는 `?tab=roadmap|exam|sim|driving|plan` 또는 `#roadmap` 등 해시로 해당 화면 바로 열림. `navigator.share` 지원 시 시스템 공유 시트, 미지원·취소·실패 시 클립보드 복사(`navigator.clipboard` → `execCommand('copy')` 폴백) + 토스트 안내

## 쿠팡 파트너스 표시

- 대가성 문구(`이 페이지에는 쿠팡 파트너스 활동의 일환으로, 이에 따른 일정액의 수수료를 제공받는 링크가 포함되어 있습니다.`)를 인트로 팝업·홈 쿠팡 섹션·연습면허 페이지 상단·상세 모달 상단·결과 화면 섹션에 항상 표시(인트로 팝업은 얇은 회색 작은 글씨, 그 외 영역은 강조 박스)
- 공식 affiliate 링크·이미지 3종 그대로 사용(`target="_blank" rel="noopener noreferrer" referrerpolicy="unsafe-url"`), 허위 후기·가짜 별점·단정적 가격/할인율 표기 없음(현재 가격·재고·실제 후기는 쿠팡에서 확인 안내)

## 파일

| 파일 | 설명 |
|---|---|
| `index.html` | 앱 본체 (단일 HTML) |
| `sim3d/index.html` | 3D 장내기능 시뮬레이터 (Three.js 내장 단일 HTML, 상단 `← 운니로 돌아가기` → `../?tab=sim`) |
| `manifest.json` | 웹앱 매니페스트 (이름 `운니 시험 연습`, 테마 `#FFD60A`) |
| `icon-192.png` · `icon-512.png` · `apple-touch-icon.png` | 홈 화면 아이콘 |
| `questions.json` | 내장 146문항 원본 데이터 |
| `preview/v3_intro_popup_mobile.png` · `v3_intro_popup_360.png` · `v3_intro_popup_desktop.png` | v3 오픈 팝업(제목 TOP3·얇은 문구·직접 링크 카드·하루 숨김 1곳) |
| `preview/v3_home_mobile.png` · `v3_home_desktop.png` | v3 홈(바탕화면 저장 버튼 1곳) |
| `preview/v3_roadmap_share_mobile.png` · `v3_roadmap_fee_eye_mobile.png` · `v3_roadmap_fee_wheel_mobile.png` · `v3_roadmap_fee_license_mobile.png` | v3 취득순서(공유 버튼·수수료 정정) |
| `preview/v3_sim_3d_mobile.png` · `v3_sim_3d_desktop.png` | v3 기능연습(공유 버튼·3D 체험 카드) |
| `preview/v3_3d_mobile.png` · `v3_3d_desktop.png` | 3D 장내기능 체험 화면(돌아가기 버튼) |
| `preview/v4_3d_instr_desktop.png` · `v4_3d_timer_mobile.png` | v4 3D 기기조작 `지시 중`(10초) · `제한시간 5초` 카운트다운 |
| `preview/v4_3d_gear10_mobile.png` · `v4_3d_light_step_mobile.png` | v4 3D 기어변속 10초(D→P) · 전조등 2/3 상향등 단계 |
| `preview/v4_3d_penalty_log_mobile.png` · `v4_3d_done_mobile.png` | v4 3D 오조작 −5점 감점 로그 · 기기조작 평가 완료 |
| `preview/v4_3d_hud_360.png` · `v4_3d_hud_landscape.png` · `v4_3d_gear10_desktop.png` | v4 3D HUD 360×800 · 가로 844×390 · 데스크톱 1280×800 |
| `preview/v4_main_sim_stage1_mobile.png` | v4 본체 기능연습 1단계 「탑승 & 기기조작」 |
| `preview/v3_share_exam_mobile.png` · `v3_share_driving_mobile.png` · `v3_share_plan_mobile.png` · `v3_share_toast_mobile.png` | v3 카테고리별 공유 버튼·복사 토스트 |
| `preview/v3_coupang_detail_svg_mobile.png` · `v3_coupang_detail_svg_desktop.png` | v3 쿠팡 상세 모달(빨간 호↔조수석 겹침 해소) |
| `preview/v2_splash_mobile.png` | 초기 로딩 스플래시 |
| `preview/v2_intro_popup_mobile.png` | 오픈 인트로 팝업(필수템 3가지) |
| `preview/v2_home_2x2_mobile.png` | 메인 홈(2×2 카테고리 + 일정관리하기) |
| `preview/v2_home_steps_mobile.png` | 면허 취득 6단계 한눈에 |
| `preview/v2_roadmap_mobile.png` | 취득순서 · 준비물 6단계 타임라인 |
| `preview/v2_coupang_section_mobile.png` | 쿠팡 파트너스 3종 가이드 섹션 |
| `preview/v2_coupang_detail_modal_mobile.png` | 도로연수 준비물 상세 가이드 모달(모바일) |
| `preview/v2_coupang_detail_desktop.png` | 도로연수 준비물 상세 가이드 모달(데스크톱 1280×800) |
| `preview/v2_plan_mobile.png` | 일정관리하기(D-day·준비물 체크) |
| `preview/v2_driving_mobile.png` | 연습면허 · 도로주행연습 |
| `preview/v2_sim_mobile.png` | 기능연습(시뮬레이터·감점/실격 포인트·운니 유튜브) |
| `preview/v2_install_guide_mobile.png` | 바탕화면에 저장 안내 모달 |
| `ig_carousel/` | 인스타그램 `@drive_unni` 7장 카드뉴스 |

## v4 — 3D 기기조작 실제 시험 규칙

- **지시 중 → 제한시간 카운트다운**: 지시 멘트를 읽는 동안(`지시 중`)에는 타이머가 깎이지 않고, 지시가 끝난 직후부터 제한시간이 시작됩니다(시동·전조등·방향지시등·와이퍼 **5초**, 기어변속 **10초**).
- **엔진 시동**: 첫 지시 `5초 내에 엔진 시동을 거세요.` — 5초 안에 켜지 못하면 −5점 후 다음 단계 진행.
- **4개 항목 중 2개 무작위**: `운전 장치 조작 능력은 주차 브레이크를 그대로 둔 상태에서 4개 항목 중 2개 항목을 평가합니다.` — 기어변속 · 전조등 · 방향지시등 · 와이퍼 중 2개를 무작위로 뽑아 순서대로 출제(다시 하기 때도 새로 뽑음).
  - 기어변속: 10초 안에 `D(드라이브) → P(파킹)`
  - 전조등: 5초씩 3단계 — 하향등 켜기(차폭등만 켜면 미완료) → 상향등 → 하향등으로 전환해 끄기(OFF)
  - 방향지시등: 5초씩 2단계 — 지정 방향(좌/우 무작위) 켜기 → 끄기
  - 와이퍼: 5초씩 2단계 — 작동 → 끄기
- **감점 −5**: 단계 시간 초과·잘못된 조작(다른 장치·반대 방향)·주차브레이크 해제 시 −5점(단계별 1회, 중복 감점 방지). 감점 내역은 HUD 감점 로그와 전자채점판에 표시.
- **HUD**: 3D 화면 왼쪽 `기기조작 평가` 카드에 현재 지시 멘트·`지시 중`/`제한시간 5초` 상태·큰 카운트다운 숫자·진행 막대·`항목 1/2`·주차브레이크 유지 상태·감점 로그·`↻ 다시 하기 (새 2개)`·음성 안내(기본 OFF) 버튼. 412×900·360×800·1280×800·844×390에서 겹침 없음.
- **본체 기능연습 1단계** 「탑승 & 기기조작」의 key·문항·해설, 「자주 나오는 감점·실격 포인트」의 −5점 줄을 같은 규칙으로 동기화.
- 테스트 전용 URL 파라미터(문서화용): `?mk=gear,light`(항목 고정) · `?bdir=left|right`(방향지시등 방향 고정) · `?mkfast=1`(지시 읽기 시간 단축) · `?mkwait=0`(시작 대기 0) — 파라미터가 없으면 매번 무작위.

## 저장 데이터 (`localStorage`)

| 키 | 내용 |
|---|---|
| `unni.license` | 선택한 면허 종류 (`1` / `2`) |
| `unni.stats` | 실전 모의고사 응시 횟수·점수·최고 점수·기록 |
| `unni.notes` | 오답노트 (최대 300문항) |
| `unni.roadmap` | 6단계 완료 체크 (기존 5단계 저장값은 6단계로 자동 이전) |
| `unni.mode` | 유형별 풀기의 기본 모드 |
| `unni.sim` | 장내기능 실전 모드 기록 |
| `unni.plan` | 일정관리하기 — 시험 날짜·완료·메모·준비물 체크 |
| `cp_popup_hide_date` | 인트로 팝업 「오늘 하루 보지 않기」 날짜 |

## 출처

- 문제: 한국도로교통공단 「[2026년 11월 30일 시행] 1·2종보통, 대형·특수 학과시험 문제은행」 중 146문항
- 감점·실격 기준: 도로교통법 시행규칙 별표 24(2026.2.24 개정) 1·2종 보통 장내기능 기준
- 수수료: 한국도로교통공단 안전운전 통합민원(`safedriving.or.kr`) 안내 — 교통안전교육 무료, 신체검사 7,000원(1종 대형·특수 8,000원, 병원 상이), 학과 10,000원, 장내기능 25,000원, 연습면허 4,000원, 도로주행 30,000원, 운전면허증 10,000원(모바일 15,000원)
- 연습면허 동승자·표지: 도로교통법 시행규칙 제55조

무료 연습 · Instagram `@drive_unni` · YouTube `@운니tv`
