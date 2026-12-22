# 주말머하지 · 베이 에어리어 아이랑 갈 곳

https://jumalmohaji.github.io — 인스타·Threads @jumalmohaji.bay 프로필 링크 페이지.

## 구조 (v4, 2026-12-21 개편)

- `index.html` — 화면. 표시 글 `jm-shell-v4`. 열 때마다 `data/events.json` 을 읽어 목록과 지도를 그린다(데이터를 박아 넣지 않는다).
- `data/events.json` — 페이지가 읽는 데이터: 지금부터 볼 수 있는 곳 전부(날짜 목록 `days`, 좌표 `lat`·`lon` 포함).
- `data/all_items.json` — 지금까지 소개한 모든 곳(지난 것 포함). PC `모든정보.json` 의 사본.
- `data/site.json` — 스토어 링크·추천/제휴 칸 설정. **이 저장소에만 있는 파일**(빌드가 만들지 않는다). 비워 두면 아무것도 안 보인다.
- `og.png` · `.nojekyll` — 그대로 둔다.

## 화면

- **행사** (끝나는 날이 있는 것): 날짜 줄에서 고른 날에 여는 것만. 여는 날이 4일 이하면 '이날 일정'(시간순), 그보다 길면 '기간 행사'.
- **갈 곳** (상시 — `cat` 이 place·park·regular): 종류 칩. 종류는 `kind`(museum·zoo·park·indoor·trip·class·place).
- **🎄 조명** (`cat` lights): 시즌 탭. `end` 가 지나면 저절로 사라진다.
- 지도는 '지도로 보기'를 누르면 지금 보고 있는 조건의 핀만 보인다.
- 바로가기: `#lights`(조명 지도) · `#places`(갈 곳) · `#map`(지도) · `#<항목 id>`(그 항목 상세). 점검용 `?today=2026-12-26`.

## 원본과 올리는 법

원본은 PC `D:\주말머하지\05_자동화` 에 있다. 이 저장소는 올린 결과다.

- 화면 원본 `lib/template_site.html` · 데이터 원본 `링크페이지/모든정보.json` · 만드는 스크립트 `build_page.py` · 순서는 `RUNBOOK.md` 6번
- `python3 build_page.py <week_events.json> ../04_계정셋업/프로필링크/웹사이트_올릴폴더` → 그 폴더의 `index.html` · `data/all_items.json` · `data/events.json` · `README.md` 를 이 저장소에 복사해 커밋·푸시한다.
- `build_page.py` 는 템플릿을 그대로 `index.html` 로 내보낸다. 화면을 안 고쳤으면 `index.html` 은 바뀌지 않고 `data/` 만 바뀐다.
- **화면을 고칠 때는 PC의 `lib/template_site.html` 을 고친다.** 저장소의 `index.html` 만 고치면 다음 빌드 때 덮인다.

## 화면이 옛 모습으로 돌아갔을 때

`index.html` 에 `jm-shell-v4` 글자가 없으면 옛 화면이 올라간 것이다. 그 글자가 든 가장 최근 `index.html` 을 되살려 다시 올리고(데이터는 그대로), 같은 파일을 PC `lib/template_site.html` 로도 넣는다.

```
for c in $(git rev-list HEAD -- index.html); do git show $c:index.html | grep -q jm-shell-v4 && { git checkout $c -- index.html; break; }; done
```
