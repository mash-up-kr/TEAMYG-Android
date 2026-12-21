# Graph Report - wiki  (2026-12-21)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 256 nodes · 382 edges · 28 communities (13 shown, 15 thin omitted)
- Extraction: 97% EXTRACTED · 2% INFERRED · 1% AMBIGUOUS · INFERRED: 7 edges (avg confidence: 0.81)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `49e4994c`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- 캔버스
- 무한 파르페 토핑 배치·간격 정책 v0.2 (G-001)
- [BL_1] 텍스트 업로드 기능 추가 정책 v0.1
- Toast
- 제품의 기원
- 첫 업로드 부재
- 앱 닉네임 생성 정책 v0.1 (S-002)
- 4/16 회의록 — 친구 기반 일상 기록 앱
- 무한 파르페
- 그룹명 정책 v0.1 (A-005)
- C-105-Arrange 배치와 테두리 패널
- 6/11 전체회의 — 용어 통일·나가기·탈퇴
- 닉네임 입력 유효성 규칙 열네 줄 (1~15자, 공백 규칙)
- 공통 로딩 정책 v0.1
- S-105 알림 설정 화면
- Dot Grid 배경 (20px vs 22px)
- 탈퇴·나가기 시 토핑 익명화 보존
- 목적 (purpose)
- C-001 캔버스 정책 v0.3
- 서비스 공통 규칙 2026-09-20
- G-001 무한파르페 정책 v0.4
- G-001 무한파르페 정책설계 v0.2
- G-001 무한파르페 간격 정책 v0.1
- G-001 무한파르페 간격 정책 v0.2
- G-001 무한파르페 간격 정책 v0.3
- 열람·편집 중 억제 규칙 폐기 (운영 미동작)
- S-101 프로필 닉네임 컬러 규칙 v0.1
- S-101 프로필 닉네임 컬러 규칙 v0.3

## God Nodes (most connected - your core abstractions)
1. `캔버스` - 25 edges
2. `그룹` - 20 edges
3. `parfait (제품)` - 18 edges
4. `MVP 범위 제약` - 16 edges
5. `화면 ID 체계` - 15 edges
6. `기능정의서_MVP v7 (2026-09-21)` - 15 edges
7. `기능정의서 판본 이력` - 15 edges
8. `기능정의서_MVP v8 (2026-12-21)` - 14 edges
9. `토핑 배치 파이프라인` - 13 edges
10. `무한 파르페` - 10 edges

## Surprising Connections (you probably didn't know these)
- `C-103-Error 폐지, C-104 직행` --conceptually_related_to--> `기능정의서_MVP v7 (2026-09-21)`  [AMBIGUOUS]
  concepts/topping-placement-pipeline.md → sources/src-기능정의서-v7.md
- `무한 파르페 정책 설계 v0.3 (G-001)` --references--> `무한 파르페`  [EXTRACTED]
  sources/src-G-001-무한파르페-정책설계-v0.3.md → concepts/infinite-parfait.md
- `Figma 주석 — 앱 사이드 메뉴 (S-00n)` --references--> `화면 ID 체계`  [EXTRACTED]
  sources/src-figma-주석-앱-사이드-메뉴-S-00n.md → concepts/screen-id-scheme.md
- `사진 삭제 플로우 v0.1 (C-105-Arrange)` --references--> `토핑 배치 파이프라인`  [EXTRACTED]
  sources/src-사진-삭제-플로우-v0.1.md → concepts/topping-placement-pipeline.md
- `Pre-Kickoff 회의록 (2026-04-01)` --references--> `parfait (제품)`  [EXTRACTED]
  sources/src-회의록-2026-04-01-Pre-Kickoff.md → entities/parfait.md

