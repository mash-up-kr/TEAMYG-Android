# Graph Report - wiki  (2026-12-21)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 275 nodes · 422 edges · 33 communities (15 shown, 18 thin omitted)
- Extraction: 96% EXTRACTED · 2% INFERRED · 2% AMBIGUOUS · INFERRED: 8 edges (avg confidence: 0.84)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `73bae38d`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- 10/6 전체회의 — 첫 업로드 부재·텍스트 저장
- 페이지 카탈로그
- 무한 파르페 토핑 배치·간격 정책 v0.2 (G-001)
- 캔버스
- parfait (제품)
- 그룹
- 무한 파르페
- 첫 업로드 부재
- 기능정의서 판본 이력
- Toast 공통 정책
- 4/16 회의록 — 친구 기반 일상 기록 앱
- 저장 미리보기와 인스타 스토리 공유
- 5/24 플랫폼장회의 — 인터뷰 인사이트·Is/Is Not
- 그룹 토핑 템플릿 정책 v0.2 (G-001)
- 닉네임 입력 유효성 규칙 열네 줄 (1~15자, 공백 규칙)
- 공통 로딩 정책 v0.1
- S-105 알림 설정 화면
- Dot Grid 배경 (20px vs 22px)
- 탈퇴·나가기 시 토핑 익명화 보존
- C-001 캔버스 정책 v0.3
- Empty의 정의 = 토핑 0개
- 서비스 공통 규칙 2026-09-20
- A-001-Update 강제 업데이트 모달
- 신고·탈퇴 완료 토스트 문구
- G-001 무한파르페 정책 v0.4
- G-001 무한파르페 정책설계 (06-13)
- G-001 무한파르페 정책설계 v0.2
- 패치노트 작성 및 버전업 가이드
- 푸시알림 정책 v0.1
- 열람·편집 중 억제 규칙 폐기 (운영 미동작)
- S-101 프로필 닉네임 컬러 규칙 v0.1
- S-101 프로필 닉네임 컬러 규칙 v0.3
- S-101 프로필 닉네임 컬러 규칙 v0.4

## God Nodes (most connected - your core abstractions)
1. `캔버스` - 23 edges
2. `parfait (제품)` - 20 edges
3. `기능정의서 판본 이력` - 18 edges
4. `페이지 카탈로그` - 16 edges
5. `위키 개요` - 16 edges
6. `MVP 범위 제약` - 15 edges
7. `기능정의서 v8 (2026-12-21)` - 15 edges
8. `무한 파르페` - 13 edges
9. `그룹` - 13 edges
10. `Android 앱 출시 동작 v1.4.1` - 13 edges

## Surprising Connections (you probably didn't know these)
- `Figma 주석 — 앱 사이드 메뉴 (S-00n)` --references--> `화면 ID 체계`  [EXTRACTED]
  sources/src-figma-주석-앱-사이드-메뉴-S-00n.md → concepts/screen-id-scheme.md
- `사진 삭제 플로우 v0.1 (C-105-Arrange)` --references--> `토핑 배치 파이프라인`  [EXTRACTED]
  sources/src-사진-삭제-플로우-v0.1.md → concepts/topping-placement-pipeline.md
- `Pre-Kickoff 회의록 (2026-04-01)` --references--> `parfait (제품)`  [EXTRACTED]
  sources/src-회의록-2026-04-01-Pre-Kickoff.md → entities/parfait.md
- `초대 코드 복사 폐지, OS 공유로 대체` --conceptually_related_to--> `그룹`  [INFERRED]
  sources/src-figma-코멘트-결정-2026-12-21.md → concepts/group.md
- `기능정의서_MVP v7 (2026-09-21)` --shares_data_with--> `C-001 저장 미리보기 정책 v0.2`  [EXTRACTED]
  sources/src-기능정의서-v7.md → index.md

