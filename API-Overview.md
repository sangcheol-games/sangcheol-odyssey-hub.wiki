# Sangcheol Odyssey API Overview

---

* [[Unity 클라이언트 연동 가이드](https://chatgpt.com/g/g-p-68aa104bed7c8191b5ba08bff491f439-sangceoliyimoheom-api/c/API-Unity-Guide)](./API-Unity-Guide)
* [[샘플 cURL](https://chatgpt.com/g/g-p-68aa104bed7c8191b5ba08bff491f439-sangceoliyimoheom-api/c/API-Sample-cURL)](./API-Sample-cURL)
* [[에러 코드](https://chatgpt.com/g/g-p-68aa104bed7c8191b5ba08bff491f439-sangceoliyimoheom-api/c/API-Error-Codes)](./API-Error-Codes)

---

## 공통 스펙

### 헤더

* `Content-Type: application/json`
* `Authorization: Bearer <access_token>` (필요 시)

### 응답 기본 형태

```json
{ "message": "ok" }
```

### 에러 포맷

```json
{
  "detail": "에러 설명",
  "code": "DOMAIN_ERROR_CODE",
  "error_details": { "...": "..." }
}
```

### 시간 타입

* UTC ISO8601 (예: `2025-08-24T11:22:33Z`)

---

## 인증 & 보안

### JWT 구조

* 알고리즘: HS256
* 만료: 3600초 (1시간)

페이로드 예시:

```json
{ "sub": "<user_id>", "typ": "access", "iat": 1710000000, "exp": 1710003600 }
```

### Google 로그인 플로우 (PKCE)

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

### 엔드포인트

* `POST /v1/auth/google/verify-id-token`
* `POST /v1/auth/google/exchange` (웹)

---

## Users 엔드포인트

### 내 정보 조회

* `GET /v1/users/me`
* Response: UserOut

```json
{ "id": "uuid", "uid": "123456789", "nickname": null }
```

### 닉네임 최초 1회 설정

* `PATCH /v1/users/me/nickname`
* Body: { "nickname": "Sangcheol" }
* 제약: 2\~16자, 영/숫/한/일 + `_ . -`

---

## Identities 엔드포인트

### 연동 추가

* `POST /v1/identities/{provider}`
* Body: { "provider\_sub": "...", "claims": { ... } }

### 연동 삭제

* `DELETE /v1/identities/{provider}`

### 에러

* PROVIDER\_ALREADY\_LINKED
* IDENTITY\_CONFLICT