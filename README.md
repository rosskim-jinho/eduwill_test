# 김진호 자기소개 — 웹 배포 가이드

`index.html` 한 파일만 있으면 됩니다. 외부 의존성 없음(폰트만 CDN 자동 로드).

## GitHub Pages 배포 (약 2~3분)

1. GitHub에서 새 저장소(repository) 생성 — 예: `intro` (Public)
2. `index.html` 파일을 저장소에 업로드 (Add file → Upload files → Commit)
3. 저장소 **Settings → Pages** 이동
4. **Source**: `Deploy from a branch` → Branch: `main` / 폴더: `/(root)` → **Save**
5. 1~2분 뒤 `https://<아이디>.github.io/intro/` 주소로 공개됨

## 더 빠른 대안 (계정 가입 없이 즉시)

- **Netlify Drop**: https://app.netlify.com/drop 에 `index.html` 드래그 → 즉시 링크 생성
- 로컬 확인: 파일을 더블클릭하면 브라우저에서 바로 열림

## 조작법

- 마우스 스크롤 또는 ↑ ↓ (PageUp/PageDown) 키로 슬라이드 이동
- 우측 점 네비게이션 클릭으로 바로 이동
- 모바일 대응(세로 화면에서 카드가 자동 1열로 정렬)
