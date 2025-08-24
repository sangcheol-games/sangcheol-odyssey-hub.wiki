# Sangcheol Odyssey API

> Base path: **`/v1`**

---

## 빠른 인덱스 (클라이언트가 직접 호출)

| 영역            | 메서드    | 경로                                        |
| ------------- | ------ | ----------------------------------------- |
| Health        | GET    | `/v1/ping/`                               |
| Auth(Session) | POST   | `/v1/auth/session/init`                   |
| Auth(Session) | GET    | `/v1/auth/session/poll?sid=...`           |
| Tokens        | POST   | `/v1/auth/refresh`                        |
| Tokens        | POST   | `/v1/auth/logout` *(Bearer)*              |
| Users         | GET    | `/v1/users/me` *(Bearer)*                 |
| Users         | PATCH  | `/v1/users/me/nickname` *(Bearer, 최초 1회)* |
| Identities    | POST   | `/v1/identities/{provider}` *(Bearer)*    |
| Identities    | DELETE | `/v1/identities/{provider}` *(Bearer)*    |

> 참고(미사용): 아래 두 엔드포인트는 구현되어 있으나 **현재 플로우에서 사용하지 않습니다.**
>
> * `POST /v1/auth/google/verify-id-token`
> * `POST /v1/auth/google/exchange`

---

## 공통 사양

* **Headers**

  * `Content-Type: application/json`
  * `Authorization: Bearer <access_token>` (보호 엔드포인트)
* **에러 포맷**

```json
{ "detail": "에러 설명", "code": "DOMAIN_ERROR_CODE", "error_details": {"...":"..."} }
```

---

## 0) Health

* **GET** `/v1/ping/`
* **200** `{ "message": "pong" }`

---

## 1) 세션 기반 OAuth (서버 콜백 + Polling) — 사용 중

> Unity는 로컬 리스너 없이 브라우저만 열고, 콜백은 **서버**가 받습니다.

### 1-1. Init Session

* **POST** `/v1/auth/session/init`
* **Req – InitSessionRequest**

```json
{ "code_verifier": "string" }
```

* **Res – AuthUrlResponse**

```json
{ "auth_url": "https://accounts.google.com/o/oauth2/v2/auth?...", "session_id": "string" }
```

### 1-2. Poll Session

* **GET** `/v1/auth/session/poll?sid=<session_id>`
* **200** – `TokenResponse`
* **202** – `{ "message": "pending" }`
* **400** – `{ "detail": "google_error:..." }`
* **404** – `{ "detail": "session not found" }`

> 서버 콜백 엔드포인트: **GET** `/v1/auth/google/callback?state=<sid>&code=<auth_code>` (클라이언트 직접 호출 **아님**)

---

## 2) 토큰

### 2-1. 리프레시 (회전)

* **POST** `/v1/auth/refresh`
* **Req – RefreshRequest**

```json
{ "refresh_token": "string" }
```

* **Res – TokenResponse** *(회전된 새 refresh 포함)*
* **설명**: 기존 refresh를 무효화하고 **새 access + 새 refresh** 발급.

### 2-2. 로그아웃 (모든 refresh 무효화)

* **POST** `/v1/auth/logout` *(Bearer 필요)*
* **200** `{ "message": "ok" }` *(또는 동등한 성공 응답)*
* **설명**: 현재 사용자에 대해 Redis에 보관된 모든 refresh 토큰 무효화.

---

## 3) 사용자(Users)

### 3-1. 내 정보 조회

* **GET** `/v1/users/me` *(Bearer 필요)*
* **Res – UserOut**

```json
{
  "id": "uuid",
  "uid": "string|null",
  "nickname": "string|null",
  "created_at": "string (ISO8601)",
  "updated_at": "string (ISO8601)|null",
  "last_login_at": "string (ISO8601)|null"
}
```

### 3-2. 닉네임 최초 1회 설정

* **PATCH** `/v1/users/me/nickname` *(Bearer 필요)*
* **Req – SetNicknameRequest**

```json
{ "nickname": "string" }
```

* **Res – UserOut** *(위와 동일)*
* **Validation**

  * 길이: **2\~16자**
  * 허용 문자: **한글/영문/숫자/CJK + `_ . -`** (공백 및 그 외 특수문자 불가)
  * **중복 불가**, **1회만 설정 가능**

> **닉네임 변경 API**: 서버 서비스 계층에 `change_nickname` 메서드는 존재하지만, **공개 엔드포인트로 노출되어 있지 않습니다.** (즉, 클라이언트에서 호출 가능한 "갱신 API"는 현재 없음)

---

## 4) 아이덴티티(Identities)

> 사용자 계정에 외부 Provider 계정을 연동/해제합니다.

### 4-1. 연동 추가 (Link)

* **POST** `/v1/identities/{provider}` *(Bearer 필요)*

  * `provider`: `google` | `steam`
* **Req – LinkIdentityRequest**

```json
{ "provider_sub": "string", "claims": { "...": "..." } }
```

* **Res – IdentityOut**

```json
{ "id": "uuid", "provider": "google", "provider_sub": "string" }
```

### 4-2. 연동 삭제 (Unlink)

* **DELETE** `/v1/identities/{provider}` *(Bearer 필요)*
* **Res – UnlinkIdentityResponse**

```json
{ "deleted": true, "provider": "google", "provider_sub": "string", "message": "deleted" }
```

---

## (참고) Auth – 구현되어 있으나 현재 미사용

### A-1. Google – ID 토큰 직접 검증

* **POST** `/v1/auth/google/verify-id-token`
* **Req** `{ "id_token": "string" }`
* **Res** `TokenResponse`

### A-2. Google – Authorization Code 교환 (PKCE)

* **POST** `/v1/auth/google/exchange`
* **Req** `{ "code": "string", "code_verifier": "string" }`
* **Res** `TokenResponse`

> 위 두 API는 테스트/웹 시나리오에서만 사용 가능하며, **현재 클라이언트 정식 플로우에서는 사용하지 않습니다.**

---

## 공통 DTO

### TokenResponse

```json
{
  "access_token": "string",
  "token_type": "bearer",
  "refresh_token": "string|null",
  "expires_in": 3600,
  "is_new_user": false
}
```

### 에러 예시

```json
{ "detail": "NICKNAME_ALREADY_SET", "code": "NICKNAME_ALREADY_SET", "error_details": {} }
```
