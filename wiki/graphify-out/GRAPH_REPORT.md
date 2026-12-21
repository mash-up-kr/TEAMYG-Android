# Graph Report - wiki  (2026-12-21)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 301 nodes · 553 edges · 24 communities (14 shown, 10 thin omitted)
- Extraction: 96% EXTRACTED · 2% INFERRED · 2% AMBIGUOUS · INFERRED: 9 edges (avg confidence: 0.81)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `efe4bad8`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- 토핑 배치 파이프라인
- parfait (제품)
- Toast
- 무한 파르페 토핑 배치·간격 정책 v0.2 (G-001)
- 캔버스
- Android 앱 출시 동작 v1.4.1
- 기능정의서 v5
- 계정
- 무한 파르페
- 서비스 공통 규칙 (2026-09-20)
- 4/16 회의록 — 친구 기반 일상 기록 앱
- 6/11 전체회의 — 용어 통일·나가기·탈퇴
- 8/27 전체회의 — 2차 UT 설계·인터뷰
- 닉네임 입력 유효성 규칙 열네 줄 (1~15자, 공백 규칙)
- 공통 로딩 정책 v0.1
- C-001 캔버스 정책 v0.3
- 서비스 공통 규칙 2026-09-20
- G-001 무한파르페 정책 v0.4
- G-001 무한파르페 정책설계 v0.2
- G-001 무한파르페 간격 정책 v0.1
- G-001 무한파르페 간격 정책 v0.2
- G-001 무한파르페 간격 정책 v0.3
- S-101 프로필 닉네임 컬러 규칙 v0.1
- S-101 프로필 닉네임 컬러 규칙 v0.3

## God Nodes (most connected - your core abstractions)
1. `캔버스` - 28 edges
2. `parfait (제품)` - 21 edges
3. `페이지 카탈로그` - 19 edges
4. `토핑 배치 파이프라인` - 19 edges
5. `무한 파르페` - 18 edges
6. `그룹` - 17 edges
7. `MVP 범위 제약` - 17 edges
8. `Toast` - 17 edges
9. `기능정의서 판본 이력` - 17 edges
10. `계정` - 16 edges

## Surprising Connections (you probably didn't know these)
- `초대 코드 복사 폐지, OS 공유로 대체` --conceptually_related_to--> `그룹`  [INFERRED]
  sources/src-figma-코멘트-결정-2026-12-21.md → concepts/group.md
- `카메라 화면 정책 v0.1 (C-101)` --references--> `C-001 캔버스 정책 v0.2`  [EXTRACTED]
  sources/src-C-101-카메라-화면-정책-v0.1.md → index.md
- `푸시 지양 방침` --conceptually_related_to--> `푸시알림 인앱 알림 제어 정책 v0.3 (S-105)`  [AMBIGUOUS]
  concepts/first-upload-problem.md → index.md
- `병합 캔버스 구조상 개별 기여분 분리 불가` --cites--> `서비스 공통 규칙 (2026-09-20)`  [EXTRACTED]
  concepts/canvas.md → index.md
- `Pre-Kickoff 회의록 (2026-04-01)` --references--> `parfait (제품)`  [EXTRACTED]
  sources/src-회의록-2026-04-01-Pre-Kickoff.md → entities/parfait.md

