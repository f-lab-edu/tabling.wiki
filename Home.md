# tabling wiki

테이블링 프로젝트의 **문화** 및 프로젝트를 진행하며 마주한 **문제**를 **문서화**하는 공간입니다.

## Convention
* 객체지향 설계를 위한 규칙 [▶](https://github.com/f-lab-edu/tabling/wiki/Convention#%EA%B0%9D%EC%B2%B4%EC%A7%80%ED%96%A5-%EC%84%A4%EA%B3%84)
* 커밋 메시지 규칙 [▶](https://github.com/f-lab-edu/tabling/wiki/Convention#commit-message)
* PR 규칙 [▶](https://github.com/f-lab-edu/tabling/wiki/Convention#pr-guideline)
* 코딩 스타일 [▶](https://github.com/f-lab-edu/tabling/wiki/Convention#java-coding-style)
* 빌더 패턴 규칙 [▶](https://github.com/f-lab-edu/tabling/wiki/Convention#builder-pattern)

## 트러블 슈팅
* Named lock을 활용해 대기 시스템에서 발생한 동시성 문제 해결 [▶](https://github.com/f-lab-edu/tabling/wiki/troubleshooting#named-lock%EC%9D%84-%ED%99%9C%EC%9A%A9%ED%95%B4-%EB%8C%80%EA%B8%B0-%EC%8B%9C%EC%8A%A4%ED%85%9C%EC%97%90%EC%84%9C-%EB%B0%9C%EC%83%9D%ED%95%9C-%EB%8F%99%EC%8B%9C%EC%84%B1-%EB%AC%B8%EC%A0%9C-%ED%95%B4%EA%B2%B0)
* Redis를 활용해 세션 불일치 현상 해결 [▶](https://github.com/f-lab-edu/tabling/wiki/troubleshooting#redis%EB%A5%BC-%ED%99%9C%EC%9A%A9%ED%95%B4-%EC%84%B8%EC%85%98-%EB%B6%88%EC%9D%BC%EC%B9%98-%ED%98%84%EC%83%81-%ED%95%B4%EA%B2%B0)
* Spring Security 없이 세션 인증 구현: 필터를 선택해서 구현 [▶](https://github.com/f-lab-edu/tabling/wiki/troubleshooting#spring-security-%EC%97%86%EC%9D%B4-%EC%84%B8%EC%85%98-%EC%9D%B8%EC%A6%9D-%EA%B5%AC%ED%98%84-%ED%95%84%ED%84%B0%EB%A5%BC-%EC%84%A0%ED%83%9D%ED%95%B4%EC%84%9C-%EA%B5%AC%ED%98%84)
* 테스트 전략: Mockist vs Classicist [▶](https://github.com/f-lab-edu/tabling/wiki/troubleshooting#%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%A0%84%EB%9E%B5-mockist-vs-classicist)
* 클라이언트에 의존하지 않는 API 설계 [▶](https://github.com/f-lab-edu/tabling/wiki/troubleshooting#%ED%81%B4%EB%9D%BC%EC%9D%B4%EC%96%B8%ED%8A%B8%EC%97%90-%EC%9D%98%EC%A1%B4%ED%95%98%EC%A7%80-%EC%95%8A%EB%8A%94-api-%EC%84%A4%EA%B3%84)
* DTO 관리 전략: 외부 클래스 vs 정적 중접 클래스 [▶](https://github.com/f-lab-edu/tabling/wiki/troubleshooting#dto-%EA%B4%80%EB%A6%AC-%EC%A0%84%EB%9E%B5-%EC%99%B8%EB%B6%80-%ED%81%B4%EB%9E%98%EC%8A%A4-vs-%EC%A0%95%EC%A0%81-%EC%A4%91%EC%A0%91-%ED%81%B4%EB%9E%98%EC%8A%A4)
* 로그 패턴: 일관성 vs 명확성 [▶](https://github.com/f-lab-edu/tabling/wiki/troubleshooting#%EB%A1%9C%EA%B7%B8-%ED%8C%A8%ED%84%B4-%EC%9D%BC%EA%B4%80%EC%84%B1-vs-%EB%AA%85%ED%99%95%EC%84%B1)

## 브랜치 전략
* github flow [▶](https://github.com/f-lab-edu/tabling/wiki/%EB%B8%8C%EB%9E%9C%EC%B9%98-%EC%A0%84%EB%9E%B5#github-flow)
* github flow를 선택한 이유 [▶](https://github.com/f-lab-edu/tabling/wiki/%EB%B8%8C%EB%9E%9C%EC%B9%98-%EC%A0%84%EB%9E%B5#github-flow%EB%A5%BC-%EC%84%A0%ED%83%9D%ED%95%9C-%EC%9D%B4%EC%9C%A0)

## 유스케이스
* 회원 기능 [▶](https://github.com/f-lab-edu/tabling/wiki/%EC%9C%A0%EC%8A%A4-%EC%BC%80%EC%9D%B4%EC%8A%A4#%ED%9A%8C%EC%9B%90-%EA%B8%B0%EB%8A%A5)
* 식당 기능 [▶](https://github.com/f-lab-edu/tabling/wiki/%EC%9C%A0%EC%8A%A4-%EC%BC%80%EC%9D%B4%EC%8A%A4#%EC%8B%9D%EB%8B%B9-%EA%B8%B0%EB%8A%A5)
* 줄서기 기능 [▶](https://github.com/f-lab-edu/tabling/wiki/%EC%9C%A0%EC%8A%A4-%EC%BC%80%EC%9D%B4%EC%8A%A4#%EC%A4%84%EC%84%9C%EA%B8%B0-%EA%B8%B0%EB%8A%A5)
* 게시글 기능 [▶](https://github.com/f-lab-edu/tabling/wiki/%EC%9C%A0%EC%8A%A4-%EC%BC%80%EC%9D%B4%EC%8A%A4#%EA%B2%8C%EC%8B%9C%EA%B8%80-%EA%B8%B0%EB%8A%A5)
* 통계 기능 [▶](https://github.com/f-lab-edu/tabling/wiki/%EC%9C%A0%EC%8A%A4-%EC%BC%80%EC%9D%B4%EC%8A%A4#%ED%86%B5%EA%B3%84-%EA%B8%B0%EB%8A%A5)
* 패널티 기능 [▶](https://github.com/f-lab-edu/tabling/wiki/%EC%9C%A0%EC%8A%A4-%EC%BC%80%EC%9D%B4%EC%8A%A4#%ED%8C%A8%EB%84%90%ED%8B%B0-%EA%B8%B0%EB%8A%A5)

## DB 설계 시, 고려 사항
* 논리적 삭제 VS 물리적 삭제 [▶](https://github.com/f-lab-edu/tabling/wiki/DB-%EC%84%A4%EA%B3%84#%EB%85%BC%EB%A6%AC%EC%A0%81-%EC%82%AD%EC%A0%9C-vs-%EB%AC%BC%EB%A6%AC%EC%A0%81-%EC%82%AD%EC%A0%9C)
* datetime VS timestamp [▶](https://github.com/f-lab-edu/tabling/wiki/DB-%EC%84%A4%EA%B3%84#datetime-vs-timestamp)

