# Redis Key 네이밍 컨벤션

이 문서는 프로젝트에서 **일관된 Redis 키 작명 규칙**을 정의합니다. 목적은 충돌 방지, 가독성, 운영/모니터링 편의성, 보안, 마이그레이션 안정성입니다.

---

## 0) 핵심 원칙 (TL;DR)

* **형식:** `{env}:{namespace}:{resource}:{scoping}:{id}:{qualifier}`
* **구분자:** 콜론 `:` 고정 (하이픈 `-`은 토큰 내부에서만)
* **문자셋:** 소문자 영문 + 숫자 + `-` + `_` (공백/한글/대문자 금지)
* **길이:** 키 전체 200자 이하 권장 (Redis는 512MB까지지만 운영상 짧게)
* **환경 Prefix:** `prod:...`, `stg:...`, `dev:...` 등으로 구분
* **TTL 정책:** 만료가 필요한 키만 TTL 사용(예: `SETEX/EXPIRE`), 나머지는 무기한
* **PII/토큰 평문 금지:** 민감정보/리프레시 평문을 키/값에 넣지 않음(해시만 저장)
* **일괄 삭제/탐색 고려:** 공통 prefix를 잘 정의해서 `SCAN`, `DEL`이 쉬워야 함

---

## 1) 네임스페이스 테이블 (표준 Prefix)

| Prefix   | 의미                                | 예시                          | TTL       | 비고                          |
| -------- | --------------------------------- | --------------------------- | --------- | --------------------------- |
| `rtk:`   | **Refresh Token Key** (토큰 단위 레코드) | `rtk:{hash}`                | ✅ (SETEX) | Opaque 리프레시 해시의 상태(JSON) 저장 |
| `rtu:`   | **Refresh Token User Set**        | `rtu:{user_id}`             | ❌         | 유저별 활성 refresh 해시 집합(Set)   |
| `sess:`  | 세션/로그인 상태                         | `sess:{user_id}`            | ✅         | 클라 세션/짧은 인증 상태              |
| `cache:` | 일반 캐시                             | `cache:profile:{user_id}`   | ✅         | API/DB 결과 캐시                |
| `rate:`  | 레이트 리밋                            | `rate:{route}:{ip}`         | ✅         | 카운터/토큰 버킷                   |
| `lock:`  | 분산락                               | `lock:{resource}`           | ✅         | Lua/SET NX PX 조합으로 사용       |
| `q:`     | 큐/스트림                             | `q:email`                   | 상황별       | List/Stream 사용              |
| `job:`   | 잡 상태                              | `job:{id}`                  | 상황별       | 작업 메타데이터                    |
| `idemp:` | 멱등키                               | `idemp:{operation}:{nonce}` | ✅         | 재시도/중복 방지                   |
| `tmp:`   | 임시                                | `tmp:{purpose}:{id}`        | ✅         | 디버깅/이행용, 짧은 TTL             |
| `cfg:`   | 구성/피처플래그                          | `cfg:feature:{key}`         | ❌         | 설정/플래그                      |
| `feat:`  | 피처 토글 세트                          | `feat:enabled`              | ❌         | Set/Hash                    |
| `stats:` | 통계/집계                             | `stats:login:{yyyy-mm-dd}`  | ✅/❌       | Incr/HyperLogLog 등          |

---

## 2) 키 패턴 정의

### 2.1 일반 패턴

```
{env}:{namespace}:{resource}[:scope][:id][:qualifier]
```

* `env`: `prod|stg|dev`
* `namespace`: 기능 영역 (`rtk`, `rtu`, `cache`, `rate`...)
* `resource`: 구체 대상 (`user`, `profile`, `room`, `call-guide`...)
* `scope`: 추가 범위(옵션) — 예: 날짜/지역/버전
* `id`: 고유 식별자 (UUID/숫자/슬러그) — PII 금지
* `qualifier`: 세부 구분자 — 예: `meta`, `state`, `counter`

### 2.2 리프레시 토큰

* **토큰 단위:** `{env}:rtk:{hash}`

  * 값: JSON(`{"user_id":"...","iat":...,"exp":...}`)
  * TTL: `REFRESH_EXPIRES_SEC` (예: 30일)
  * 원자적 1회용 소모: `GETDEL {env}:rtk:{hash}`
* **유저 세트:** `{env}:rtu:{user_id}`

  * 멤버: `{hash}`
  * 로그아웃: `SMEMBERS → DEL {env}:rtk:* → DEL {env}:rtu:{user_id}`

---

## 3) 예시 모음

### 3.1 로그인/리프레시 회전

