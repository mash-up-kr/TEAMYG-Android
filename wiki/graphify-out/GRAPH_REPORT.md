# Graph Report - wiki  (2026-12-21)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 306 nodes · 540 edges · 28 communities (13 shown, 15 thin omitted)
- Extraction: 96% EXTRACTED · 4% INFERRED · 1% AMBIGUOUS · INFERRED: 19 edges (avg confidence: 0.82)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `8926da0f`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Toast 공통 정책
- 기능정의서 판본 이력
- 10/6 전체회의 — 첫 업로드 부재·텍스트 저장
- 페이지 카탈로그
- 무한 파르페
- 앱 닉네임 생성 정책 v0.1 (S-002)
- 기능정의서 v6 (2026-07-23)
- 화면 ID 체계
- 캔버스
- 6/11 전체회의 — 용어 통일·나가기·탈퇴
- 4/16 회의록 — 친구 기반 일상 기록 앱
- 이미지 렌더링 정책 v0.1 (공용)
- 닉네임 입력 유효성 규칙 열네 줄 (1~15자, 공백 규칙)
- C-103-Selected 누끼 이미지 정책 v0.1
- 공통 로딩 정책 v0.1
- S-105 알림 설정 화면
- Dot Grid 배경 (20px vs 22px)
- 탈퇴·나가기 시 토핑 익명화 보존
- C-001 캔버스 정책 v0.3
- 서비스 공통 규칙 2026-09-20
- A-001-Update 강제 업데이트 모달
- 신고·탈퇴 완료 토스트 문구
- G-001 무한파르페 정책 v0.4
- G-001 무한파르페 정책설계 v0.2
- 푸시알림 정책 v0.1
- 열람·편집 중 억제 규칙 폐기 (운영 미동작)
- S-101 프로필 닉네임 컬러 규칙 v0.1
- S-101 프로필 닉네임 컬러 규칙 v0.3

## God Nodes (most connected - your core abstractions)
1. `기능정의서 판본 이력` - 41 edges
2. `페이지 카탈로그` - 22 edges
3. `캔버스` - 19 edges
4. `무한 파르페` - 18 edges
5. `parfait` - 18 edges
6. `개요` - 16 edges
7. `MVP 범위 제약` - 15 edges
8. `화면 ID 체계` - 14 edges
9. `앱 출시 동작 v1.4.1` - 14 edges
10. `그룹` - 13 edges

## Surprising Connections (you probably didn't know these)
- `C-202 토핑 편집자 확인 규칙 v0.1` --semantically_similar_to--> `Toast 공통 정책`  [INFERRED] [semantically similar]
  synthesis/spec-version-history.md → sources/src-Toast-공통-정책.md
- `C-103-Error 폐지, C-104 직행` --conceptually_related_to--> `기능정의서_MVP v7 (2026-09-21)`  [AMBIGUOUS]
  concepts/topping-placement-pipeline.md → sources/src-기능정의서-v7.md
- `무한 파르페 정책 설계 v0.3 (G-001)` --references--> `무한 파르페`  [EXTRACTED]
  sources/src-G-001-무한파르페-정책설계-v0.3.md → concepts/infinite-parfait.md
- `S-002 앱닉네임 정책 v0.2` --references--> `앱 닉네임 생성 정책 v0.1 (S-002)`  [AMBIGUOUS]
  synthesis/spec-version-history.md → sources/src-S-002-앱-닉네임-생성-정책-v0.1.md
- `Figma 주석 — 앱 사이드 메뉴 (S-00n)` --references--> `화면 ID 체계`  [EXTRACTED]
  sources/src-figma-주석-앱-사이드-메뉴-S-00n.md → concepts/screen-id-scheme.md