## Hyperedges (group relationships)
- **UX_1 토핑 배치 흐름** — concepts_topping_placement_pipeline_cutout, concepts_topping_placement_pipeline_c_104, concepts_topping_placement_pipeline_c_105_arrange, concepts_push_notification_six_types [EXTRACTED 1.00]
- **기능정의서 판본 계보 v2~v8** — sources_src_v2, sources_src_v3, sources_src_v4, sources_src_v5, sources_src_v6, sources_src_v7, sources_src_v8 [EXTRACTED 1.00]
- **서버 종료 대비 논의** — concepts_mvp_scope_limits_solo_space, concepts_mvp_scope_limits_service_extension, sources_src_2026_11_17, sources_src_2026_11_24, sources_src_2026_10_19 [INFERRED 0.85]
- **닉네임 정책 계열 (S-002/S-102 판본과 공통 규칙)** — sources_src_s_002_app_nickname_generation_policy_v0_1 [EXTRACTED 0.95]
- **푸시 알림 정책 계열 (v0.1 → v0.4 + S-105 인앱 제어)** — sources_src_push_policy_v0_1_doc, sources_src_push_inapp_control_policy_v0_3_s_105, sources_src_push_policy_v0_4_p_06_bundle [EXTRACTED 0.95]
- **UX_1 토핑 추가·편집 플로우 개편 (배치+테두리 통합)** — sources_src_topping_stack_flow_improvement_2_2026_09_22_doc, sources_src_photo_edit_flow_v0_1_doc, sources_src_topping_center_align_angle_guide_snap_v0_1_doc, sources_src_photo_edit_flow_v0_1_c_105_arrange, sources_src_meeting_2026_09_29_doc [INFERRED 0.85]
- **제품 출발점 회의 (아이디어 → 아파트 → 누끼 캔버스 → 공유 0순위)** — sources_src_meeting_2026_04_01_doc, sources_src_meeting_2026_04_16_doc, sources_src_meeting_2026_04_23_doc, sources_src_meeting_2026_04_30_doc, sources_src_meeting_2026_05_09_doc, sources_src_meeting_2026_05_24_doc [INFERRED 0.80]
- **G-001 간격 정책 판본 사슬 (v0.1 → v0.2 → v0.3)** — sources_src_g_001_무한파르페_간격_정책_v0_1_gap_policy_v01, sources_src_g_001_무한파르페_간격_정책_v0_2_gap_policy_v02, sources_src_g_001_무한파르페_간격_정책_v0_3_gap_policy_v03 [EXTRACTED 0.95]

## Communities (33 total, 18 thin omitted)

### Community 0 - "10/6 전체회의 — 첫 업로드 부재·텍스트 저장"
Cohesion: 0.07
Nodes (35): 브랜드 동사 규칙 (쌓다 확정, 올리다 금지), 무한 파르페 폐기 검토와 유지 결정, 공지사항 NEW 칩 (14일 소멸, 기기 저장), UX_1의 C-104~C-106·C-301 ID 재사용, C-001-Empty 카피, Figma 주석 — 앱 사이드 메뉴 (S-00n), Figma 주석 — 그룹 목록 (G-001), Figma 주석 — 그룹 사이드 메뉴 (S-10n) (+27 more)

### Community 1 - "페이지 카탈로그"
Cohesion: 0.11
Nodes (33): 서비스 연장 여부 (결과 기록 없음), 혼자 공간 (1인 캔버스), 공지사항 (S-106), 제품의 기원, 싱글 플레이어 모드, 푸시 알림, 알림 모아 받기 (P-06, 10분 윈도우), S-105 알림 설정 (+25 more)

### Community 2 - "무한 파르페 토핑 배치·간격 정책 v0.2 (G-001)"
Cohesion: 0.09
Nodes (33): 무한 파르페 간격 정책 v0.1 (G-001), 2-1-2-1 스태거 배치 패턴, 타입 체계 Type 1 / 2-Left / 2-Right, 무한 파르페 토핑 배치·간격 정책 v0.2 (G-001), 6타입 체계 Left-1~3 / Right-1~3, 지그재그 배치 패턴 (index % 2), 무한 파르페 간격 정책 v0.3 (G-001), 좌/우 인셋 4 (전체 템플릿 기준) (+25 more)