## Hyperedges (group relationships)
- **UX_1 사진 토핑 최초 배치 흐름** — concepts_canvas_canvas_menu, concepts_topping_placement_pipeline_cutout, concepts_topping_placement_pipeline_c_104, concepts_topping_placement_pipeline_c_105_arrange [EXTRACTED 1.00]
- **MVP 밖으로 밀었다가 되돌린 것** — concepts_mvp_scope_limits_external_sharing, concepts_canvas_gallery_window, concepts_group_g_002, concepts_topping_placement_pipeline_c_104, sources_src_v7_push [EXTRACTED 1.00]
- **제품을 지탱하는 핵심 구조** — entities_parfait, concepts_group, concepts_canvas, concepts_topping_placement_pipeline [INFERRED 0.85]
- **첫 업로드 부재 대책** — concepts_first_upload_problem, concepts_canvas_empty_state, concepts_first_upload_problem_home_widget, concepts_first_upload_problem_no_push_policy [EXTRACTED 1.00]
- **Nametag-Chip 타입 기반 컬러 매핑** — concepts_account_nametag_chip, concepts_infinite_parfait_grouptag_chip, concepts_toast [EXTRACTED 1.00]
- **닉네임 정책 계열 (S-002/S-102 판본과 공통 규칙)** — sources_src_s_002_app_nickname_generation_policy_v0_1, sources_src_s_002_app_nickname_policy_2026_09_20, sources_src_s_002_app_nickname_policy_v0_2, sources_src_s_102_group_nickname_generation_policy_v0_1, sources_src_s_102_group_nickname_policy_2026_09_20, sources_src_s_102_nickname_policy_v0_2 [EXTRACTED 0.95]
- **푸시 알림 정책 계열 (v0.1 → v0.4 + S-105 인앱 제어)** — sources_src_push_policy_v0_1_doc, sources_src_push_inapp_control_policy_v0_3_s_105, sources_src_push_policy_v0_4_p_06_bundle [EXTRACTED 0.95]
- **UX_1 토핑 추가·편집 플로우 개편 (배치+테두리 통합)** — sources_src_topping_stack_flow_improvement_2_2026_09_22_doc, sources_src_photo_edit_flow_v0_1_doc, sources_src_topping_center_align_angle_guide_snap_v0_1_doc, sources_src_photo_edit_flow_v0_1_c_105_arrange, sources_src_meeting_2026_09_29_doc [INFERRED 0.85]
- **제품 출발점 회의 (아이디어 → 아파트 → 누끼 캔버스 → 공유 0순위)** — sources_src_meeting_2026_04_01_doc, sources_src_meeting_2026_04_16_doc, sources_src_meeting_2026_04_23_doc, sources_src_meeting_2026_04_30_doc, sources_src_meeting_2026_05_09_doc, sources_src_meeting_2026_05_24_doc [INFERRED 0.80]
- **G-001 간격 정책 판본 사슬 (v0.1 → v0.2 → v0.3)** — sources_src_g_001_무한파르페_간격_정책_v0_1_gap_policy_v01, sources_src_g_001_무한파르페_간격_정책_v0_2_gap_policy_v02, sources_src_g_001_무한파르페_간격_정책_v0_3_gap_policy_v03 [EXTRACTED 0.95]

## Communities (28 total, 15 thin omitted)

### Community 0 - "캔버스"
Cohesion: 0.08
Nodes (55): 캔버스, 과거 캔버스 캘린더 (C-201), Canvas-Menu (추가 + / 배경 변경), 하루의 경계 03:00 KST (마감·생성), 03시 근거: 늦게 접속하는 유저, C-001-Empty 더미 이미지 연출, 갤러리 03시 창 해제 실험, Canvas-Area 9:16 레이아웃 (+47 more)

### Community 1 - "무한 파르페 토핑 배치·간격 정책 v0.2 (G-001)"
Cohesion: 0.09
Nodes (33): 무한 파르페 간격 정책 v0.1 (G-001), 2-1-2-1 스태거 배치 패턴, 타입 체계 Type 1 / 2-Left / 2-Right, 무한 파르페 토핑 배치·간격 정책 v0.2 (G-001), 6타입 체계 Left-1~3 / Right-1~3, 지그재그 배치 패턴 (index % 2), 무한 파르페 간격 정책 v0.3 (G-001), 좌/우 인셋 4 (전체 템플릿 기준) (+25 more)