## Hyperedges (group relationships)
- **제품을 지탱하는 세 단위** — concepts_account, concepts_group, concepts_canvas, entities_parfait [EXTRACTED 1.00]
- **공개 법적 고지 문서와 고지 채널** — sources_src_terms_of_service_2026_10_19, sources_src_privacy_policy_2026_10_19, sources_src_csae_child_safety_2026_10_06, concepts_notice_board [INFERRED 0.85]
- **서버 종료 대비** — concepts_mvp_scope_limits_service_extension, concepts_mvp_scope_limits_solo_space, sources_src_meeting_2026_11_17, sources_src_meeting_2026_11_24, sources_src_terms_of_service_2026_10_19 [EXTRACTED 1.00]
- **기능정의서 판본 계보 v2~v8** — sources_src_gineungjeonguiseo_v2, sources_src_gineungjeonguiseo_v3, sources_src_gineungjeonguiseo_v4, sources_src_gineungjeonguiseo_v5, sources_src_gineungjeonguiseo_v6, sources_src_gineungjeonguiseo_v7, sources_src_gineungjeonguiseo_v8 [EXTRACTED 1.00]
- **G-001 정책 문서의 분화와 재통합** — sources_src_g_001_policy_design, sources_src_g_001_spacing_policy_v0_1, sources_src_g_001_topping_policy_v0_1, sources_src_g_001_spacing_policy_v0_2, sources_src_g_001_policy_design_v0_2 [EXTRACTED 1.00]
- **같은 닉네임 유효성 규칙을 든 문서들** — sources_src_s_002_app_nickname_policy_v0_1, sources_src_s_002_app_nickname_policy_v0_2, sources_src_s_102_nickname_policy_v0_1, sources_src_s_102_nickname_policy_v0_2, sources_src_s_002_nickname_generation_policy_v0_1, sources_src_s_102_group_nickname_generation_policy_v0_1 [EXTRACTED 1.00]
- **UX_1 사진 토핑 최초 배치 흐름** — concepts_topping_placement_pipeline_cutout, concepts_topping_placement_pipeline_c_104, concepts_topping_placement_pipeline_c_105_arrange [EXTRACTED 1.00]
- **닉네임 정책 계열 (S-002/S-102 판본과 공통 규칙)** — sources_src_s_002_app_nickname_generation_policy_v0_1, sources_src_s_002_app_nickname_policy_2026_09_20, sources_src_s_002_app_nickname_policy_v0_2, sources_src_s_102_group_nickname_generation_policy_v0_1, sources_src_s_102_group_nickname_policy_2026_09_20, sources_src_s_102_nickname_policy_v0_2 [EXTRACTED 0.95]
- **푸시 알림 정책 계열 (v0.1 → v0.4 + S-105 인앱 제어)** — sources_src_push_policy_v0_1_doc, sources_src_push_inapp_control_policy_v0_3_s_105, sources_src_push_policy_v0_4_p_06_bundle [EXTRACTED 0.95]
- **UX_1 토핑 추가·편집 플로우 개편 (배치+테두리 통합)** — sources_src_topping_stack_flow_improvement_2_2026_09_22_doc, sources_src_photo_edit_flow_v0_1_doc, sources_src_topping_center_align_angle_guide_snap_v0_1_doc, sources_src_photo_edit_flow_v0_1_c_105_arrange, sources_src_meeting_2026_09_29_doc [INFERRED 0.85]
- **제품 출발점 회의 (아이디어 → 아파트 → 누끼 캔버스 → 공유 0순위)** — sources_src_meeting_2026_04_01_doc, sources_src_meeting_2026_04_16_doc, sources_src_meeting_2026_04_23_doc, sources_src_meeting_2026_04_30_doc, sources_src_meeting_2026_05_09_doc, sources_src_meeting_2026_05_24_doc [INFERRED 0.80]
- **G-001 간격 정책 판본 사슬 (v0.1 → v0.2 → v0.3)** — sources_src_g_001_무한파르페_간격_정책_v0_1_gap_policy_v01, sources_src_g_001_무한파르페_간격_정책_v0_2_gap_policy_v02, sources_src_g_001_무한파르페_간격_정책_v0_3_gap_policy_v03 [EXTRACTED 0.95]

## Communities (28 total, 15 thin omitted)

### Community 0 - "Toast 공통 정책"
Cohesion: 0.07
Nodes (42): Toast, 캔버스 변경 안내: 액션별 Toast 대 단일 알림, Toast 2초 노출과 스택, 토핑 편집자 확인 규칙 v0.1 (C-202), C-202 토핑 편집자 확인 규칙 v0.1, Toast 위치 y=121 통일, 무한 파르페 간격 정책 v0.1 (G-001), 2-1-2-1 스태거 배치 패턴 (+34 more)

### Community 1 - "기능정의서 판본 이력"
Cohesion: 0.09
Nodes (41): 계정, 단일 기기 로그인, 탈퇴와 soft delete, 실시간 동기화 + 10초 폴링, 푸시 지양 방침, 그룹, 초대 코드·딥링크·시스템 공유, 병합 캔버스라 개별 기여분을 뗄 수 없음 (+33 more)

