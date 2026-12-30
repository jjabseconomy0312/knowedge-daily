# 지식창고

The Knowledge 한 호를 **듣기 → 읽기 → 단어 → 문제 풀이** 순서로 공부하는 정적 웹 앱입니다.
매일 미션을 끝내면 1,000원이 쌓이고, 5,000원이 되면 편의점 쿠폰으로 바꿀 수 있습니다(기록은 이 브라우저에만).
서버 없이 GitHub Pages에서 그대로 열리고, 휴대폰에 앱처럼 설치(PWA)할 수 있습니다.

## 파일

| 파일 | 설명 |
| --- | --- |
| `index.html` | 앱 본체 (화면·로직 전부) |
| `data.js` | 오늘 호 학습 데이터 (`window.TK_DATA`) |
| `cover.png` | 표지 이미지 |
| `manifest.json` | PWA 매니페스트 |
| `sw.js` | 오프라인 캐시 서비스 워커 |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | 앱 아이콘 |

## 로컬에서 보기

```bash
python3 -m http.server 8000
# http://localhost:8000
```

## GitHub Pages로 배포

```bash
# 저장소를 만든 뒤(예: knowledge-daily)
git remote add origin https://github.com/<계정>/knowledge-daily.git
git push -u origin main
```

저장소 **Settings → Pages**에서 Source를 `Deploy from a branch`, Branch를 `main` / `/ (root)`로 저장하면
`https://<계정>.github.io/knowledge-daily/` 에서 열립니다.

## 참고

- 음성 듣기는 브라우저 내장 음성(`speechSynthesis`, en-GB 우선)을 씁니다. 기기에 영국식 음성이 없으면 다른 영어 음성으로 재생됩니다.
- 학습 기록·연속 학습 일수·미션 적립금·성공한 날 달력은 이 브라우저(localStorage)에만 저장되며 어디로도 전송되지 않습니다. 화면 맨 아래 **💾 저장하기**는 그 순간의 듣기·단어·문제 상태를 이 브라우저에 바로 확정 저장하고, 저장됐다는 안내를 띄웁니다.
- 새 호를 올릴 때는 `data.js`를 바꿔 커밋하면 됩니다. 서비스 워커는 network-first라 다음 접속에 새 데이터가 반영됩니다.

