# 행복 🌼

행복은 크기보다 빈도. 일상에 작은 행복을 배치하고, 누리면 톡 눌러 모으는 모바일 웹앱(PWA)입니다.

- 앱 주소: https://myabc4411-oss.github.io/happiness/

## 파일 구성

| 파일 | 역할 |
|---|---|
| `index.html` | 화면과 동작 전부 |
| `sw.js` | 서비스워커 (오프라인 + 자동 업데이트) |
| `manifest.webmanifest`, `icons/` | 설치형 앱 정보와 아이콘 |
| `privacy.html` | 개인정보 처리방침 |
| `PLAY_STORE.md` | 구글 플레이 등록 준비 메모 |
| `.github/workflows/pages.yml` | GitHub Pages 자동 배포 |

## 배포

저장소 **Settings → Pages → Source** 를 **GitHub Actions** 로 두면 `main`에 올릴 때마다 자동 배포됩니다.

## 데이터

기록은 브라우저 `localStorage`(`haengbok.v1`)에 저장됩니다. 동기화를 켜면 앱 서랍·메모 앱과 같은 Firebase 프로젝트(`my-memo-f7bfd`)의 `users/{uid}/happiness/` 아래에도 저장됩니다(달마다 문서 하나). 저장소는 공개이므로 개인 기록이나 백업 파일을 커밋하지 마세요.
