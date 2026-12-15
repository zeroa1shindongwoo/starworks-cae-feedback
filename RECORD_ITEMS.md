# 실행 기록에 담을 항목 — 조사와 정리 (2026-12-16)

## 핵심 요약
- 대표님이 꼽은 6가지(격자·조건 정의, 접촉/커플링, 소재, 수렴 맞춘 과정, 결과 보는 법, 렌더·영상)를 run_record.toml 의 **절(section) 6개**로 넣었습니다. 소재 절이 가장 큽니다.
- 기존 체계 조사 결과, 상용 솔버는 **수렴 이력은 자동으로 남기지만**(아래 표) "왜 그렇게 설정했나·어떻게 맞춰 갔나·결과를 어떻게 봤나"는 남기지 않습니다. 이것을 남기는 쪽은 **신뢰도 평가 체계**(NASA-STD-7009 CAS, Sandia PCMM, ASME V&V 10)입니다. 우리 양식은 둘을 섞었습니다: 솔버가 자동으로 채우는 칸 + 사용자가 고르는 칸.
- 원칙 그대로: **값·형상·이름은 안 보냄.** "무엇을 골랐나(종류·번호)"와 "규모·통계"만.

## 1. 기존 프로그램·체계가 남기는 것 (조사)
| 출처 | 무엇을 남기나 | 우리가 가져온 것 |
|---|---|---|
| Abaqus `.sta`·`.msg` | 증분마다 시도 횟수·평형 반복·컷백·시간 증분, 반복마다 잔차·접촉 상태 변화 | 수렴 절의 increments·cutbacks·severe_discontinuity(접촉 변화) |
| LS-DYNA `d3hsp`·`glstat`·`messag` | 입력 요약, 시간 간격 지배 요소, 에너지 균형(운동·내부·hourglass·접촉 에너지), 질량 배율 | 양해법 기록 energy_ratio·hourglass_ratio·mass_scaling |
| CalculiX `.sta`·`.cvg` | 단계·증분·반복·잔차 | 같은 꼴(우리 .inp 문법이 CalculiX 계열) |
| ANSYS `solve.out`·Newton-Raphson 잔차 그림 | 하위 단계·이분법·잔차 그림 | bisections 이력 |
| NASA-STD-7009 신뢰도 평가 척도(CAS) | 검증·확인·입력 출처·불확도·결과 강건성·사용 이력·M&S 관리·사람 자격 — 8요소를 0~4 등급 | 사용자 칸 confidence(0~4)·입력 출처 등급 |
| Sandia PCMM (Oberkampf 외 2007, SAND2007-5948) | 형상 충실도·물리 충실도·코드 검증·해 검증(격자 수렴)·모델 확인·불확도 6요소 0~3 | geometry_fidelity, mesh_study(격자 수렴 했나), validation(시험 비교) |
| ASME V&V 10(고체역학)·V&V 20(유체) | 코드 검증 / 해 검증(격자·시간 간격 수렴) / 확인(시험 대비) 구분 | compared_with 를 정해·시험·다른 솔버로 나눔 |
| NAFEMS SPDM·사내 해석 보고서 관행 | 해석 보고서 표준 목차: 목적·형상 단순화·격자·재료·경계·하중·접촉·해법·결과·결론 | 절 순서 |

## 2. run_record.toml 절과 칸 (v2 안)
`자동` = 솔버가 채움, `선택` = 사용자가 고름(목록), `글` = 사용자가 짧게 씀.

### [model] 격자·조건 정의
| 칸 | 뜻 | 채움 |
|---|---|---|
| dims | 1d·2d·axisym·shell·3d·beam | 자동 |
| element_types | ["C3D10","CPS4"…] | 자동 |
| elements, nodes, dof | 규모 | 자동 |
| mesh_method | 안에서 채우기·경계 우선·스윕·사람 손 | 선택 |
| mesh_size_rule | "특징 길이/4" 처럼 정한 규칙 | 글 |
| mesh_study | 격자 수렴 확인 했나: 안 함·2단계·3단계(+차이 %) | 선택 |
| geometry_simplified | 필렛 제거·대칭 사용·반쪽/4분의 1·쉘 변환 | 선택(여러 개) |
| bc_kinds | 고정·대칭·변위·속도·RP 결합·주기 | 자동 |
| load_kinds | 힘·압력·중력·온도·시간 이력 | 자동 |

### [contact] 접촉·커플링
| 칸 | 뜻 | 채움 |
|---|---|---|
| joins | 붙임(tie·절점 공유)·커플링(운동학·분포)·접촉 중 무엇 | 자동 |
| contact_cards | 쓴 알고리즘 카드 CNT-### | 자동 |
| friction | 없음·쿨롱(μ 범위만 0~0.1 / 0.1~0.3 / 0.3 이상) | 자동 |
| penalty_scale | 벌칙 강성 배율 | 자동 |
| contact_changes | 반복 중 접촉 상태 바뀐 횟수(Abaqus severe discontinuity 와 같은 뜻) | 자동 |
| why | 왜 접촉 대신 커플링을 골랐나 등 | 글 |

