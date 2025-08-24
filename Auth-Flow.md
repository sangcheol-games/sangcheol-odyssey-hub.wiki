## 인증 플로우 (Google & Steam)

### Google - 데스크톱/앱

데스크톱 클라이언트나 모바일 앱에서 Google OAuth를 사용하는 경우의 흐름입니다. (내장/외부 브라우저 + **Custom Redirect URI** + **PKCE**, *client secret 불필요*)

```mermaid
graph TD
    classDef person fill:#08427B,stroke:#073B6F,color:#fff
    classDef system fill:#1168BD,stroke:#0B4884,color:#fff
    classDef external fill:#666,stroke:#0B4884,color:#fff
    classDef boundary fill:none,stroke:#666,stroke-dasharray: 5 5

    client["게임 클라이언트 (데스크톱/앱)"]
    google["Google OAuth"]
    subgraph core[Core Server]
        auth[인증 서비스]
        usermgmt[유저 관리 서비스]
    end
    db[(유저 정보 DB)]

    client -- "[1] Google OAuth 페이지 접근 (PKCE: code_challenge)" --> google
    google -- "[2] Authorization Code 리다이렉트 (Custom Redirect URI)" --> client
    client -- "[3] Authorization Code + code_verifier 전달" --> auth
    auth -- "[4] Code + code_verifier 교환 (client_secret 없이)" --> google
    auth -- "[5] 유저 정보(ID Token) 검증" --> google
    auth -- "[6] DB 저장 및 조회" --> usermgmt
    usermgmt -- "[7] DB 처리" --> db
    auth -- "[8] JWT 발급" --> client

    class client person
    class auth,usermgmt system
    class google,db external
    class core boundary
```

---

### Google - 웹

웹 브라우저 환경에서 Google OAuth를 사용하는 경우의 흐름입니다. (Redirect URI 고정 + **client secret 사용**)

```mermaid
graph TD
    classDef person fill:#08427B,stroke:#073B6F,color:#fff
    classDef system fill:#1168BD,stroke:#0B4884,color:#fff
    classDef external fill:#666,stroke:#0B4884,color:#fff
    classDef boundary fill:none,stroke:#666,stroke-dasharray: 5 5

    client["웹 클라이언트"]
    google["Google OAuth"]
    subgraph core[Core Server]
        auth[인증 서비스]
        usermgmt[유저 관리 서비스]
    end
    db[(유저 정보 DB)]

    client -- "[1] Google OAuth 페이지 접근 (PKCE: code_challenge)" --> google
    google -- "[2] Authorization Code 리다이렉트 (정적 Redirect URI)" --> client
    client -- "[3] Authorization Code + code_verifier 전달" --> auth
    auth -- "[4] Code + client_secret + code_verifier 교환" --> google
    auth -- "[5] 유저 정보(ID Token) 검증" --> google
    auth -- "[6] DB 저장 및 조회" --> usermgmt
    usermgmt -- "[7] DB 처리" --> db
    auth -- "[8] JWT 발급" --> client

    class client person
    class auth,usermgmt system
    class google,db external
    class core boundary
```

---

### Steam

Steam OpenID를 통한 로그인 흐름입니다.

```mermaid
graph TD
    classDef person fill:#08427B,stroke:#073B6F,color:#fff
    classDef system fill:#1168BD,stroke:#0B4884,color:#fff
    classDef external fill:#666,stroke:#0B4884,color:#fff
    classDef boundary fill:none,stroke:#666,stroke-dasharray: 5 5

    client[/게임 클라이언트/]
    steam[Steam OpenID]
    subgraph core[Core Server]
        auth[인증 서비스]
        usermgmt[유저 관리 서비스]
    end
    db[(유저 정보 DB)]

    client -- "[1] Steam OpenID 페이지 접근" --> steam
    steam -- "[2] OpenID Response(Claimed ID) 리다이렉트" --> client
    client -- "[3] OpenID 응답 전달" --> auth
    auth -- "[4] OpenID 서명 검증" --> steam
    auth -- "[5] (옵션) Steam WebAPI 프로필 조회" --> steam
    auth -- "[6] DB 저장 및 조회" --> usermgmt
    usermgmt -- "[7] DB 처리" --> db
    auth -- "[8] JWT 발급" --> client

    class client person
    class auth,usermgmt system
    class steam,db external
    class core boundary
```

### 설명

* **Google (데스크톱/앱)**: OAuth 2.0 + **PKCE**. **client\_secret 미사용**. Authorization Code와 **code\_verifier**로 토큰 교환.
* **Google (웹)**: OAuth 2.0 + PKCE. **client\_secret 사용**(서버가 보유). 정적 Redirect URI 사용.
* **Steam**: OpenID 기반, Claimed ID 응답 검증 및 필요 시 Steam WebAPI 조회.
* **공통**: Core Server의 인증 서비스가 유저 관리 서비스/DB와 연동하여 신규/기존 유저 처리 후 **JWT** 발급.

#### 환경 변수 요약

* 공통: `GOOGLE_CLIENT_IDS` (검증 허용 aud 목록)
* 웹 전용: `GOOGLE_CLIENT_ID_WEB`, `GOOGLE_REDIRECT_URI`, **`GOOGLE_CLIENT_SECRET`**
* 앱/데스크톱 전용: **`GOOGLE_CLIENT_SECRET` 불필요**, Custom Redirect URI 스킴 사용 (예: `myapp://oauth2redirect`).
