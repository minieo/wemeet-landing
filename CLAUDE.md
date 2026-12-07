# 위밋 랜딩페이지 (minieo/wemeet-landing)

- 실제 운영 사이트: https://minieo.github.io/wemeet-landing/ — `main` 브랜치에 푸시하면 1~2분 안에 바로 반영돼요. 인스타 프로필 링크에 걸려 있으니 `main`에 올리기 전에 폰 화면(390px)으로 렌더링해서 확인할 것.
- 후기 사진은 `images/review-XX.jpg`로 분리돼 있어요. 새 사진은 세로 1260px 이하, JPEG 품질 80으로 줄여서 넣고, 캐러셀 앞 2장을 뺀 나머지엔 `loading="lazy"`를 붙일 것. HTML 안에 base64로 넣지 말 것.

## 매주 연령대 라인업 교체

> **2026-10부터 랜딩페이지에는 연령대 라인업을 싣지 않아요.** 랜딩은 "가능한 일정 신청 → 잘 맞는 자리 생기면 연락" 방식이에요. 아래 절차는 인스타용 `lineup/lineup.jpg`를 만들 때만 쓰고, `update_lineup.py`는 이미지만 만들고 index.html은 건드리지 않아요. index.html에 라인업 섹션을 다시 넣지 말 것.

승민이 이번 주 시간대별 연령대(예: "토 2시 여 95~99 남 93~96 …")를 주면:

1. `lineup/lineup.json` 수정 — `sat_date`(이번 주 토요일, YYYY-MM-DD), `slots`(요일·시간·남/여 출생연도 범위). 특별 테마 회차는 해당 slot에 `"badge": "외모특집"` 추가 → 레드 카드로 표시. 마감이면 `"status": "마감"`.
   - 카톡 멘트는 "누구에게 보내는 멘트인지"와 "그 안에 적힌 상대 성별 연령대"를 헷갈리지 말 것.
2. `python3 lineup/update_lineup.py` 실행 → `lineup/lineup.jpg` 새로 생성 (인스타용).
3. `lineup/lineup.jpg`를 열어 육안 확인(글자 겹침, 하단 문구 잘림), 승민에게 미리보기로 보여주기.
4. `main`에 커밋·푸시.

- 디자인·문구는 `wemeet-weekly-schedule-card` 스킬과 같아요. 문구를 바꾸려면 `lineup.json`에 `live_note`, `age_note`, `footer_1`, `footer_2`를 넣으면 덮어써요.
- 페이지는 노출 종료일(한국시간 일요일)이 지나면 라인업 섹션을 자동으로 숨겨요. 새 주 라인업을 안 올려도 지난 라인업이 남아 있지 않게.
- 인스타용 이미지도 이 `lineup/lineup.jpg`를 그대로 쓰면 돼요 (1080×1350).

## 매칭 결과 반영 (마감 회차 밑 "💕 N커플 탄생")

승민이 "11/7(토) 2시 위밋 222기 4커플 매칭 성공" 같은 결과 사진을 보내면:

1. 사진마다 날짜·요일·시간·기수·커플 수를 읽어서 표로 먼저 확인받기 (숫자는 사진에 적힌 실제 결과만, 추측·반올림 금지).
2. index.html `MONTHS`의 해당 월에서:
   - 그 날짜를 `bookableDays`에서 빼고 `closedDays`에 넣기
   - `formClosedDays`는 **이번 결과 주말 날짜만** 남기기 (지난주 날짜는 빼서 폼에서 사라지게)
   - `couples`도 이번 주말 것만: `{ 일: {"14:00": 4, "17:00": 6} }` — 0커플 회차는 넣지 않음(숫자가 안 뜨고 "마감"만 보임)
   - 달이 바뀌면 이전 달 객체의 `formClosedDays`·`couples`는 `[]`, `{}`로 비우기
3. 폰 화면(390px)으로 신청폼 렌더링해서 미리보기 보여주고 `main`에 푸시.

## 섹션 순서 · 행동 추적 (2026-12-08)

- 순서: 히어로 → 왜 위밋 → 참가비 → 포스트잇 후기 → 신청폼 → 참가조건 → 진행방식 → FAQ. 설명 섹션은 폼 아래에 둠(폼 도달률을 올리려고).
- `</body>` 바로 위 스크립트가 메타 픽셀 맞춤 이벤트를 페이지 열 때마다 1번씩 보냄: `Scroll25/50/75/100`, `ViewWhy/ViewPrice/ViewReviews/ViewForm/ViewFAQ`, `FormStart`(폼을 처음 건드림), `Stay30s/60s/120s`(화면 보고 있는 시간). 분석은 PageView 대비 각 이벤트 개수, `FormStart` 대비 `CompleteRegistration`으로 봄.
