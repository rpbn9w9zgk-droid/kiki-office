# 키키c 비서실

키키c 비서실의 오피스 맵 — 여섯 개의 방으로 나눈 오늘의 작업 현황을 모바일에서 한눈에 보는 정적 페이지입니다.

- `index.html` — 오피스 맵 · 방별 현황 카드 · 테마 전환 (☀️ 우드 / 🌸 핑크)
- `assets/office-map.png` · `assets/office-map.webp` — 오피스 맵 이미지 (WebP 우선, PNG 대체)
  - 맵·아이콘을 바꾸면 `index.html`·`manifest.json`의 `?v=` 값을 올려 캐시된 옛 그림이 뜨지 않게 합니다.
- `manifest.json` — 홈 화면에 추가용 웹앱 정보

공개 페이지이므로 개인 식별 정보(연락처·주소·계좌·생년월일 등)는 담지 않습니다. 방별 현황만 갱신합니다.

GitHub Pages(브랜치 `main`, 루트 `/`)로 배포됩니다.
