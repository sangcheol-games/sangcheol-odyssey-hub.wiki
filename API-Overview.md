# Sangcheol Odyssey API Overview

---

* [[Unity 클라이언트 연동 가이드](https://chatgpt.com/g/g-p-68aa104bed7c8191b5ba08bff491f439-sangceoliyimoheom-api/c/API-Unity-Guide)](./API-Unity-Guide)
* [[샘플 cURL](https://chatgpt.com/g/g-p-68aa104bed7c8191b5ba08bff491f439-sangceoliyimoheom-api/c/API-Sample-cURL)](./API-Sample-cURL)
* [[에러 코드](https://chatgpt.com/g/g-p-68aa104bed7c8191b5ba08bff491f439-sangceoliyimoheom-api/c/API-Error-Codes)](./API-Error-Codes)

---

## 공통 스펙

* Base path: `/v1`
* 헤더: `Content-Type: application/json`, `Authorization: Bearer <access_token>`(필요 시)
* 핑: `GET /v1/ping/` → `{ "message": "pong" }`

---

## 인증 & 보안

### JWT

* 알고리즘: HS256, 만료: `JWT_EXPIRES_SEC` (기본 3600초)
* 발급 로직: `issue_access_token(sub)` 사용, `typ=access`, `iat/exp/iss` 포함

### 엔드포인트

#### 1) Google – ID 토큰 검증 (백엔드 직접 검증)

* `POST /v1/auth/google/verify-id-token`
* Body: `{ "id_token": "..." }` (Schema: `VerifyIdTokenRequest`)
* 동작: ID Token의 iss/aud/exp/iat 검증 후 신규/기존 유저 처리 + 토큰 발급 (`TokenResponse`)

#### 2) Google – Authorization Code 교환 (PKCE 지원)

* `POST /v1/auth/google/exchange`
* Body: `{ "code": "...", "code_verifier": "..." }` (Schema: `ExchangeRequest`)
* 서버는 환경설정의 `GOOGLE_CLIENT_ID_WEB`, `GOOGLE_REDIRECT_URI`, (필요시) `GOOGLE_CLIENT_SECRET`로 토큰 교환 후 ID 토큰 검증 및 발급 수행

#### 3) 토큰 리프레시 & 로그아웃

* `POST /v1/auth/refresh` — Body: `{ "refresh_token": "..." }` → 새 Access + 새 Refresh 발급(회전)
* `POST /v1/auth/logout` — 현재 유저의 모든 Refresh 토큰 무효화(REDIS 세트 삭제)

#### 응답 공통 스키마

* `TokenResponse`: `{ access_token, token_type: "bearer", refresh_token, expires_in, is_new_user }`

---

## Users

### 내 정보 조회

* `GET /v1/users/me` → `UserOut` 반환 (id, uid, nickname, created\_at/updated\_at/last\_login\_at)

### 닉네임 최초 1회 설정

* `PATCH /v1/users/me/nickname` — Body: `{ "nickname": "..." }` → `UserOut` 반환
  중복/형식 검증은 서비스 레이어에서 수행

---

## Identities

### 연동 추가

* `POST /v1/identities/{provider}` — Body: `{ "provider_sub": "...", "claims": { ... } }`
  현재 Provider enum: `"google" | "steam"` (서버 모델 기준)

### 연동 삭제

* `DELETE /v1/identities/{provider}` — 응답: `{ deleted, provider, provider_sub, message }`
  내부적으로 `RETURNING`으로 삭제된 항목의 `provider_sub` 반환

---

## 기타

### 에러 형식

* 도메인 에러는 `detail/code/error_details` 포맷으로 매핑되어 반환됨 (예: 닉네임 중복/형식 오류, 아이덴티티 충돌 등)

### 설정(일부)

* Google 검증에 허용되는 `aud` 목록: `GOOGLE_CLIENT_IDS` 콤마 분리로 로드
* Redis/Refresh 토큰 키 컨벤션 및 회전 로직: `REFRESH_*` 설정 기반, 해시 저장 + 사용자별 세트 관리

---

### 간단 사용 예시

#### Google 코드 교환

```
POST /v1/auth/google/exchange
{ "code": "<auth_code>", "code_verifier": "<pkce_verifier>" }
```

→ `TokenResponse` 수신

#### ID 토큰 직접 검증

```
POST /v1/auth/google/verify-id-token
{ "id_token": "<id_token>" }
```

→ `TokenResponse` 수신