### Community 2 - "[BL_1] 텍스트 업로드 기능 추가 정책 v0.1"
Cohesion: 0.11
Nodes (29): 브랜드 동사 규칙 (쌓다 확정, 올리다 금지), 무한 파르페 폐기 검토와 유지 결정, 공지사항 NEW 칩 (14일 소멸, 기기 저장), UX_1의 C-104~C-106·C-301 ID 재사용, [BL_1] 텍스트 업로드 기능 추가 정책 v0.1, C-001-Empty 카피, Figma 주석 — 앱 사이드 메뉴 (S-00n), Figma 주석 — 그룹 사이드 메뉴 (S-10n) (+21 more)

### Community 3 - "Toast"
Cohesion: 0.10
Nodes (25): 계정, Nametag-Chip 12종과 Default 상태, 초기 닉네임 자동 생성 (3000가지), 닉네임 두 층 (앱 / 그룹 내), Grouptag-Chip, 공지사항 (S-106), NEW 칩 (Chip-New), 푸시 알림 (+17 more)

### Community 4 - "제품의 기원"
Cohesion: 0.12
Nodes (17): 무한 파르페 유지 이유: 서비스 정체성, 제품의 기원, 아파트 컨셉, 싱글 플레이어 모드, 대상 사용자, 친밀한 폐쇄 그룹 가설, UT 참가자 매일 리셋 미인지, 완벽한 피드 전시 피로 (+9 more)

### Community 5 - "첫 업로드 부재"
Cohesion: 0.15
Nodes (14): 첫 업로드 부재, 홈 화면 위젯 (iOS), 푸시 지양 방침, 공지 푸시를 쓰지 않는 이유: 정책·약관 동시 수정 비용, Android 앱 출시 동작 v1.4.1, 문서와 다르게 나간 동작, 선택 업데이트 모달, 스토어 리뷰 요청 조건 (+6 more)

### Community 6 - "앱 닉네임 생성 정책 v0.1 (S-002)"
Cohesion: 0.24
Nodes (12): 초기 닉네임 자동 생성 (형용사 100 × 재료 30), 그룹 내 닉네임 초기값 공유 여부 상충, 스플래시 정책 v0.1 (A-001), 공통 로딩 정책 v0.1 (common), 무한 파르페 정책 설계 v0.3 (G-001), 앱 닉네임 생성 정책 v0.1 (S-002), S-002 앱닉네임 정책 (2026-09-20 노션판, v0.3), 앱 닉네임 정책 v0.2 (S-002) (+4 more)

### Community 7 - "4/16 회의록 — 친구 기반 일상 기록 앱"
Cohesion: 0.17
Nodes (12): push-notification (푸시 알림), Pre-Kickoff 회의록 (2026-04-01), 팀장 회의록 (2026-04-02) 로드맵, 4/9 회의록, 4/16 회의록 — 친구 기반 일상 기록 앱, 4/23 회의록 — 아파트 컨셉, 4/30 회의록 — MVP 우선순위 표, 5/7 회의록 — 기술 검토와 MVP 확정 (+4 more)

### Community 8 - "무한 파르페"
Cohesion: 0.18
Nodes (11): 무한 파르페, 빈 토핑 템플릿 6종, 지그재그 배치, 텍스트 토핑, 글자 수 상한 500자, 텍스트 업로드 후 수정 불가, 텍스트 개체 저장 (이미지 합성 안 함), Figma 주석 — 그룹 목록 (G-001) (+3 more)

### Community 9 - "그룹명 정책 v0.1 (A-005)"
Cohesion: 0.18
Nodes (11): 그룹명 정책 v0.1 (A-005), 캔버스 정책 v0.1 (C-001), 카메라 화면 정책 v0.1 (C-101), 캘린더 컴포넌트 정의 v0.1 (C-201), G-001-Empty 툴팁 노출 조건 정책 v0.1, 그룹 토핑 템플릿 정책 v0.1 (G-001), 그룹 토핑 템플릿 정책 v0.2 (G-001), G-001 무한파르페 정책설계 (06-13) (+3 more)

