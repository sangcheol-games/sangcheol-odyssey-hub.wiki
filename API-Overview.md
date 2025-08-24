# Sangcheol Odyssey API Overview
---
- [Unity 클라이언트 연동 가이드](./API-Unity-Guide)
- [샘플 cURL](./API-Sample-cURL)
- [에러 코드](./API-Error-Codes)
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

### Google 로그인 플로우

1. Unity/모바일에서 Google Sign-In → **ID Token** 획득
2. 서버 `/v1/auth/google/verify-id-token` 요청
3. 서버 → `access_token` 발급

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