## Hyperedges (group relationships)
- **첫 업로드 부재 대책** — concepts_first_upload_problem, concepts_canvas_empty_state, concepts_first_upload_problem_home_widget, concepts_canvas_gallery_window_removal, concepts_first_upload_problem_no_push_policy [EXTRACTED 1.00]
- **Nametag-Chip 타입 기반 컬러 매핑** — concepts_account_nametag_chip, concepts_infinite_parfait_grouptag_chip, concepts_toast, sources_src_s_101_nickname_color_v0_4, sources_src_s_101_timestamp_color_v0_1 [EXTRACTED 1.00]
- **MVP에서 밀었다가 되돌린 항목** — concepts_mvp_scope_limits, concepts_canvas_external_sharing, concepts_push_notification, concepts_text_topping, concepts_canvas_gallery_window_removal, sources_src_push_inapp_control_v0_3 [EXTRACTED 1.00]
- **UX_1 최초 배치 흐름** — concepts_topping_placement_pipeline_c_101_camera, concepts_topping_placement_pipeline_c_102_gallery, concepts_topping_placement_pipeline_nukki, concepts_topping_placement_pipeline_c_104_area_selection, concepts_topping_placement_pipeline_c_105_arrange [EXTRACTED 1.00]
- **앱 진입 시 버전 확인과 업데이트 처리** — entities_parfait_splash, entities_parfait_force_update, sources_src_figma_changes_2026_12_21_a_001_update, sources_src_android_release_behavior_v1_4_1_optional_update [INFERRED 0.85]
- **기획 문서가 결정과 어긋나는 패턴** — synthesis_spec_version_history_decisions_before_table, synthesis_spec_version_history_vanishing_statements, synthesis_spec_version_history_two_tracks, synthesis_spec_version_history_reference_drift, synthesis_spec_version_history_scattered_decisions [INFERRED 0.85]
- **닉네임 정책 계열 (S-002/S-102 판본과 공통 규칙)** — sources_src_s_002_app_nickname_generation_policy_v0_1, sources_src_s_002_app_nickname_policy_2026_09_20, sources_src_s_002_app_nickname_policy_v0_2, sources_src_s_102_group_nickname_generation_policy_v0_1, sources_src_s_102_group_nickname_policy_2026_09_20, sources_src_s_102_nickname_policy_v0_2, sources_src_common_service_rules_2026_09_20 [EXTRACTED 0.95]
- **푸시 알림 정책 계열 (v0.1 → v0.4 + S-105 인앱 제어)** — sources_src_push_policy_v0_1_doc, sources_src_push_inapp_control_policy_v0_3_s_105, sources_src_push_policy_v0_4_p_06_bundle [EXTRACTED 0.95]
- **UX_1 토핑 추가·편집 플로우 개편 (배치+테두리 통합)** — sources_src_topping_stack_flow_improvement_2_2026_09_22_doc, sources_src_photo_edit_flow_v0_1_doc, sources_src_topping_center_align_angle_guide_snap_v0_1_doc, sources_src_photo_edit_flow_v0_1_c_105_arrange, sources_src_meeting_2026_09_29_doc [INFERRED 0.85]
- **제품 출발점 회의 (아이디어 → 아파트 → 누끼 캔버스 → 공유 0순위)** — sources_src_meeting_2026_04_01_doc, sources_src_meeting_2026_04_16_doc, sources_src_meeting_2026_04_23_doc, sources_src_meeting_2026_04_30_doc, sources_src_meeting_2026_05_09_doc, sources_src_meeting_2026_05_24_doc [INFERRED 0.80]
- **G-001 간격 정책 판본 사슬 (v0.1 → v0.2 → v0.3)** — sources_src_g_001_무한파르페_간격_정책_v0_1_gap_policy_v01, sources_src_g_001_무한파르페_간격_정책_v0_2_gap_policy_v02, sources_src_g_001_무한파르페_간격_정책_v0_3_gap_policy_v03 [EXTRACTED 0.95]

## Communities (24 total, 10 thin omitted)

### Community 0 - "토핑 배치 파이프라인"
Cohesion: 0.08
Nodes (40): 브랜드 동사 규칙 (쌓다 확정, 올리다 금지), 무한 파르페 폐기 검토와 유지 결정, 공지사항 NEW 칩 (14일 소멸, 기기 저장), UX_1의 C-104~C-106·C-301 ID 재사용, 화면 ID 체계, 토핑 배치 파이프라인, C-105-Arrange 배치 + 테두리 패널, 정렬 가이드와 자석 스냅 (+32 more)

### Community 1 - "parfait (제품)"
Cohesion: 0.11
Nodes (36): C-001-Empty 더미 이미지 연출, 첫 업로드 부재, 홈 화면 위젯 (iOS), 그룹, 초대 코드와 딥링크 공유, 그룹 최대 인원 12명, 그룹장 삭제, MVP 범위 제약 (+28 more)

### Community 2 - "Toast"
Cohesion: 0.09
Nodes (33): 실시간 동기화 + 10초 폴링, Spotlight, 푸시 지양 방침, 공지사항 (S-106), NEW 칩 (Chip-New), 공지 푸시를 쓰지 않는 이유: 정책·약관 동시 수정 비용, 푸시 알림, push-notification (푸시 알림) (+25 more)

### Community 3 - "무한 파르페 토핑 배치·간격 정책 v0.2 (G-001)"
Cohesion: 0.09
Nodes (33): 무한 파르페 간격 정책 v0.1 (G-001), 2-1-2-1 스태거 배치 패턴, 타입 체계 Type 1 / 2-Left / 2-Right, 무한 파르페 토핑 배치·간격 정책 v0.2 (G-001), 6타입 체계 Left-1~3 / Right-1~3, 지그재그 배치 패턴 (index % 2), 무한 파르페 간격 정책 v0.3 (G-001), 좌/우 인셋 4 (전체 템플릿 기준) (+25 more)

