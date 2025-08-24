## 인증 플로우

### Google (데스크톱/앱, PKCE + 세션 폴링)

```mermaid
graph TD
  classDef person fill:#08427B,stroke:#073B6F,color:#fff
  classDef system fill:#1168BD,stroke:#0B4884,color:#fff
  classDef external fill:#666,stroke:#0B4884,color:#fff
  classDef boundary fill:none,stroke:#666,stroke-dasharray: 5 5

  client["게임 클라이언트 (Unity)"]
  google["Google OAuth"]
  db["유저 정보 DB"]

  subgraph core["Core Server"]
    auth["인증 서비스"]
    usermgmt["유저 관리 서비스"]
    session["세션 스토어 (Redis)"]
  end

  client -- "[1] 세션 생성 요청 (code_verifier)" --> auth
  auth -- "[2] Auth URL 생성 + session_id 저장" --> session
  auth -- "[3] Auth URL 반환" --> client
  client -- "[4] 브라우저로 Google OAuth 페이지 열기" --> google
  google -- "[5] Authorization Code 리다이렉트 (redirect_uri=서버)" --> auth
  auth -- "[6] Code + code_verifier 교환" --> google
  google -- "[7] ID Token 발급" --> auth
  auth -- "[8] ID Token 검증 및 유저 처리" --> usermgmt
  usermgmt -- "[9] DB 저장/조회" --> db
  auth -- "[10] Access/Refresh 발급 → 세션에 기록" --> session
  client -- "[11] /auth/session/poll (session_id)" --> auth
  auth -- "[12] 완료된 토큰 반환" --> client

  class client person
  class auth,usermgmt,session system
  class google,db external
  class core boundary
```

---

### Steam (OpenID)

```mermaid
graph TD
  classDef person fill:#08427B,stroke:#073B6F,color:#fff
  classDef system fill:#1168BD,stroke:#0B4884,color:#fff
  classDef external fill:#666,stroke:#0B4884,color:#fff
  classDef boundary fill:none,stroke:#666,stroke-dasharray: 5 5

  client["게임 클라이언트 (Unity)"]
  steam["Steam OpenID"]
  db["유저 정보 DB"]

  subgraph core["Core Server"]
    auth["인증 서비스"]
    usermgmt["유저 관리 서비스"]
  end

  client -- "[1] Steam OpenID 로그인 요청" --> steam
  steam -- "[2] OpenID Response (Claimed ID) → 서버 리다이렉트" --> auth
  auth -- "[3] OpenID 응답 검증 (서명/Nonce)" --> steam
  auth -- "[4] (옵션) Steam WebAPI 프로필 조회" --> steam
  auth -- "[5] 유저 생성/조회" --> usermgmt
  usermgmt -- "[6] DB 저장/조회" --> db
  auth -- "[7] JWT 발급" --> client

  class client person
  class auth,usermgmt system
  class steam,db external
  class core boundary
```

---

### 설명

* **Google (PKCE + 세션 폴링)**

  * Unity 클라이언트는 `code_verifier`로 세션 생성 → `auth_url, session_id` 획득
  * 사용자가 브라우저에서 로그인 완료 → Google이 서버 콜백으로 Authorization Code 전달
  * 서버가 `code_verifier`로 토큰 교환 → ID Token 검증 후 유저 처리 → Access/Refresh 토큰을 Redis 세션에 기록
  * 클라이언트는 `/auth/session/poll`로 토큰 수신
  * **client\_secret 불필요**, PKCE만 사용

* **Steam (OpenID)**

  * Steam OpenID를 통해 Claimed ID(SteamID64) 획득
  * 서버가 OpenID 응답 검증 및 필요 시 WebAPI 조회
  * 유저 DB와 연동 후 JWT 발급
  * **세션 폴링 불필요**, 클라이언트는 바로 응답 수신

* **공통**

  * Core Server의 인증 서비스가 유저 관리 서비스/DB와 연동
  * 신규/기존 유저 처리 후 JWT(Access + Refresh) 발급
  * Refresh 토큰은 Redis 기반 회전 관리

