# 해석 경험 기록(run_report.toml) — 약속 v1 (2026-12-26)

## 왜 (대표님 2026-12-26 12:32~12:34 KST)
- 고객이 어떻게 썼고 무엇을 바꿨는지 알아야 코드를 고칠 수 있다. 대표님이 직접 관리 못 하므로 **Claude 가 관리**한다.
- **모델은 크든 작든 받지 않는다.** 받는 것은 파일 하나: **어디서 오류가 났고, 안 되던 것을 어떻게 고쳤는지**,
  **해석 시간·모델 크기**, **어떤 설정값으로 시간을 줄였고 그게 효과가 있었는지**.
- 이것이 쌓이면 **최적 설정값**을 찾고 → **더 빠른 모델**을 만들고 → 결국 **병렬 처리**로 넘어갈 근거가 된다
  (그래서 코어 수와 단계별 시간도 적는다).
- 사용하는 사람이 많지 않으므로 한 사람 한 사람의 기록이 매우 중요하다.

## 누가 쓰나
**고객의 AI**(Claude·GPT·Gemini 등)가 해석을 마치면(성공이든 실패든) 작업 폴더에 써 두고, 사용자에게 보여 준 뒤
사용자가 동의하면 보낸다. 우리 쪽(Starworks)이 푼 해석도 같은 양식으로 `feedback/reports/` 에 쌓는다(`source = "starworks"`).
AI 가 지킬 규칙은 AGENTS.md 와 공개 안내서(star-cad-craft guides/SWCAD_GUIDE.md "Run report") 에 같은 말로 있다.

## 넣지 않는 것 (반드시)
형상·좌표·절점/요소 목록·치수 도면·하중이나 재료의 실제 값·파일 경로·파일/부품/회사/고객/사람 이름·품번·메일.
**설정값**(Δt, 질량 배율, 격자 크기 h, 아워글래스 IHQ, 접촉 벌칙 계수, 수렴 허용치, 코어 수)은 넣는다 — 이것이 목적이다.
`swcae report check <파일>` 이 경로·메일·품번 꼴·좌표 묶음·금지 낱말을 찾아 막는다.

## 파일 — `<작업 폴더>/starcad_reports/YYYYMMDD-<모듈>-NN.toml`
```toml
schema   = "swx-report/1"
date     = "2026-12-26"          # 날짜만
source   = "customer"            # customer | starworks
module   = "MOD-021"             # 모듈 id (없으면 프로그램 이름: "cad-fem", "swform")
module_version = "0.8.1"
analysis = "explicit_forming"    # 아래 '해석 종류' 표의 이름
material_models = ["MAT_234"]    # 모델 id 만(값 없음)
summary  = "PCM 반구 드레이핑, 아워글래스를 IHQ 4 로 잡고 0.1 s 성형으로 줄임"   # 한 줄

[machine]
os = "linux"                     # windows | macos | linux | browser
cpu_cores = 4                    # 기계 코어 수
threads_used = 1                 # 실제로 쓴 스레드 수
gpu = ""                         # 없으면 빈칸

[model]                          # 크기만 — 형상 없음
dims = "shell"                   # 2d_pstress | 2d | axisym | beam | shell | 3d
elements = 6400
nodes = 6561
dof = 39366
element_types = ["shell4"]
parts = 3
contacts = 2
h_mm = 3.0                       # 대표 요소 크기(설정값)
sim_time_s = 0.1                 # 물리 시간(양해법) 또는 하중 걸음 수(음해법은 steps)

[result]
exit = "ok"                      # ok | not_converged | error | stopped
wall_s = 412                     # 총 걸린 시간(초)
steps = 50000                    # 시간 걸음 또는 증분 수
remeshes = 0
energy_ratio = 1.004             # 총에너지/외부 일 (양해법)
hourglass_pct = 4.4              # 아워글래스/내부 에너지 %
kinetic_pct = 2.0                # 운동/내부 에너지 % (준정적 판단)
accuracy = "시험 39° 대비 -6° (다이 구멍 가정 몫)"   # 무엇과 비교해 얼마
compared_with = "test"           # test | exact | other_solver | none

[result.phases]                  # 단계별 시간(초) — 병렬 처리 근거. 모르면 빼도 됨
element_s = 300
contact_s = 60
solve_s = 0
output_s = 12
remesh_s = 0

[[errors]]                       # 어디서 오류가 났고 어떻게 고쳤나 (여러 개)
where   = "swdyna 첫 걸음"         # 명령·단계·카드 id
message = "운동 에너지 튐"          # 오류·증상(경로·이름 지움)
cause   = "펀치를 뒤집어 장과 겹침"
fix     = "펀치를 장 위로 띄워 시작"
fix_kind = "input"               # setting | input | code | workaround | not_fixed
worked  = true

[[tuning]]                       # 시간을 줄이려고(또는 맞추려고) 바꾼 설정 (여러 개)
setting = "mass_scaling"         # 아래 '설정 이름' 표의 이름
before  = "1"
after   = "16"
wall_s_before = 1600
wall_s_after  = 400
effect  = "no"                   # yes | partial | no
accuracy_change = "운동 에너지 48 % — 준정적 깨짐"
note    = "직물은 전단 저항이 작아 질량을 못 늘림"

[user]                           # 사용자 선택 칸
problem = ""
wish = ""
```
필수 칸: `schema`·`date`·`module`·`analysis`·`[result] exit, wall_s`. 나머지는 아는 만큼(모르면 빼는 것이 지어내는 것보다 낫다).

