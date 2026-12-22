# 주말머하지 · 베이 에어리어 아이랑 갈 곳

https://jumalmohaji.github.io — 인스타 @jumalmohaji.bay 프로필 링크 페이지.

## 구조 (v4, 2026-12-21 개편)

- `index.html` — **화면만** 담은 고정 파일. 열 때마다 아래 데이터를 읽어서 그린다. 자동 게시가 이 파일을 덮어쓰면 옛 화면으로 돌아가니 **덮어쓰지 않는다.**
- `data/events.json` — 지금 볼 수 있는 곳 전부(날짜 목록 `days` 포함). 자동 게시가 갱신.
- `data/all_items.json` — 지금까지 소개한 모든 곳(지난 것 포함). 지도 좌표(`lat`·`lon`)를 여기서 읽는다.
- `data/site.json` — 스토어 링크·추천/제휴 칸 설정(비워 두면 안 보임).

## 화면

- **행사** (끝나는 날이 있는 것): 날짜 줄에서 고른 날에 열리는 것만. 날짜가 4일 이하면 '이날 일정'(시간순), 그보다 길면 '기간 행사'.
- **갈 곳** (상시 — `cat` 이 place·park·regular): 종류 칩. 종류는 `kind`(museum·zoo·park·indoor·trip·class·place)를 적으면 그대로, 없으면 이름으로 정한다.
- **🎄 조명** (`cat` lights): 시즌 탭. `end` 가 지나면 자동으로 사라진다. `#lights` 로 열면 조명 지도가 바로 뜬다.
- 지도는 '지도로 보기'를 누르면 지금 보고 있는 조건의 핀만 보인다.

## 항목에 더 적을 수 있는 것

`kind` · `featured: true`(맨 위 + '추천') · `ad: "제휴"`(표시 글) · `lat`/`lon`(events.json 에 넣으면 all_items.json 을 읽지 않음)

## 되살리기

index.html 에 `jm-shell-v4` 글자가 없으면 옛 화면으로 덮인 것이다. 그 글자가 들어 있는 가장 최근 커밋의 index.html 을 되살려 다시 올린다:

```
for c in $(git rev-list HEAD -- index.html); do git show $c:index.html | grep -q jm-shell-v4 && { git checkout $c -- index.html; break; }; done
```

PC 원본 데이터: `D:\주말머하지\05_자동화\링크페이지\모든정보.json` (`build_page.py` 가 `data/` 파일을 만든다)