### Community 2 - "10/6 전체회의 — 첫 업로드 부재·텍스트 저장"
Cohesion: 0.07
Nodes (36): 브랜드 동사 규칙 (쌓다 확정, 올리다 금지), 무한 파르페 폐기 검토와 유지 결정, 공지사항 NEW 칩 (14일 소멸, 기기 저장), UX_1의 C-104~C-106·C-301 ID 재사용, C-001-Empty 동작 명세 v0.1, C-001-Empty 카피, 빈 캔버스 더미 이미지·글자 강조 연출, Empty의 정의 = 토핑 0개 (+28 more)

### Community 3 - "페이지 카탈로그"
Cohesion: 0.15
Nodes (32): 외부 공유 (영상 저장·스토리 공유), 첫 업로드 부재, C-001-Empty 더미 이미지, 홈 화면 위젯 (iOS), 그룹 최대 12명, MVP 범위 제약, 서비스 연장 여부, 혼자 공간 (1인 캔버스) (+24 more)

### Community 4 - "무한 파르페"
Cohesion: 0.08
Nodes (29): Nametag-Chip 12종과 Default, 무한 파르페, 빈 토핑 템플릿 6종, Grouptag-Chip, 무한 파르페 유지 이유: 서비스 정체성, 지그재그 배치, 디저트 은유, Figma 주석 — 그룹 목록 (G-001) (+21 more)

### Community 5 - "앱 닉네임 생성 정책 v0.1 (S-002)"
Cohesion: 0.12
Nodes (23): 초기 닉네임 자동 생성 (형용사 100 × 재료 30), 그룹 내 닉네임 초기값 공유 여부 상충, 닉네임 두 층 (앱 / 그룹 내), A-001 스플래시 정책 v0.1, A-005 그룹명 정책 v0.1, 공통 로딩 정책 v0.1, G-001-Empty 툴팁 노출 조건 정책 v0.1, 그룹 토핑 템플릿 정책 v0.1 (G-001) (+15 more)

### Community 6 - "기능정의서 v6 (2026-07-23)"
Cohesion: 0.13
Nodes (22): 하루 경계 03:00 KST, 아파트 컨셉, C-001 캔버스 정책 v0.1, C-001 캔버스 정책 v0.2, C-101 카메라 화면 정책 v0.1, C-201 캘린더 정책 v0.1, 기능정의서 v2 (2026-05-30), 기능정의서 v3 (2026-06-07) (+14 more)

### Community 7 - "화면 ID 체계"
Cohesion: 0.12
Nodes (22): UX_1 토핑 쌓기 플로우 개선, 튜토리얼 제거 방향, 화면 ID 체계, 화면 코드 분리: 클릭 이벤트 데이터 수집, 접미사 ID, UX_1 화면 ID 재지정 (C-104~C-106, C-301), 토핑 배치 파이프라인, C-103-Error 폐지, C-104 직행 (+14 more)

### Community 8 - "캔버스"
Cohesion: 0.17
Nodes (12): 캔버스, 편집 잠금 대신 본인 편집을 고른 이유, 본인 토핑만 편집, 텍스트 토핑, 글자 수 상한 500자, 텍스트 업로드 후 수정 불가, 텍스트 개체 저장 (이미지 합성 안 함), C-001 캔버스 정책 v0.3 (+4 more)

### Community 9 - "6/11 전체회의 — 용어 통일·나가기·탈퇴"
Cohesion: 0.20
Nodes (11): 5/21 전체회의 — C-106 수정 가능, 5/23 인터뷰 세션, 5/24 플랫폼장회의 — 인터뷰 인사이트·Is/Is Not, 5/28 전체회의 — 편집 권한·서비스명 파르페, 자신이 올린 토핑만 편집 가능 규칙, 하루 경계 03시 (늦게 접속하는 유저), 6/4 전체회의 — 03시 경계·개발 제약, 6/11 전체회의 — 용어 통일·나가기·탈퇴 (+3 more)