### Community 3 - "캔버스"
Cohesion: 0.08
Nodes (30): 캔버스, 배경 변경 (C-301), 편집 잠금 불가: 네트워크 지연과 매번 로딩, 본인 토핑만 편집, 실시간 동기화 + 10초 폴링, 토핑 Spotlight, 푸시 6종 (P-01~P-06), 텍스트 토핑 (+22 more)

### Community 4 - "parfait (제품)"
Cohesion: 0.14
Nodes (21): MVP 범위 제약, 튜토리얼 제거 방향, 화면 ID 체계, 화면 코드 분리: 클릭 이벤트 데이터 수집, 접미사 ID, UX_1 화면 ID 재지정 (C-104~C-106, C-301), 토핑 배치 파이프라인, C-104 대상 영역 선택과 수동 누끼 편집 (+13 more)

### Community 5 - "그룹"
Cohesion: 0.14
Nodes (17): 계정, 단일 기기 로그인, 닉네임 두 층 (앱 / 그룹 내), 탈퇴와 soft delete, 그룹, 초대 코드·딥링크·시스템 공유, 병합 캔버스라 개별 기여분을 뗄 수 없음, 그룹 신고 (S-104) (+9 more)

### Community 6 - "무한 파르페"
Cohesion: 0.14
Nodes (15): 초기 닉네임 자동 생성 (형용사 100 × 재료 30), 그룹 내 닉네임 초기값 공유 여부 상충, Nametag-Chip 12종과 Default, 무한 파르페, 빈 토핑 템플릿 6종, Grouptag-Chip, 무한 파르페 유지 이유: 서비스 정체성, 지그재그 배치 (+7 more)

### Community 7 - "첫 업로드 부재"
Cohesion: 0.14
Nodes (15): 하루 경계 03시 KST, 03시 근거: 늦게 접속하는 유저, C-001-Empty 상태, 갤러리 사진 03시 창 해제 (실험), 첫 업로드 부재, C-001-Empty 더미 이미지, 홈 화면 위젯 (iOS), 푸시 지양 방침 (+7 more)

### Community 8 - "기능정의서 판본 이력"
Cohesion: 0.20
Nodes (15): 회의록 2026-09-29, 6/11 전체회의 — 용어 통일·나가기·탈퇴, 6/18 전체회의 — 무한 파르페 정책 확정, 6/25 전체회의 — 디자인 분담, 7/9 전체회의 — SY-001-new 시안3, 기능정의서 v2 (2026-05-30), 기능정의서 v3 (2026-06-07), 기능정의서 v4 (2026-06-14) (+7 more)

### Community 9 - "Toast 공통 정책"
Cohesion: 0.24
Nodes (11): Toast, 캔버스 변경 안내: 액션별 Toast 대 단일 알림, Toast 2초 노출과 스택, 이미지 렌더링 정책 v0.1 (공용), 누끼 이미지 정책 v0.1 (C-103-Selected), 누끼 편집 정책 v0.1 (C-104), 토핑 편집자 확인 규칙 v0.1 (C-202), Toast 위치 y=121 통일 (+3 more)

### Community 10 - "4/16 회의록 — 친구 기반 일상 기록 앱"
Cohesion: 0.20
Nodes (10): Pre-Kickoff 회의록 (2026-04-01), 팀장 회의록 (2026-04-02) 로드맵, 4/9 회의록, 4/16 회의록 — 친구 기반 일상 기록 앱, 4/23 회의록 — 아파트 컨셉, 4/30 회의록 — MVP 우선순위 표, 5/7 회의록 — 기술 검토와 MVP 확정, 5/9 작업데이 — 방향성 재정립·설문 (+2 more)

### Community 11 - "저장 미리보기와 인스타 스토리 공유"
Cohesion: 0.29
Nodes (7): 저장 미리보기와 인스타 스토리 공유, 외부 공유 도입, NEW 칩 (14일, 기기 저장), 공지 푸시 미사용 근거: 정책·약관 동시 개정 비용, 회의록 2026-11-03, C-001 저장 미리보기 정책 v0.2, Figma 코멘트 결정 (2026-12-21)

