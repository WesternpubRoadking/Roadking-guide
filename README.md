# ROADKING 가이드 v26

## GitHub / Vercel 업데이트
1. ZIP 압축을 풉니다.
2. 기존 GitHub 저장소의 최상위에 index.html, vercel.json, assets 폴더 및 README.md를 업로드합니다. 기존 index.html을 덮어씁니다. ZIP 자체를 업로드하지 않습니다.
3. Vercel에 연결된 배포 브랜치에 Commit changes 합니다.
4. Vercel Deployments에서 새 배포가 Ready인지 확인하고 기존 주소를 새로고침합니다. 페이지 맨 아래에 v26이 표시되어야 합니다.

Framework Preset: Other / Root Directory: 해당 저장소 최상위 / Build Command: 비워 둠 / Output Directory: . / 환경변수 필요 없음.

## 파일 구조
- index.html: 메뉴 208개, 상품 사진, 스타일, 기능을 모두 포함한 단일 실행 파일. 기존 app.js와 style.css가 저장소에 남아 있어도 참조하지 않습니다.
- vercel.json: 정적 배포 및 캐시 재검증 설정
- assets/: 홈 화면 및 브라우저 아이콘

상품 가격은 상세정보에서만 표시됩니다. 사진을 등록하지 않은 상품은 사진 준비 중으로 표시됩니다.


v26: 카트는 상품명과 수량을 보여주는 참고용 목록입니다. 주문 및 결제 기능은 없습니다.

 v26: ABV and strength rating are displayed on one row.