### Community 4 - "캔버스"
Cohesion: 0.11
Nodes (28): Dot Grid 배경 (20px vs 22px), 캔버스, C-301 배경 변경, 하루 경계 03:00 KST, 외부 공유 (영상 저장·인스타 스토리), 갤러리 03시 창 해제 실험, 편집 잠금을 버린 이유: 네트워크 지연과 매번 로딩, 본인 토핑만 편집 (+20 more)

### Community 5 - "Android 앱 출시 동작 v1.4.1"
Cohesion: 0.11
Nodes (23): C-101 카메라 촬영과 줌, C-102 갤러리, C-103-Error 폐지와 C-104 직행, C-104 대상 영역 선택과 수동 편집, 누끼 (온디바이스 배경 제거 단계), 누끼 이미지 20% 안전 여백, 토핑 (캔버스 위 결과물 객체), 강제 업데이트와 버전 확인 (+15 more)

### Community 6 - "기능정의서 v5"
Cohesion: 0.09
Nodes (23): 그룹명 정책 v0.1 (A-005), 캔버스 정책 v0.1 (C-001), 카메라 화면 정책 v0.1 (C-101), 이미지 렌더링 정책 v0.1 (공용), 누끼 이미지 정책 v0.1 (C-103-Selected), 누끼 편집 정책 v0.1 (C-104), 토핑 배치 정책 v0.1 (C-106), 캘린더 컴포넌트 정의 v0.1 (C-201) (+15 more)

### Community 7 - "계정"
Cohesion: 0.14
Nodes (18): 계정, Nametag-Chip 12종과 Default 상태, 초기 닉네임 자동 생성 (3000가지), 닉네임 두 층 (앱 / 그룹 내), 떠난 사람의 토핑 보존·익명화, 병합 캔버스 구조상 개별 기여분 분리 불가, Grouptag-Chip, A-005 그룹명 정책 v0.1 (+10 more)

### Community 8 - "무한 파르페"
Cohesion: 0.18
Nodes (15): 무한 파르페, 빈 토핑 템플릿 6종, 무한 파르페 유지 이유: 서비스 정체성, 지그재그 배치, 공통 로딩 정책 v0.1, Figma 주석 — 그룹 목록 (G-001), Figma 주석: Development 페이지, Empty 동작 명세 v0.3 (G-001-Empty) (+7 more)

### Community 9 - "서비스 공통 규칙 (2026-09-20)"
Cohesion: 0.23
Nodes (13): 초기 닉네임 자동 생성 (형용사 100 × 재료 30), 그룹 내 닉네임 초기값 공유 여부 상충, 탈퇴·나가기 시 토핑 익명화 보존, 스플래시 정책 v0.1 (A-001), 공통 로딩 정책 v0.1 (common), 서비스 공통 규칙 (2026-09-20), 앱 닉네임 생성 정책 v0.1 (S-002), S-002 앱닉네임 정책 (2026-09-20 노션판, v0.3) (+5 more)

### Community 10 - "4/16 회의록 — 친구 기반 일상 기록 앱"
Cohesion: 0.20
Nodes (10): Pre-Kickoff 회의록 (2026-04-01), 팀장 회의록 (2026-04-02) 로드맵, 4/9 회의록, 4/16 회의록 — 친구 기반 일상 기록 앱, 4/23 회의록 — 아파트 컨셉, 4/30 회의록 — MVP 우선순위 표, 5/7 회의록 — 기술 검토와 MVP 확정, 5/9 작업데이 — 방향성 재정립·설문 (+2 more)

### Community 11 - "6/11 전체회의 — 용어 통일·나가기·탈퇴"
Cohesion: 0.29
Nodes (8): 5/28 전체회의 — 편집 권한·서비스명 파르페, 자신이 올린 토핑만 편집 가능 규칙, 하루 경계 03시 (늦게 접속하는 유저), 6/4 전체회의 — 03시 경계·개발 제약, 6/11 전체회의 — 용어 통일·나가기·탈퇴, 6/18 전체회의 — 무한 파르페 정책 확정, 6/25 전체회의 — 디자인 분담, 7/9 전체회의 — SY-001-new 시안3

### Community 12 - "8/27 전체회의 — 2차 UT 설계·인터뷰"
Cohesion: 0.29
Nodes (7): UT 참가자 매일 리셋 미인지, 7/16 전체회의 — 1차 UT 설계와 발화록, 8/13 전체회의 — 공용 정책 위키, 8/27 전체회의 — 2차 UT 설계·인터뷰, 9/3 전체회의 — 2차 UT 후속 다섯 건, 9/10 전체회의 — 런칭데이 부스, 9/17 전체회의 — 튜토리얼 제거

