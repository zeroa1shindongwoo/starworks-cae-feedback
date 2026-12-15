# 모델링 사용 기록(usage_record.toml) — 약속 v1 (2026-12-16)

## 왜
대표님 방침: 해석뿐 아니라 **모델링도** 쓰는 사람들이 어떻게 쓰는지(어떤 작업대·명령·순서를 얼마나, 어디서 막히는지) 받아서 **많이 쓰는 방식 위주로 계속 고친다.**

## 원칙 (실행 기록과 같음)
- **동의한 사람만**, 보내기 전에 내용을 그대로 보여 줌. 기본은 꺼짐.
- **모델 자료·개인정보 없음**: 치수·좌표·형상·파일/부품/회사/사람 이름·스케치 값 없음. **명령 이름과 횟수·순서·시간만.**
- CAD 안에서 세는 일은 CAD 쪽(스레드 "VS Code에서 코드로 모델링하고 실시간 보기")이 하고, 형식은 이 문서를 따른다.

## usage_record.toml (CAD 가 세션 끝·하루 끝에 한 파일)
```toml
schema    = "swx-record/1"
branch    = "cad"
cad_version = "V233.30"
period    = "2026-12-16"        # 날짜(시각 없음)
platform  = "pc" | "phone" | "tablet"
input     = "mouse" | "touch" | "pen"
lang      = "ko" | "en"
minutes_total = 84

[workbench]                    # 작업대별 머문 분
part = 40
sketch = 22
assembly = 10
drafting = 12

[commands]                     # 명령 이름(aicmd/버튼 id) = 실행 횟수
"pd_pad" = 12
"sk_line" = 54
"pd_fillet" = 7

[via]                          # 같은 명령을 어떤 길로 불렀나(합계)
button = 140
menu = 12
shortcut = 30
text_command = 5               # 글 명령·AI
ai_chat = 3

[sequences]                    # 자주 이어서 쓴 명령 3개 묶음(상위 20개) = 횟수
"sk_line>sk_dim>sk_exit" = 9
"pd_pad>pd_fillet>pd_fillet" = 4

[friction]                     # 막힌 곳 신호
undo_after = { "pd_fillet" = 3, "sk_trim" = 2 }    # 명령 직후 10초 안 되돌리기
cancel_dialog = { "pd_draft" = 2 }                 # 창 열고 취소
errors = { "pd_shell" = 1 }                        # 엔진 오류 메시지
help_open = { "pd_rib" = 1 }                       # 안내·AI 에 물어봄
repeat_retry = { "sk_constraint" = 4 }             # 같은 명령 30초 안 3번 이상

[user]                          # 선택 칸
hard_part = ""                  # 어려웠던 것 한 줄
wish = ""                       # 있었으면 하는 기능 한 줄
```

## 보내는 길
- 비공개 저장소 협업자: 이슈 양식 하나(.github/ISSUE_TEMPLATE/record.yml, 갈래 "CAD").
- 외부 사용자: 공개 저장소 starworks-cae-feedback 같은 양식. 나중에 CAD [사용 기록 보내기](동의 창) 단추도 같은 양식으로.

## 정기 검토(주 1회, REVIEW.md 와 같은 날)에서 보는 것
1. **많이 쓰는 명령·순서 상위 20** → 단추 위치·단축키·기본값을 그 순서에 맞춤(인터페이스는 적게 — 대표님 방침).
2. **막힌 곳 상위 10**(undo_after·cancel_dialog·errors·repeat_retry) → 고칠 거리로 해당 작업대 스레드에 넘김.
3. **안 쓰는 명령** → 숨기거나 합칠 후보(바로 지우지 않고 대표님 결정).
4. 결과는 검토 보고서 "모델링 사용" 절 + `feedback/USAGE_SUMMARY.md` 누적 표.
