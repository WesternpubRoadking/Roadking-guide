# ROADKING 가이드 v20 — GitHub / Vercel

기존 v20을 정적 웹 프로젝트로 분리한 배포본입니다. 별도 설치, 빌드, 환경변수가 필요하지 않습니다.

## GitHub 및 Vercel 배포
1. ZIP을 압축 해제합니다.
2. GitHub의 기존 연결된 저장소에 index.html, style.css, app.js, vercel.json, assets 폴더, README.md를 그대로 업로드합니다. ZIP 자체를 업로드하지 마세요.
3. 기존 Vercel 프로젝트의 연결된 저장소와 Production Branch(예: main)에 커밋합니다. 기존 프로젝트가 연결되어 있으면 자동 배포되며 기존 주소를 계속 사용합니다.
4. 처음 연결할 때는 Vercel의 기존 프로젝트 Settings에서 Git 저장소를 연결하거나, 새 프로젝트라면 해당 GitHub 저장소를 Import합니다.
5. Framework Preset: Other / Build Command: 비움 / Output Directory: . / Root Directory: 저장소 루트.

## 이후 업데이트
동일 저장소, 동일 배포 브랜치에 새 버전의 파일을 같은 경로로 덮어쓰고 커밋합니다. 새 프로젝트를 만들 필요가 없습니다.

## 파일 구조
- index.html: 시작 페이지
- style.css: 디자인
- app.js: 메뉴, 언어, 정렬 및 상품 사진 연결
- assets/products/: 상품 사진 (동일 사진은 공유)
- assets/icon.svg, assets/apple-touch-icon.png: 앱 아이콘
- vercel.json: 정적 배포 설정

로컬에서는 압축 해제 후 index.html을 브라우저에서 열거나, 프로젝트 폴더에서 `python -m http.server 8000`으로 확인할 수 있습니다.
