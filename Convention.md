# 객체지향 설계

### 🥇1순위(반드시 지키자)

- 하나의 메서드에서 들여쓰기는 2단계까지만 허용한다.
- else 키워드는 사용하지 않는다.
- setter/property를 사용하지 않는다.
- 과도하게 줄여 쓰지 않는다.
- 의미가 중복되는 단어를 사용하지 않는다.

### 🥈2순위(웬만해선 지키도록 하자)

- 일급 컬렉션을 사용한다.
- 한 줄에 점은 하나만 찍는다. (단, 메서드 체이닝은 제외)

### 🥉3순위(지키도록 노력해보자)

- 메서드는 15줄 이내로 작성한다.
- 모든 entity를 작게 유지한다.

# java coding style

* [네이버 스타일](https://naver.github.io/hackday-conventions-java/)
* IntelliJ Fomatter 적용
* Checkstyle 적용

# builder pattern

* 매개변수가 3개 이상일 경우 적용
* 매개변수가 2개라도 타입이 같다면 적용

# commit message

**기본적으로 한글로 작성하며, 간단한 명사의 경우 영어를 사용할 수 있다.**

```java
<type>: <title>(<#issueNumber>)

body[optional]
- description
- description

footer[optional]
```

### type

- feat: 기능 추가
- fix: 버그 수정
- docs: 문서 수정
- style: 코드 포맷 변경
- refactor: 프로덕션 코드 리팩터링
- test: 테스트 관련 작업
- chore: 프로젝트 설정 관련 작업

### title

- :(콜론) 뒤 공백 하나를 두고 작성한다.
- 50자 이내로 작성한다.
- 마지막 소괄호 사이 이슈 번호를 기입한다.

### body

- 부연 설명이 필요한 경우, 선택적으로 작성한다.
- ‘-’ 을 시작으로 한 문장씩 작성한다.
- 각 문장의 길이는 72자 이내로 작성한다.

### footer

- 이슈 트래킹이 필요한 경우, 선택적으로 작성한다.
- ‘유형: #이슈 번호’ 형식으로 작성한다.
- 여러 개의 이슈 번호는 쉼표(,)로 구분한다.

# PR guideline

```
[#<issueNumber>] <title>

<PR Template>
```

- 작업을 완료한 후, 요청한다. (단, 불가피한 경우 작업 중(WIP)임을 명시한다.)
- 프로젝트 convention을 준수한다.
- 최대한 작은 단위로 구분한다. (1000line 이하)
    - 짧은 주기의 PR로 신속한 피드백 가능
    - 작은 단위로 정확한 리뷰 가능
    - 테스트 코드에서 사용하는 Mock json은 별도의 파일로 관리한다.