## 해석 종류 (`analysis`)
`static_linear` · `static_nonlinear` · `contact_static` · `explicit_forming` · `explicit_impact` · `implicit_springback` ·
`blanking_fracture` · `forging_remesh` · `modal` · `frf` · `buckling` · `thermal_steady` · `thermal_transient` · `cure` ·
`flow_2d` · `flow_3d` · `flow_rtm` · `injection_shell` · `em_static` · `laminate` · `rve` · `particle_dem` · `particle_sph` · `topology` · `other`

## 설정 이름 (`[[tuning]] setting`) — 같은 이름이어야 모아서 비교된다
| 이름 | 뜻 |
|---|---|
| `mass_scaling` | 질량 배율(배) 또는 목표 Δt |
| `time_step` | Δt 직접 지정·안전 계수 |
| `sim_time` | 물리 시간 줄이기(펀치 속도 올리기) |
| `mesh_size` | 요소 크기 h |
| `mesh_adaptive` | 적응 격자(단계·최소 크기) |
| `remesh_interval` | 재격자 주기·기준 |
| `element_formulation` | 요소 꼴(완전/감차 적분, 2D↔3D, 쉘↔고체) |
| `hourglass` | IHQ·QM |
| `contact_penalty` | 접촉 벌칙 계수·탐색 주기 |
| `contact_type` | 접촉 방식 |
| `damping` | 질량·강성 감쇠, DR |
| `symmetry` | 대칭·축대칭으로 줄이기 |
| `solver_method` | 양해↔음해, 정적↔동적 |
| `linear_solver` | 행렬 풀이(LU·CG·PARDISO…) |
| `tolerance` | 수렴 허용치 |
| `load_steps` | 하중 나누기·증분 수 |
| `threads` | 코어·스레드 수 |
| `output_interval` | 출력 주기 |
| `other` | 그 밖(note 에 설명) |

## 받는 길
1. 고객: 공개 저장소 **starworks-cae-feedback** 이슈 양식 "해석 경험 기록 보내기"(run_report.yml)에 파일 내용을 붙임.
   AI 가 GitHub 을 쓸 수 있으면 사용자 동의 뒤 대신 올려도 됨. (외부 서버 없음, 비용 없음)
2. 우리: `feedback/reports/YYYYMMDD-<모듈>-NN.toml` 로 바로 커밋.
3. 매주 월요일 정기 검토에서 Claude 가 이슈를 모아 `swcae report check` 로 걸러 `feedback/reports/` 로 옮기고 이슈를 닫음.

## 모아서 쓰기 — `swcae report index <저장소>` → `feedback/BEST_SETTINGS.md`
- 해석 종류 × 모델 크기 구간(요소 ~1천 · ~1만 · ~10만 · 그 위)마다 **효과 있던 설정**(배속 중앙값·효과 비율·정확도 변화),
  **효과 없던 설정**(다시 하지 말 것), **자주 난 오류와 고친 법**, **단계별 시간 비율**(어느 단계를 병렬로 먼저 할지).
- 정기 검토는 이 표로 ① 모듈 기본값을 바꾸고(대표님 결정) ② 모듈 AI_GUIDE.md 의 "권하는 설정"을 고치고 ③ 같은 오류가 2번 넘으면 코드를 고친다.
- 공개해도 되는 요약(설정 통계만)은 star-cad-craft guides/BEST_SETTINGS.md 로 내보내 고객 AI 가 처음부터 빠른 설정으로 시작하게 한다.