### Community 10 - "C-105-Arrange 배치와 테두리 패널"
Cohesion: 0.22
Nodes (9): 편집 잠금 기각: 네트워크 지연과 매번 로딩, 본인 토핑만 편집, 실시간 동기화 + 10초 폴링, Spotlight와 작성자 Toast (C-202), 나가기·탈퇴 시 토핑 익명화 보존, 병합 캔버스에서 개별 기여분 분리 불가, C-105-Arrange 배치와 테두리 패널, 정렬 가이드와 자석 스냅 (+1 more)

### Community 11 - "6/11 전체회의 — 용어 통일·나가기·탈퇴"
Cohesion: 0.29
Nodes (8): 5/28 전체회의 — 편집 권한·서비스명 파르페, 자신이 올린 토핑만 편집 가능 규칙, 하루 경계 03시 (늦게 접속하는 유저), 6/4 전체회의 — 03시 경계·개발 제약, 6/11 전체회의 — 용어 통일·나가기·탈퇴, 6/18 전체회의 — 무한 파르페 정책 확정, 6/25 전체회의 — 디자인 분담, 7/9 전체회의 — SY-001-new 시안3

### Community 12 - "닉네임 입력 유효성 규칙 열네 줄 (1~15자, 공백 규칙)"
Cohesion: 0.67
Nodes (3): 앱 닉네임 정책 v0.1 (S-002), 닉네임 입력 유효성 규칙 열네 줄 (1~15자, 공백 규칙), 닉네임 정책 v0.1 (S-102)

## Ambiguous Edges - Review These
- `토핑 편집자 확인 규칙 v0.1 (C-202)` → `Toast 공통 정책`  [AMBIGUOUS]
  sources/src-C-202-토핑-편집자-확인-규칙-v0.1.md · relation: references
- `앱 닉네임 생성 정책 v0.1 (S-002)` → `앱 닉네임 정책 v0.2 (S-002)`  [AMBIGUOUS]
  sources/src-S-002-앱닉네임-정책-v0.2.md · relation: references
- `기능정의서_MVP v7 (2026-09-21)` → `C-103-Error 폐지, C-104 직행`  [AMBIGUOUS]
  concepts/topping-placement-pipeline.md · relation: conceptually_related_to
- `하루의 경계 03:00 KST (마감·생성)` → `과거 캔버스 캘린더 (C-201)`  [AMBIGUOUS]
  concepts/canvas.md · relation: conceptually_related_to
- `Spotlight와 작성자 Toast (C-202)` → `C-105-Arrange 배치와 테두리 패널`  [AMBIGUOUS]
  concepts/canvas.md · relation: conceptually_related_to

## Knowledge Gaps
- **75 isolated node(s):** `카메라 화면 정책 v0.1 (C-101)`, `토핑 배치 정책 v0.1 (C-106)`, `캘린더 컴포넌트 정의 v0.1 (C-201)`, `G-001 무한파르페 정책설계 v0.2`, `G-001 무한파르페 간격 정책 v0.1` (+70 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **15 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **What is the exact relationship between `토핑 편집자 확인 규칙 v0.1 (C-202)` and `Toast 공통 정책`?**
  _Edge tagged AMBIGUOUS (relation: references) - confidence is low._
- **What is the exact relationship between `앱 닉네임 생성 정책 v0.1 (S-002)` and `앱 닉네임 정책 v0.2 (S-002)`?**
  _Edge tagged AMBIGUOUS (relation: references) - confidence is low._
- **What is the exact relationship between `기능정의서_MVP v7 (2026-09-21)` and `C-103-Error 폐지, C-104 직행`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._
- **What is the exact relationship between `하루의 경계 03:00 KST (마감·생성)` and `과거 캔버스 캘린더 (C-201)`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._
- **What is the exact relationship between `Spotlight와 작성자 Toast (C-202)` and `C-105-Arrange 배치와 테두리 패널`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._
- **Why does `캔버스` connect `캔버스` to `C-105-Arrange 배치와 테두리 패널`, `Toast`, `첫 업로드 부재`?**
  _High betweenness centrality (0.298) - this node is a cross-community bridge._
- **Why does `Toast` connect `Toast` to `캔버스`, `[BL_1] 텍스트 업로드 기능 추가 정책 v0.1`?**
  _High betweenness centrality (0.280) - this node is a cross-community bridge._