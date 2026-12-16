# 구글 플레이 등록 준비 메모 (TWA)

지금 당장 필요하지 않으면 건너뛰어도 됩니다. 정책과 조건은 등록할 때 플레이 콘솔에서 확인하세요.

- 앱 주소: https://myabc4411-oss.github.io/happiness/
- 개인정보 처리방침: https://myabc4411-oss.github.io/happiness/privacy.html

1. https://www.pwabuilder.com 에 앱 주소를 넣고 **Package for stores → Android** 로 `.aab`를 만듭니다.
2. 패키지 ID(예: `com.myabc4411.happiness`)를 정합니다. 한 번 정하면 바꿀 수 없습니다. 서명 키는 따로 백업하세요.
3. 플레이 콘솔의 앱 서명 SHA-256 지문을 `myabc4411-oss.github.io` 저장소의 `.well-known/assetlinks.json` 배열에 **추가**합니다.
4. 그래픽 이미지(1024×500)와 스크린샷 2장 이상을 준비합니다. 스크린샷에 개인 기록이 보이지 않게 하세요.
