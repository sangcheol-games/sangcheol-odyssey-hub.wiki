

# API-Sample-cURL

## Ping

```bash
curl http://localhost:8000/v1/ping/
```

## Google 로그인

```bash
curl -X POST http://localhost:8000/v1/auth/google/verify-id-token \
  -H "Content-Type: application/json" \
  -d '{"id_token":"<GOOGLE_ID_TOKEN>"}'
```

## 내 정보 조회

```bash
curl http://localhost:8000/v1/users/me \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

## 닉네임 설정

```bash
curl -X PATCH http://localhost:8000/v1/users/me/nickname \
  -H "Authorization: Bearer <ACCESS_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"nickname":"Sangcheol"}'
```
