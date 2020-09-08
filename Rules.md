## Team Rules

- 🕙  AM 10:00 스탠드업 미팅
- 매일 코드 리뷰 시간에 client-server 변경 사항 공유하고 확인 후에 merge 합니다. 
- 빠른 merge가 필요했던 경우 코드 리뷰 시간에 업데이트 사항을 알립니다.
- 함께 논의할 사항이나 질문이 있는 경우 회의 때 잊지 않고 다루기 위해 슬랙에 미리 올려두면 좋습니다. (간단한 키워드만 적기)

## Code rules

- 변수 camelCase 
- 함수 camelCase (동사 형태)
- 컴포넌트 PascalCase
- 스타일시트 camelCase

## Commit Rules

[좋은 git commit 메시지를 위한 영어 사전](https://blog.ull.im/engineering/2019/03/10/logs-on-git.html)
- 영문으로 커밋 메시지 제목을 작성하고, 필요에 따라 내용에 한글 설명을 덧붙입니다. (vim 에디터)
- 예시: 
 1. 올바르지 않은 동작을 고친 경우 `Fix calculation in process.uptime()`
 2. 오타 수정 `Fix typo in callback.cc`
 3. 코드 또는 문서 추가 `Add error description to Image onError callback`
 4. 코드 삭제 `Remove unused/useless/unnecessary variable (from...)`
 5. 코드 전면 수정 `Refactor thread life cycle management`
 6. 단순한 코드 추가 이상으로 하나의 기능을 구현 `Implement date object`
 7. 코드 이동 `Move function from header to source file`
 8. 이름 변경 `Rename node-report to report`

## PR

`Feature/21/기능`