# 수도권 지하철 환승지도

출발역·도착역(초성 검색 지원)으로 환승 경로를 찾고, 노선도와 환승역 단계별 안내를 보여주는 정적 웹앱입니다. 빌드 과정 없이 파일 그대로 동작합니다.

## GitHub Pages로 올리기

1. GitHub에서 새 저장소를 만들고 이 폴더의 파일을 모두 올립니다 (`index.html`, `manifest.webmanifest`, 아이콘 파일들, `.nojekyll`).
2. 저장소의 Settings → Pages에서 Source를 `Deploy from a branch`, Branch를 `main` / `(root)`로 저장합니다.
3. 잠시 뒤 `https://<계정>.github.io/<저장소>/` 주소로 열립니다.

## 구성

- `index.html`: 앱 전체 (HTML, CSS, JS)
- `manifest.webmanifest`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`, `favicon.svg`: 홈 화면 추가와 아이콘
- 화면 모드(라이트, 다크, 시스템)는 설정에서 바꾸며 브라우저에 저장됩니다.
