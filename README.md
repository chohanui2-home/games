# ♡왕전초 창의수학 놀이터!♡

왕전초 친구들이 태블릿·스마트폰으로 바로 여는 창의수학 놀이 5가지입니다. 놀이터에서 **학년·번호를 먼저 적고** 들어가면, 한 판이 끝나는 순간 묻지 않고 **자동으로 기록장에 저장**됩니다.

- 놀이터(모음): <https://chohanui2-home.github.io/games/>
- 기록장: <https://chohanui2-home.github.io/games/records.html>
- QR카드: `downloads/qr-changui-math.png` (놀이터), `downloads/qr-timer.png` (도전!! 타이머왕♡ · 단독)

## 놀이 5가지

| 놀이 | 주소 | 끝났을 때 남는 기록 |
| --- | --- | --- |
| 🧮 ♡왕전초 연산왕!♡ | <https://chohanui2-home.github.io/wangjeon-math/> | 누적 점수 · 단계 점수 · 맞힌 문제 수 · 걸린 시간 |
| 🌈 ♡왕전초 길찾기왕!♡ | <https://chohanui2-home.github.io/wangjeon-connect/> | 완료한 문제 수 (단계별) |
| 🎨 ♡왕전초 눈치왕!♡ | <https://chohanui2-home.github.io/wangjeon-nunchi/> | 점수 · 정답 수 · 반응 시간 |
| 🍎 ♡왕전초 사과게임왕!♡ | <https://chohanui2-home.github.io/apple-game/> | 점수 · 터뜨린 사과 · 120초 |
| ✏️ ♡왕전초 한붓그리기왕!♡ | <https://chohanui2-home.github.io/one-stroke/> | 완료한 문제 수 (단계별) · 걸린 시간(화면엔 안 보임) |

별도 놀이: ⏱️ **도전!! 타이머왕♡** — <https://chohanui2-home.github.io/wangjeon-timer/> (5종 모음에는 넣지 않고 단독 QR로 씁니다. 기록은 예전처럼 결과 화면에서 적어 등록합니다.)

## 도전자 먼저 적기 → 자동 기록 (2026-11-30 개편)

- **놀이터 맨 위**에서 학년·번호(필수)와 이름(선택)을 적으면 `🙋 3학년 5번 김철수 도전 중` 배지와 `🔄 새 도전자` 버튼이 나옵니다.
- 학년·번호가 비어 있으면 놀이 카드를 눌러도 들어가지 않고 `먼저 학년과 번호를 입력해 주세요!` 안내가 뜹니다. (`🏆 우리 반 기록 보기`는 그대로 열립니다.)
- 카드를 누르면 `?g=학년&n=번호&name=이름`을 붙여 게임으로 넘어가고, 도전자 정보는 같은 탭의 `sessionStorage`(`wj_challenger_v1`)에만 둡니다. **탭을 닫으면 사라지므로 공용 태블릿에 남지 않습니다.** `localStorage`는 쓰지 않습니다.
- 게임에서 결과 화면/전체 클리어가 뜨는 **즉시** 도전자 정보로 저장하고 `✅ ○학년 ○번 ○○ 기록 저장 완료!` 알림을 띄웁니다. 아이가 등록 버튼을 누를 필요가 없습니다.
- 같은 판을 이어 하면(다음 단계·다시 풀기) **처음 만든 그 기록 한 줄을 최신 점수로 덮어씁니다**(`game_record_update`). 중복 줄이 쌓이지 않습니다.
- 길찾기왕·한붓그리기왕·연산왕처럼 단계가 여러 개인 놀이는 **`🏠 다른 게임`으로 나가거나 창을 닫을 때도** 아직 안 보낸 기록을 먼저 보냅니다(`fetch keepalive`).
- **Fallback**: 개별 QR로 바로 들어와 도전자 정보가 없으면 예전처럼 결과 화면·`🏆 기록` 버튼에 학년·번호를 적는 칸(모달)이 나옵니다.
- 연산왕의 `↻ 새 도전자`는 누적 점수를 지우면서 도전자도 놀이터로 돌려보냅니다(다음 결과부터 학년·번호를 다시 적음).

## 기록장 (선생님)

- 게임별·학년별 필터, **정렬**(최신순 · 점수 높은 순 · 학년·번호 순 · 이름 순), **이름·번호 검색**(실시간, 필터·정렬과 함께 동작), 게임별 최고 기록 순위(학생별 최고 1건), 전체 기록 목록.
- **게임별 순위 규칙** — ① 점수가 높은 순 ② 점수가 같으면 `duration_sec`(걸린 시간)이 짧은 순 ③ 그래도 같으면 먼저 깬 순. 시간을 잰 기록이 안 잰 옛 기록보다 위에 옵니다. 기록 칸에는 시간이 없으면 `· 3분 12초`처럼 덧붙여 보여 줘 동점을 바로 비교할 수 있습니다(한붓그리기왕처럼 만점 동점이 많이 나오는 게임용).
- **엑셀(CSV) 저장** — UTF-8 BOM 을 붙여 한글이 깨지지 않습니다.
- **선생님 모드**(PIN `2026`): 기록 한 건씩 삭제, 전체 비우기.

## 구조

- `index.html` — 놀이터 모음 페이지 (도전자 입력 + 카드 링크)
- `records.html` — 기록장
- `schema.sql` — Supabase 스키마(테이블 + RPC 5개). 이미 적용되어 있습니다.
- `record-panel.css`, `record-panel.js` — 6개 게임에 똑같이 들어가는 기록 패널(원본). 도전자·자동 저장 로직도 여기에 있습니다.
- `inject_record.py`, `patch_games.py`, `patch_builds.py` — 각 게임 템플릿/build.py 에 패널을 넣은 1회용 스크립트
- `make_qr.py` — QR카드 2장 생성 + OpenCV 디코딩 검증

## 데이터

- Supabase 프로젝트 `family-dashboard`(`hlqyzstixodeqywgfmvg`) · 테이블 `game_records`
- 컬럼: `id, created_at, game_id, game_title, grade, student_num, student_name, score, detail, duration_sec`
- RPC: `game_record_submit`(anon), `game_record_update`(anon, 새 줄 덮어쓰기), `game_record_list`(anon), `game_record_delete`(PIN), `game_record_clear`(PIN)
- 테이블은 RLS 로 직접 읽기/쓰기를 막고, RPC 만 열어 두었습니다.
