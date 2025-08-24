# API-Unity-Guide

## 로그인 플로우 (모바일/Unity)

1. Google Sign-In SDK → ID Token 획득
2. 서버 `/v1/auth/google/verify-id-token` 요청
3. 서버에서 `access_token` 발급
4. Unity에서 Keychain/Keystore 등에 안전하게 저장
5. 이후 API 호출 시 Authorization 헤더 포함

## C# HttpClient 헬퍼 예시

```csharp
public async Task<T?> GetJsonAsync<T>(string path){ ... }
```

## 에러 처리 정책

* `401 Unauthorized` → ID Token 재검증, 실패 시 로그인 화면 복귀
* `422/409` → 닉네임 규칙 위반/중복 → UI 메시지 노출

## 닉네임 UI 가이드

* 입력 시 정규식 검증 (2\~16자)
* 불가 문자는 무음 처리
* 서버 에러 시 필드 하단에 메시지 노출