### Community 12 - "5/24 플랫폼장회의 — 인터뷰 인사이트·Is/Is Not"
Cohesion: 0.29
Nodes (7): 5/21 전체회의 — C-106 수정 가능, 5/23 인터뷰 세션, 5/24 플랫폼장회의 — 인터뷰 인사이트·Is/Is Not, 5/28 전체회의 — 편집 권한·서비스명 파르페, 자신이 올린 토핑만 편집 가능 규칙, 하루 경계 03시 (늦게 접속하는 유저), 6/4 전체회의 — 03시 경계·개발 제약

### Community 13 - "그룹 토핑 템플릿 정책 v0.2 (G-001)"
Cohesion: 0.67
Nodes (3): 그룹 토핑 템플릿 정책 v0.1 (G-001), 그룹 토핑 템플릿 정책 v0.2 (G-001), S-101 프로필 이미지·Grouptag Timestamp 컬러 규칙 v0.1

### Community 14 - "닉네임 입력 유효성 규칙 열네 줄 (1~15자, 공백 규칙)"
Cohesion: 0.67
Nodes (3): 앱 닉네임 정책 v0.1 (S-002), 닉네임 입력 유효성 규칙 열네 줄 (1~15자, 공백 규칙), 닉네임 정책 v0.1 (S-102)

## Ambiguous Edges - Review These
- `토핑 편집자 확인 규칙 v0.1 (C-202)` → `Toast 공통 정책`  [AMBIGUOUS]
  sources/src-C-202-토핑-편집자-확인-규칙-v0.1.md · relation: references
- `푸시 지양 방침` → `활동 알림은 리텐션 엔진`  [AMBIGUOUS]
  concepts/first-upload-problem.md · relation: conceptually_related_to
- `사진 편집 플로우 v0.1` → `C-202 토핑 편집자 확인 규칙 v0.1`  [AMBIGUOUS]
  concepts/topping-placement-pipeline.md · relation: conceptually_related_to
- `Toast 공통 정책` → `회의록 2026-07-16 (1차 UT)`  [AMBIGUOUS]
  concepts/canvas.md · relation: conceptually_related_to
- `G-001 무한파르페 정책설계 v0.3` → `G-001 그룹 토핑 템플릿 정책 v0.2`  [AMBIGUOUS]
  synthesis/spec-version-history.md · relation: conceptually_related_to
- `회의록 2026-07-16 (1차 UT)` → `실시간 동기화 + 10초 폴링`  [AMBIGUOUS]
  concepts/canvas.md · relation: conceptually_related_to
- `혼자 공간 (1인 캔버스)` → `싱글 플레이어 모드`  [AMBIGUOUS]
  concepts/product-origin.md · relation: semantically_similar_to

## Knowledge Gaps
- **85 isolated node(s):** `그룹 토핑 템플릿 정책 v0.1 (G-001)`, `G-001 무한파르페 정책설계 (06-13)`, `G-001 무한파르페 정책설계 v0.2`, `S-101 프로필 닉네임 컬러 규칙 v0.1`, `S-101 프로필 닉네임 컬러 규칙 v0.2` (+80 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **18 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **What is the exact relationship between `토핑 편집자 확인 규칙 v0.1 (C-202)` and `Toast 공통 정책`?**
  _Edge tagged AMBIGUOUS (relation: references) - confidence is low._
- **What is the exact relationship between `푸시 지양 방침` and `활동 알림은 리텐션 엔진`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._
- **What is the exact relationship between `사진 편집 플로우 v0.1` and `C-202 토핑 편집자 확인 규칙 v0.1`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._
- **What is the exact relationship between `Toast 공통 정책` and `회의록 2026-07-16 (1차 UT)`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._
- **What is the exact relationship between `G-001 무한파르페 정책설계 v0.3` and `G-001 그룹 토핑 템플릿 정책 v0.2`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._
- **What is the exact relationship between `회의록 2026-07-16 (1차 UT)` and `실시간 동기화 + 10초 폴링`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._
- **What is the exact relationship between `혼자 공간 (1인 캔버스)` and `싱글 플레이어 모드`?**
  _Edge tagged AMBIGUOUS (relation: semantically_similar_to) - confidence is low._