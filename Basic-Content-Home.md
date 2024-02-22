# Shopping Mall Wiki
개발 시 참고할 사항을 정리해둔 Wiki입니다.

## 목차
1. Commit Message Convension
2. Pull Request Message Convension

## 1. Commit Message Convension
[참고한 레퍼런스](https://velog.io/@msung99/Git-Commit-Message-Convension)
```
[type] Subject                // 제목

body (option)                 // 본문

footer [#issueNumber]         // 꼬리말
```
type : 어떤 의도로 커밋하였는가
subject : 제목, 코드 변경사항에 대한 짧은 요약
body : 긴 설명이 필요한 경우 사용. 무엇을 왜 했는지 작성
footer : Issue tracker ID 명시 시 사용

### 1. tag 모음
- `feat` : 새로운 기능을 추가하는 경우
- `fix` : 버그를 고친경우
- `docs` : 문서를 수정한 경우
- `style` : 코드 포맷 변경, 세미콜론 누락, 코드 수정이 없는경우
- `refactor` : 코드 리펙토링
- `test` : 테스트 코드. 리펙토링 테스트 코드를 추가했을 때
- `chore` : 빌드 업무 수정, 패키지 매니저 수정
- `design` : CSS 등 사용자가 UI 디자인을 변경했을 때
- `rename` : 파일명(or 폴더명) 을 수정한 경우
- `remove` : 코드(파일) 의 삭제가 있을 때. "Clean", "Eliminate" 를 사용하기도 함

### 2. Subject : 제목은 간결하게 명령조로 시작한다.

> 예시 : [feat] userList의 column 추가

### 3. body
**무엇을 변경했는지** 또는 **왜 변경했는지** 설명하기

### 4. footer
`유형:#이슈 번호` 형식으로 작성한다.

### 5. 전체 예시
> feat : login 기능 추가
>
> 로그인 API 개발
>
> Resolves : #111      // issue 111을 해결
>
> Ref : #456           // issue 456를 참고해야 함
>
> Related to: #11, #45 // issue 11, 45가 해결되지 않음


## 2. Pull Request Message Convension 