### Community 13 - "닉네임 입력 유효성 규칙 열네 줄 (1~15자, 공백 규칙)"
Cohesion: 0.67
Nodes (3): 앱 닉네임 정책 v0.1 (S-002), 닉네임 입력 유효성 규칙 열네 줄 (1~15자, 공백 규칙), 닉네임 정책 v0.1 (S-102)

## Ambiguous Edges - Review These
- `토핑 편집자 확인 규칙 v0.1 (C-202)` → `Toast 공통 정책`  [AMBIGUOUS]
  sources/src-C-202-토핑-편집자-확인-규칙-v0.1.md · relation: references
- `G-001 토핑 정책 v0.1` → `G-001 무한파르페 정책 v0.4`  [AMBIGUOUS]
  concepts/infinite-parfait.md · relation: conceptually_related_to
- `푸시알림 인앱 알림 제어 정책 v0.3 (S-105)` → `푸시 지양 방침`  [AMBIGUOUS]
  concepts/first-upload-problem.md · relation: conceptually_related_to
- `앱 닉네임 생성 정책 v0.1 (S-002)` → `앱 닉네임 정책 v0.2 (S-002)`  [AMBIGUOUS]
  sources/src-S-002-앱닉네임-정책-v0.2.md · relation: references
- `C-001-Empty 동작 명세 v0.1` → `앱 출시 동작 v1.4.1 (Android)`  [AMBIGUOUS]
  concepts/canvas.md · relation: conceptually_related_to
- `G-001 무한파르페 정책설계 v0.3` → `G-001 그룹 토핑 템플릿 정책 v0.2`  [AMBIGUOUS]
  concepts/infinite-parfait.md · relation: conceptually_related_to
- `G-001-Empty 동작 명세 v0.3` → `G-001-Empty 툴팁 노출 조건 정책 v0.1`  [AMBIGUOUS]
  concepts/infinite-parfait.md · relation: conceptually_related_to
- `S-101 그룹칩 타임스탬프 컬러 규칙 v0.1` → `Figma 디자인 가이드 (2026-12-21)`  [AMBIGUOUS]
  concepts/infinite-parfait.md · relation: conceptually_related_to
- `C-202 토핑 편집자 확인 규칙 v0.1` → `사진 편집 플로우 v0.1`  [AMBIGUOUS]
  concepts/canvas.md · relation: conceptually_related_to
- `BL_1 텍스트 업로드 기능 추가 정책 v0.1` → `텍스트 업로드 후 수정 불가`  [AMBIGUOUS]
  concepts/text-topping.md · relation: conceptually_related_to
- `앱 출시 동작 v1.4.1 (Android)` → `그룹 최대 인원 12명`  [AMBIGUOUS]
  concepts/group.md · relation: conceptually_related_to
- `회의록 2026-07-16 회의 (1차 UT)` → `실시간 동기화 + 10초 폴링`  [AMBIGUOUS]
  concepts/canvas.md · relation: conceptually_related_to
- `C-103-Error 폐지와 C-104 직행` → `기능정의서 v7 (마지막 판본)`  [AMBIGUOUS]
  concepts/topping-placement-pipeline.md · relation: conceptually_related_to

## Knowledge Gaps
- **52 isolated node(s):** `캘린더 컴포넌트 정의 v0.1 (C-201)`, `G-001 무한파르페 정책설계 v0.2`, `G-001 무한파르페 간격 정책 v0.1`, `G-001 무한파르페 간격 정책 v0.2`, `G-001 무한파르페 간격 정책 v0.3` (+47 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **10 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **What is the exact relationship between `토핑 편집자 확인 규칙 v0.1 (C-202)` and `Toast 공통 정책`?**
  _Edge tagged AMBIGUOUS (relation: references) - confidence is low._
- **What is the exact relationship between `G-001 토핑 정책 v0.1` and `G-001 무한파르페 정책 v0.4`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._
- **What is the exact relationship between `푸시알림 인앱 알림 제어 정책 v0.3 (S-105)` and `푸시 지양 방침`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._
- **What is the exact relationship between `앱 닉네임 생성 정책 v0.1 (S-002)` and `앱 닉네임 정책 v0.2 (S-002)`?**
  _Edge tagged AMBIGUOUS (relation: references) - confidence is low._
- **What is the exact relationship between `C-001-Empty 동작 명세 v0.1` and `앱 출시 동작 v1.4.1 (Android)`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._
- **What is the exact relationship between `G-001 무한파르페 정책설계 v0.3` and `G-001 그룹 토핑 템플릿 정책 v0.2`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._
- **What is the exact relationship between `G-001-Empty 동작 명세 v0.3` and `G-001-Empty 툴팁 노출 조건 정책 v0.1`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._