### Community 10 - "4/16 회의록 — 친구 기반 일상 기록 앱"
Cohesion: 0.20
Nodes (10): Pre-Kickoff 회의록 (2026-04-01), 팀장 회의록 (2026-04-02) 로드맵, 4/9 회의록, 4/16 회의록 — 친구 기반 일상 기록 앱, 4/23 회의록 — 아파트 컨셉, 4/30 회의록 — MVP 우선순위 표, 5/7 회의록 — 기술 검토와 MVP 확정, 5/9 작업데이 — 방향성 재정립·설문 (+2 more)

### Community 11 - "이미지 렌더링 정책 v0.1 (공용)"
Cohesion: 0.50
Nodes (5): 이미지 렌더링 정책 v0.1 (공용), 누끼 이미지 정책 v0.1 (C-103-Selected), 누끼 편집 정책 v0.1 (C-104), C-106 토핑 배치 정책 v0.1, 근거: 모바일 최소 터치 권장 규격 48px

### Community 12 - "닉네임 입력 유효성 규칙 열네 줄 (1~15자, 공백 규칙)"
Cohesion: 0.67
Nodes (3): 앱 닉네임 정책 v0.1 (S-002), 닉네임 입력 유효성 규칙 열네 줄 (1~15자, 공백 규칙), 닉네임 정책 v0.1 (S-102)

## Ambiguous Edges - Review These
- `토핑 편집자 확인 규칙 v0.1 (C-202)` → `Toast 공통 정책`  [AMBIGUOUS]
  sources/src-C-202-토핑-편집자-확인-규칙-v0.1.md · relation: references
- `앱 닉네임 생성 정책 v0.1 (S-002)` → `S-002 앱닉네임 정책 v0.2`  [AMBIGUOUS]
  sources/src-S-002-앱닉네임-정책-v0.2.md · relation: references
- `기능정의서_MVP v7 (2026-09-21)` → `C-103-Error 폐지, C-104 직행`  [AMBIGUOUS]
  concepts/topping-placement-pipeline.md · relation: conceptually_related_to
- `푸시 지양 방침` → `활동 알림은 리텐션 엔진`  [AMBIGUOUS]
  concepts/first-upload-problem.md · relation: conceptually_related_to
- `혼자 공간 (1인 캔버스)` → `싱글 플레이어 모드`  [AMBIGUOUS]
  concepts/mvp-scope-limits.md · relation: semantically_similar_to

## Knowledge Gaps
- **64 isolated node(s):** `G-001 무한파르페 정책설계 v0.2`, `G-001 무한파르페 간격 정책 v0.1`, `S-101 프로필 닉네임 컬러 규칙 v0.1`, `S-101 프로필 닉네임 컬러 규칙 v0.2`, `S-101 프로필 닉네임 컬러 규칙 v0.3` (+59 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **15 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **What is the exact relationship between `토핑 편집자 확인 규칙 v0.1 (C-202)` and `Toast 공통 정책`?**
  _Edge tagged AMBIGUOUS (relation: references) - confidence is low._
- **What is the exact relationship between `앱 닉네임 생성 정책 v0.1 (S-002)` and `S-002 앱닉네임 정책 v0.2`?**
  _Edge tagged AMBIGUOUS (relation: references) - confidence is low._
- **What is the exact relationship between `기능정의서_MVP v7 (2026-09-21)` and `C-103-Error 폐지, C-104 직행`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._
- **What is the exact relationship between `푸시 지양 방침` and `활동 알림은 리텐션 엔진`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._
- **What is the exact relationship between `혼자 공간 (1인 캔버스)` and `싱글 플레이어 모드`?**
  _Edge tagged AMBIGUOUS (relation: semantically_similar_to) - confidence is low._
- **Why does `기능정의서 판본 이력` connect `기능정의서 판본 이력` to `Toast 공통 정책`, `10/6 전체회의 — 첫 업로드 부재·텍스트 저장`, `페이지 카탈로그`, `무한 파르페`, `앱 닉네임 생성 정책 v0.1 (S-002)`, `기능정의서 v6 (2026-07-23)`, `화면 ID 체계`, `캔버스`, `6/11 전체회의 — 용어 통일·나가기·탈퇴`, `이미지 렌더링 정책 v0.1 (공용)`?**
  _High betweenness centrality (0.429) - this node is a cross-community bridge._
- **Why does `Toast 공통 정책` connect `Toast 공통 정책` to `기능정의서 판본 이력`, `이미지 렌더링 정책 v0.1 (공용)`?**
  _High betweenness centrality (0.201) - this node is a cross-community bridge._