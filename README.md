# lisa-link

리사(Lisa)의 구글 로그인이 끝난 폰을 집 Wi‑Fi 의 리사로 돌려보내는 정적 페이지예요.

- 구글은 로그인 결과를 인터넷의 HTTPS 주소로만 보내요. 이 페이지가 그 주소예요.
- 페이지는 주소창의 값을 그대로 들고, `state` 에 적힌 집 안 주소(10.x, 172.16–31.x, 192.168.x)로만 폰을 넘겨요.
- 비밀도, 저장도, 바깥 스크립트도 없어요. `index.html` 이 전부예요.
- 결과(code)는 리사만 가진 PKCE 열쇠와 앱 비밀이 있어야 쓸 수 있어요.

A static page that sends a phone back to Lisa on the home Wi‑Fi after Google sign-in. Google only redirects to an internet HTTPS address; this page forwards the browser, query unchanged, to the private address named in `state` (10/8, 172.16/12 and 192.168/16 only). No secrets, no storage, no third-party scripts: `index.html` is all of it.
