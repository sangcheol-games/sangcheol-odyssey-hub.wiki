# Conventions

개발 시 지켜야 하는 규칙 모음입니다.  
(Branch Naming, Pull Request 규칙 포함)

---

## 📌 Branch Naming Convention

### 기본 규칙
1. **소문자만 사용**
2. **단어는 하이픈(-)으로 구분**
3. **prefix/** 필수
4. **뒤에는 issue번호-간단설명**

### Prefix 종류
| Prefix     | 설명 |
|------------|------|
| `feature/` | 신규 기능 개발 |
| `fix/`     | 버그 수정 |
| `hotfix/`  | 긴급 수정 |
| `refactor/`| 리팩토링 |
| `chore/`   | 설정/빌드/의존성 |
| `test/`    | 테스트 관련 |
| `docs/`    | 문서화 관련 |

### 예시
- `feature/120-user-authentication`
- `fix/88-login-timeout`
- `docs/200-update-readme`

---

## 📌 Pull Request Convention

### 언어 규칙
- **PR 제목(Title): 영어** → 형식: `[prefix] (#번호) short summary`  
  - 예) `[feature] (#120) add user authentication`
- **PR 본문(Body): 한글** → 변경 사항, 테스트 방법 등 작성
- **연결 이슈 필수**: `Closes #123` 또는 최소 `#123` 포함
- **main 직접 머지 금지**: main으로의 직접 push/merge 금지 (PR 통해서만 병합)

---

## 🔧 CI Enforcement

- **자동 라벨링**
  - 브랜치 prefix 기반 라벨 자동 부여 (`feature/`, `fix/`, `docs/` …)
  - 변경 파일 경로 기반 라벨 자동 부여 (`unity`, `fastapi`, `db`, `infra`, `ci`, `docs`, `test`)
  - (선택) 연결된 이슈의 라벨을 PR에도 동기화

- **최소 조건**
  - PR 제목/본문에 **이슈 참조 필수**: `Closes #123` 또는 `#123`
  - 저장소 설정에서 **`Require linked issue`** 워크플로를 **필수 상태 체크**로 지정
  - **main 직접 머지 금지**: Branch Protection Rule로 PR 필수/리뷰 필수/상태 체크 필수

---

## 🚢 Working Model (GitHub Flow)

1. **Issue 생성** → 작업 단위 정의
2. **브랜치 생성**: `prefix/이슈번호-설명` (예: `feature/120-user-authentication`)
3. **작업 & 커밋** → 이슈 참조
4. **PR 생성**: 제목(영어), 본문(한글), `Closes #123`
5. **리뷰 & 수정** → 승인 후 **Merge**
6. **main은 항상 배포 가능한 상태**, **직접 push/merge 금지**