```text
dev:rtk:9a1d4f...           # 토큰 단위 키(SETEX)
dev:rtu:b2c1-uuid...        # 유저 세트(Set)

# 로그인 시:
SETEX dev:rtk:9a1d4f... TTL '{"user_id":"b2c1-uuid...","iat":...,"exp":...}'
SADD  dev:rtu:b2c1-uuid... 9a1d4f...

# 갱신(회전):
GETDEL dev:rtk:9a1d4f...
SREM   dev:rtu:b2c1-uuid... 9a1d4f...
SETEX  dev:rtk:7be0c2... TTL '{"user_id":"b2c1-uuid...","iat":...,"exp":...}'
SADD   dev:rtu:b2c1-uuid... 7be0c2...
```

### 3.2 캐시

```text
prod:cache:profile:b2c1-uuid...
EXPIRE prod:cache:profile:b2c1-uuid... 600  # 10분
```

### 3.3 레이트리밋

```text
stg:rate:/v1/auth/refresh:192.168.0.2
INCRBY stg:rate:/v1/auth/refresh:192.168.0.2 1
EXPIRE stg:rate:/v1/auth/refresh:192.168.0.2 60
```

### 3.4 분산락

```text
prod:lock:user:nickname:b2c1-uuid...  # SET key value NX PX 5000
```

---

## 4) 금지/주의 사항

* ❌ **민감정보/PII/토큰 평문**을 키/값에 저장 금지

  * 예: `rtk:<refresh_plain>` X → 반드시 **해시**만 (`sha256(hmac-pepper)`)
* ❌ 공백/특수문자/대문자/한글
* ❌ 키에 타임스탬프 남용 → 검색/정리가 어려움 (스코프로 날짜를 넣어야 할 때만)
* ❌ TTL 없는 대량 키 방치 → 주기적 정리 정책 필요
* ⚠️ 키 길이: 너무 길면 네트워크/메모리 비용 증가 → 200자 이하 유지

---

## 5) 운영 가이드

### 5.1 탐색/정리

```bash
# 안전 탐색
SCAN 0 MATCH "prod:rtk:*" COUNT 100
SMEMBERS prod:rtu:<user_id>

# 일괄 삭제(주의: 운영에서 KEYS는 지양, SCAN 사용)
EVAL "for i=1,#ARGV do redis.call('DEL', ARGV[i]) end return #ARGV" 0 prod:rtk:... prod:rtk:...
```

### 5.2 만료/TTL

* 만료가 필요한 키만 `SETEX`/`EXPIRE` 사용
* `rtk:`는 **항상 TTL 필수**
* `rtu:`는 TTL 없이 두되, 로그아웃/정리 스크립트에서 함께 삭제

### 5.3 Lua 원자 연산 (GET+DEL 대체)

Redis 6.2 미만 또는 원자성 강화가 필요할 때:

```lua
-- KEYS[1] = {env}:rtk:{hash}
local v = redis.call('GET', KEYS[1])
if v then redis.call('DEL', KEYS[1]) end
return v
```

### 5.4 모니터링/알람

* 키 수/메모리 사용량 모니터링
* `rtk:` hit-rate 급락 또는 `GETDEL` miss-rate 급증 → 탈취/재사용 시도 가능성

### 5.5 백업/영속화

* Refresh는 세션 성격 → **AOF(append only file)** + 디스크 볼륨 권장
* 장애 시 Redis가 초기화되면 **모든 refresh 무효** → 사용자 **재로그인** 허용 정책이어야 함

---

## 6) 마이그레이션/버전 전략

* 구조 변경 시 새 prefix 도입 후 **점진 이행**:

  * 예: `rtk:` → `rtk2:`
  * 일정 기간 양쪽 키를 읽되, 쓰기는 새 prefix로만
  * 이행 완료 후 구형 prefix 정리
* 테스트/스테이징/프로덕션 **환경 prefix** 일관 관리:

  * `dev:rtk:*`, `stg:rtk:*`, `prod:rtk:*`

---

## 7) 샘플 키 템플릿

```text
# Refresh
dev:rtk:{refresh_hash}
dev:rtu:{user_id}

# 세션/인증
prod:sess:{user_id}
prod:idemp:{operation}:{nonce}

# 캐시
stg:cache:{entity}:{id}
stg:cache:{entity}:{id}:{field}

# 레이트리밋
prod:rate:{route|bucket}:{scope}

# 락
prod:lock:{resource}[:{id}]
```

---

## 8) 체크리스트

* [ ] 소문자+숫자+`-`+`_`만 사용했는가?
* [ ] 공통 prefix로 **일괄 정리**가 가능한가?
* [ ] 민감정보/평문 토큰을 **절대 저장하지 않았는가?**
* [ ] TTL이 필요한 키에만 정확히 설정했는가?
* [ ] **환경 prefix**(`prod|stg|dev`)를 적용했는가?
* [ ] 운영 스크립트(로그아웃 일괄폐기/정리/모니터링)가 키 규칙에 의존하도록 했는가?
