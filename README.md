# 공개 웹앱 배포

이 저장소는 공개 정적 웹앱을 폴더별로 배포합니다. GitHub Pages 배포 소스는 `main / (root)`입니다.

- `index.html`: 웹앱 안내 페이지
- `deploy-check/index.html`: 폴더 경로의 배포 확인용 페이지
- 새 웹앱: `<앱이름>/index.html`과 필요한 파일을 같은 폴더에 추가합니다. CSS·이미지·스크립트는 상대 경로를 사용합니다.

`main`에 반영한 뒤 [Actions](https://github.com/NowonDevil/nowondevil.github.io/actions)에서 Pages 배포 완료를 확인하고 `https://nowondevil.github.io/<앱이름>/`을 로그인 없이 열어봅니다. 기존 `/subway/`는 별도 저장소에서 서비스하므로 이 저장소에서 같은 경로를 사용하지 않습니다.

소스와 배포 파일은 모두 공개됩니다. 비밀값, 개인정보 및 내부 업무 자료는 넣지 않습니다.
