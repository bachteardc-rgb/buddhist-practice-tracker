# 불교 수행 챌린지 트래커 — Google Sheets + Apps Script 단독 웹 앱

108배 정진 · 반야심경 사경 · 독경 · 좌선·명상과 나만의 챌린지를 매일 기록하는 **모바일 수행 챌린지 트래커**의 **Google Sheets + Google Apps Script 단독판**입니다.

- **디자인**: `#F6F4EF` 바탕 · 먹색 `#1C1B19` · 주사 `#A84232` · `Noto Serif KR` / `Noto Sans KR` · 이모지 0개 · `alert()`/`confirm()`/`prompt()` 0건
- **하단 링크**: `화엄세계 — 복지계 DX·AX 경험 공유` (https://bachteardc-rgb.github.io/hwaeom/)

## 구성

| 파일 | 설명 |
| --- | --- |
| `gas/Code.gs` | 웹 앱 서버 — `doGet`(index.html 서빙) · `doPost`(Webhook 호환 JSON API) · `setupAll()` · `google.script.run` 브리지(`saveRecord`, `deleteRecord`, `saveBowsCompletion`, `getAllData`, `saveChallenge`, `deleteChallenge`) |
| `gas/index.html` | 단일 HTML 화면 — 원본 기능 100% + `google.script.run` 환경에서 구글 시트 자동 저장·불러오기(로컬 파일로 열면 `localStorage` 폴백) |
| `gas/appsscript.json` | 시간대 `Asia/Seoul` · V8 · 웹 앱(`USER_DEPLOYING` / `ANYONE_ANONYMOUS`) |
| `배포_안내.md` | 새 구글 계정에서 다시 배포하는 7단계 안내 |

## 연결 구글 시트

- 이름: **불교수행_챌린지트래커**
- 주소: https://docs.google.com/spreadsheets/d/1Ffc9ofmZIdL0p3GNxZvxAUh7gmkTDVOYKc1gFj2IOTQ/edit
- 시트 ID: `1Ffc9ofmZIdL0p3GNxZvxAUh7gmkTDVOYKc1gFj2IOTQ` (`Code.gs` 맨 위 `SPREADSHEET_ID`)
- 탭 3종: `수행기록` · `회향기록` · `챌린지설정`

## 기능

- **108배 정진**: 1–108 전부 고유한 참회·발원 문구(4장 27개씩), 카드 탭·다음/이전 배, 자동 넘김(3/5/8/12/15초·남은 시간 게이지), 햅틱 진동, 경과 시간, 진행 상태 임시저장, 회향 시트 → `회향기록`
- **일반 챌린지** (반야심경 사경 · 독경 · 좌선·명상 · 사용자 정의): 달성률 SVG 링, 일일·누적 목표, 연속 일수, 빠른 추가, 수기 기록(날짜·수량·메모), 기록 삭제 → `수행기록` / `챌린지설정`
- **목차 시트**: 108문구 검색 · 구간 점프(1–27 / 28–54 / 55–81 / 82–108)
- **백업**: JSON 내보내기 · 불러오기
- **구글 시트 자동 저장**: Apps Script 웹 앱(`/exec`)으로 열면 `google.script.run` 으로 실시간 저장·불러오기, 저장 실패분은 브라우저에 보관 후 다음에 자동 재전송. 로컬 파일로 열면 기존 `localStorage` 저장 그대로 동작.

## API (`doPost`, JSON · `text/plain`)

- `{"action":"ping"}` → `{"ok":true,"message":"연결되었습니다.","serverTime":"..."}`
- `{"action":"record", "id","challengeId","challengeName","date","qty","unit","memo","durationSec","kind","ts"}` → `수행기록`(또는 `kind:"dedication"` 이면 `회향기록`)에 저장
- `saveRecord` · `saveBowsCompletion` · `deleteRecord` · `getAllData` · `saveChallenge` · `deleteChallenge`

## 시트 구조

- `수행기록`: 기록ID · 날짜 · 챌린지ID · 챌린지 · 수량 · 단위 · 메모 · 소요(초) · 구분 · 기기 시각 · 저장 시각
- `회향기록`: 기록ID · 날짜 · 회향 발원 · 소요(초) · 소요 시간 · 기기 시각 · 저장 시각
- `챌린지설정`: 챌린지ID · 이름 · 유형 · 단위 · 일일 목표 · 누적 목표 · 빠른 추가 · 설명 · 사용자 정의 · 수정 시각 (기본 4종으로 시작)