### [material] 소재 (가장 큼)
| 칸 | 뜻 | 채움 |
|---|---|---|
| models | 재료 모델 id(MAT_027…) | 자동 |
| cards | 저장소 공개 카드 id 를 썼으면 그 id, 아니면 "private" | 자동 |
| value_source | 시험(우리 시험기)·TDS·문헌·가정 | 선택 |
| test_kinds | 단축·이축·전단·압축·점도계·DMA | 선택(여러 개) |
| fit_error | 곡선 맞춤 오차 % (SW_001 맞춤 때) | 자동 |
| strain_range | 맞춤에 쓴 변형률 범위 vs 해석에서 나온 최대 변형률 — 범위 밖이면 경고 | 자동 |
| rate_temp | 변형률 속도·온도 의존 넣었나 | 자동 |
| failure | 파단 조건(MAT_ADD_EROSION 칸 종류) | 자동 |

### [convergence] 수렴 맞춘 과정
| 칸 | 뜻 | 채움 |
|---|---|---|
| increments, newton_total, newton_max, cutbacks, final_residual | 통계 | 자동 |
| history | 실행을 다시 돌린 횟수와 그때마다 바꾼 것 목록: ["증분 0.1→0.02", "접촉 벌칙 ×0.1", "F-bar 켬"] — 같은 모델 이름으로 다시 돌리면 솔버가 바뀐 설정 칸을 비교해 자동으로 한 줄 | 자동+글 |
| stabilization | 인공 감쇠·질량 배율·hourglass 제어 썼나(+에너지 비율 %) | 자동 |
| energy_ratio | 양해법: 인공 에너지/내부 에너지 % (LS-DYNA glstat 관행 5~10 % 아래) | 자동 |
| exit | ok·not_converged·error | 자동 |

### [post] 결과 보는 법
| 칸 | 뜻 | 채움 |
|---|---|---|
| fields | 본 값: von Mises·주응력·변형률·변위·접촉 압력·속도·유선… | 자동(CAD 가 기록) |
| averaging | 절점 평균·요소 값·적분점 | 자동 |
| color_map | 무지개·차가움-따뜻함·단색 / 단계 수 / 범위 자동·고정·위 5 % 묶기 | 자동 |
| deformed_scale | 변형 배율 | 자동 |
| judged_by | 무엇으로 판단했나: 최대값·특정 점·경로 그래프·하중–변위 곡선·안전율 | 선택 |

### [render] 그림·영상
| 칸 | 뜻 | 채움 |
|---|---|---|
| outputs | png·mp4·gif·vtu | 자동 |
| camera | 고정·회전(각속도)·경로(점 수) / 투영 원근·평행 | 자동 |
| frames, fps, resolution | 영상 크기 | 자동 |
| overlays | 범례·눈금·시간 글자·변형 전 윤곽 | 자동 |

### [user] 평가
| 칸 | 뜻 |
|---|---|
| compared_with | 비교 안 함·정해·시험·다른 솔버 이름 |
| accuracy | 예 "시험 +3 %" |
| confidence | 0~4 (NASA-STD-7009 CAS 꼴, 0 = 근거 없음 … 4 = 시험으로 확인) |
| problem, changed | 한 줄 |

## 3. 보내지 않는 것 (동의 창에 그대로 보여 줌)
형상·좌표·치수, 하중·경계 값, 재료 값(공개 카드 id 만), 파일·부품·회사·사람 이름, 그림·영상 파일 자체(설정만).

## 4. 남은 일
- 각 모듈 솔버가 [model]·[convergence] 자동 칸을 쓰게 하기(모듈 담당 스레드).
- CAD FEM·Flow 작업대가 [post]·[render] 칸을 쓰게 하기(CAD 쪽).
- `swcae` 에 records 모아 BY_CARD.md 만드는 기능.

## 출처
- NASA-STD-7009A (2016/2024), Standard for Models and Simulations — Credibility Assessment Scale. ntrs.nasa.gov 20160011121 등
- Oberkampf, Pilch, Trucano (2007) Predictive Capability Maturity Model for Computational Modeling and Simulation, SAND2007-5948. osti.gov 976951
- ASME V&V 10-2019 Standard for Verification and Validation in Computational Solid Mechanics; ASME V&V 20-2009 (CFD·열전달)
- Abaqus Analysis User's Guide — .sta/.msg 파일 설명; LS-DYNA Keyword Manual Vol I *DATABASE_GLSTAT; CalculiX ccx 설명서 .sta/.cvg
