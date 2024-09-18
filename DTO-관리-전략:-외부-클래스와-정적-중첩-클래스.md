# 개요

* 프로젝트 설계 단계에서 DTO 관리 전략으로 정적 중첩 클래스를 선택한 이유를 되짚어본다.
* 1년 간 프로젝트를 진행하면서 느낀 장단점을 정리해본다.

<br>
<br>
<br>

# 정적 중첩 클래스를 선택한 이유

* 가장 큰 이유는 **프로젝트 규모가 커질수록 클래스 파일이 많아지기 때문**이었다.
* CRUD를 기준으로 요청과 응답 DTO를 묶어서 관리하면, 클래스 파일 수를 두 배 줄일 수 있다.
```
// 외부 클래스 - 4개의 클래스 파일
WaitingAddRequest
WaitingAddResponse
WaitingFindRequest
WaitingFindResponse
      ...

// 정정 중첩 클래스 - 2개의 클래스 파일
WaitingAddDto.Request
WaitingAddDto.Response
WaitingFindDto.Request
WaitingFindDto.Response
      ...
```

<br>

## 프로젝트를 진행하며 느낀 장점

* 앞서 말했던 것처럼 클래스 파일이 많이 생기지 않아 좋았다.
* 주관적이지만 **그룹화를 통해 DTO의 용도를 더 명확하게 파악**할 수 있었다.
```
// 외부 클래스
WaitingFindRequest
WaitingFindReseponse
WaitingFindPageResponse

// 정정 중첩 클래스
WaitingFindDto.Request
WaitingFindDto.Response
WaitingFindDto.PageResponse
```


<br>

## 프로젝트를 진행하며 느낀 단점

* 하나의 클래스 파일이 **한 가지 이상의 책임**을 가진다.
  * CRUD 기능을 하나의 책임으로 볼 수도 있지만, 요청과 응답의 변경 주기가 다르다면 하나의 책임으로 볼 수 없다.
  * 예를 들어 Request는 거의 변경되지 않지만, Response가 자주 변경된다면 이를 두 가지 책임으로 구분해야 한다.
  * 하나의 정적 중첩 클래스 하위에 많은 DTO가 있다면, 유지보수하기 어려워진다.
* 애플리케이션 로딩 시점에 모든 DTO 파일이 로딩된다.
  * 결국 로딩될 파일이라도 최대한 시점을 늦추는 것이 좋다.

<br>
<br>
<br>

# 결론

* 지금 생각해보면 **패키지를 적절하게 구분하면 클래스 파일이 많이 생겨도 크게 부담되지 않을 것** 이라 생각한다.
* 또한 정적 중첩 클래스를 단순히 클래스 파일을 줄이는 용도로 사용하는 것은 좋은 선택이 아니라고 생각한다.
  * **정적 중첩 클래스는 의미상 강하게 연관되어야 하는 것들을 그룹화하는 것이 주목적**이라 생각한다.
* 따라서 **프로젝트의 규모가 커지면 외부 클래스로 전환하는 것도 고려**하는 것이 좋을 것 같다.
