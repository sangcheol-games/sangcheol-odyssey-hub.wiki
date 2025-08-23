# Development Workflow (GitHub Flow)

1) Issue 작성 → 작업 범위 정의
2) Branch 생성 → `feature/123-...` 등
3) 작업 & 테스트
4) Pull Request 생성
   - 제목: **영어** `[prefix] (#123) short summary`
   - 본문: **한글** (변경 사항 / 테스트 방법)
   - `Closes #123` 포함
5) 코드리뷰
6) 상태 체크 통과 → Merge
7) **main 직접 push/merge 금지** (Branch Protection Rule로 강제)

[Development-Workflow](Development-Workflow)