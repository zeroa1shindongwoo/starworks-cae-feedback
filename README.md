# Star CAD Craft — 사용 기록 보내는 곳 / Usage records

Star CAD Craft 의 **① CAD(모델링) ② 로봇(카메라·CAM) ③ 해석** 을 써 보신 기록을 보내 주세요.
**모델 자료는 받지 않습니다.** 명령 이름·횟수·수렴 통계·알고리즘 번호와 의견만 받습니다.

Please share how you used Star CAD Craft (modeling, robot, analysis). **We do not want your model data** — only command names, counts, convergence statistics, algorithm ids and your notes.

## 보내는 법 / How
1. **Issues → New issue → "사용 기록 보내기"** — 갈래 고르기: ① CAD(모델링) ② 로봇(카메라·CAM) ③ 해석. 설명 [BRANCHES.md](BRANCHES.md)
2. 기록 파일 내용을 붙이고, 의견을 적고, 동의에 체크.

## 해석 경험 기록 / Run report (2026-12-26)
해석을 하다 **어디서 오류가 났고 어떻게 고치셨는지**, **해석 시간·모델 크기(요소 수)·코어 수**, **시간을 줄이려 바꾼 설정(Δt·질량 배율·격자 크기·아워글래스·접촉·허용치…)과 효과**를 파일 하나로 보내 주세요. 모델은 받지 않습니다.
쓰시는 AI(Claude·GPT·Gemini)가 작업 폴더 `starcad_reports/` 에 이 파일을 써 둡니다 → **Issues → New issue → "해석 경험 기록 보내기"** 에 붙여 주세요. 양식: [RUN_REPORT.md](RUN_REPORT.md)
모인 기록으로 해석 종류·모델 크기별 **최적 설정 표**를 만들어 다음 판의 기본값과 AI 안내서에 넣습니다 — 다음 분들은 처음부터 더 빠른 설정으로 시작합니다.

Send one file: where it failed and how you fixed it, run time, model size, cores, and which settings you changed to make it faster and whether it worked. No model data. Your AI writes it to `starcad_reports/`; paste it into **New issue → "Run report"**. We turn these into a best-settings table per analysis type and model size.

## 보내지 않는 것 / Never include
형상·좌표·치수, 하중·경계 값, 재료 값, 파일·부품·회사·사람 이름, 그림·영상 파일.
Geometry, loads, material values, names of files/parts/companies/people, images.

## 받은 기록은 어떻게 쓰이나 / What happens next
매주 월요일 세 갈래로 모아 분석하고, 많이 쓰는 방식 위주로 고칠지 결정해 기록합니다. 항목: [BRANCHES.md](BRANCHES.md), [USAGE_RECORD.md](USAGE_RECORD.md), [RECORD_ITEMS.md](RECORD_ITEMS.md)
Reports are reviewed weekly by branch; decisions are recorded.

© ㈜스타웍스 Starworks Co., Ltd.
