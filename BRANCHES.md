# 사용 기록·환류 — 세 갈래로 하나 (대표님 정리 2026-12-16)

기록 양식은 **하나**, 그 안에서 갈래만 고릅니다. 주간 검토 보고도 같은 세 절.

| 갈래 | 무엇 | 자세한 칸 |
|---|---|---|
| **① CAD(모델링)** | 작업대·명령·순서·막힌 곳 | [USAGE_RECORD.md](USAGE_RECORD.md) |
| **② 로봇**(카메라·CAM 포함) | 로봇·기계 명령, 프로그램 내보내기, 충돌 멈춤, 카메라 위치 잡기(교정), CAM 경로 | 아래 2장 |
| **③ 해석(FEM·유동·전자기…)** | 모듈·알고리즘 카드·소재 모델·수렴·결과 보기·렌더 | [RUN_RECORD.md](RUN_RECORD.md), [RECORD_ITEMS.md](RECORD_ITEMS.md) |

## 1. 공통 머리 (모든 기록 파일 맨 위)
```toml
schema  = "swx-record/1"
branch  = "cad" | "robot" | "analysis"
version = "V233.30"            # CAD 판 또는 모듈 판
period  = "2026-12-16"         # 날짜만
platform = "pc" | "phone" | "tablet" | "server"
```
그 아래에 갈래별 절. 한 파일에 여러 갈래가 있어도 됨(예: CAD 쓰다 해석까지) — 절 이름 앞에 갈래: `[cad.commands]`, `[robot.camera]`, `[analysis.convergence]`.

## 2. 로봇 갈래 칸 (`[robot.*]`)
| 절 | 칸 | 뜻 |
|---|---|---|
| robot.setup | models = ["DENSO-VS060", "DOOSAN-A0912", "EPSON-T6B"] | 로봇·기계 종류 id(공개 라이브러리 id 만) |
| | machines = ["MR-LM6090", "MCT3"] | 조각기·CNC |
| robot.commands | 명령 id = 횟수 | 티칭·MoveJ/L·경로·충돌 검사·시뮬레이션 재생 |
| robot.program | exported = { pacscript = 2, drl = 1, epson_spel = 0, gcode = 3 } | 내보낸 프로그램 종류·횟수(내용 없음) |
| robot.sim | collisions_stopped, reach_fail, singular_warn | 시뮬레이션 문제 횟수 |
| robot.camera | calibrations, method = "hand-eye" \| "fixed", residual_px, residual_mm | 카메라 위치 잡기 시도·잔차(나중) |
| robot.cam | paths, tool_changes, external_axes, multi_robot | CAM 경로 쓰임(나중) |
| robot.friction | undo_after·cancel_dialog·errors·repeat_retry | CAD 갈래와 같은 뜻 |

## 3. 원칙
동의한 사람만 · 보내기 전 내용 보여 줌 · 기본 꺼짐 · 모델 자료·좌표·프로그램 내용·이름 없음 · 공개 라이브러리 id 와 횟수·통계만.

## 4. 받는 곳·검토
- 이슈 양식 하나: `.github/ISSUE_TEMPLATE/record.yml` (비공개 저장소, 공개 starworks-cae-feedback 같음) — 첫 칸에서 갈래 고름.
- 주 1회 월요일 검토 보고(REVIEW.md) 절: ① CAD ② 로봇 ③ 해석. 갈래별 고칠 거리는 담당 스레드로.
