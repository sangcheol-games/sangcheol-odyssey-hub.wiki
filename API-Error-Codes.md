# API-Error-Codes

## 에러 코드 목록

* NICKNAME\_ALREADY\_SET
* NICKNAME\_CONFLICT
* USER\_NOT\_FOUND
* INVALID\_UID
* INVALID\_NICKNAME
* IDENTITY\_CONFLICT
* PROVIDER\_ALREADY\_LINKED

## 에러 응답 포맷 예시

```json
{
  "detail": "닉네임은 1회만 변경 가능합니다",
  "code": "NICKNAME_ALREADY_SET",
  "error_details": {}
}
```
