# 개요

* 새로운 Java LTS 버전이 출시됨에 따라 마이그레이션을 결정한다.
* Java21의 주요 기능인 Virtual thread를 적용해보고, Platform thread와 어떤 차이가 있는지 알아본다.

<br>
<br>
<br>

# 마이그레이션 과정

* 규모가 작은 프로젝트라 마이그레이션에 큰 어려움은 없었다.
* [가이드](https://docs.oracle.com/en/java/javase/21/migrate/index.html)를 참고해 문제가 없는 것을 확인하고 마이그레이션을 진행한다.

<br>
<br>
<br>

## 변경사항
#### Java 버전 변경
```properties
// build.gradle

// before
java {
    sourceCompatibility = '17'
}

// after
java {
    sourceCompatibility = '21'
}
```

#### 스프링 버전 변경
```properties
// build.gradle

// before
plugins {
    id 'org.springframework.boot' version '3.1.3'
    id 'io.spring.dependency-management' version '1.1.3'
}

// after
plugins {
    id 'org.springframework.boot' version '3.3.1'
    id 'io.spring.dependency-management' version '1.1.5'
}
```

#### gradle 버전 변경
```properties
// gradle-wrapper.properties

// before
distributionUrl=https\://services.gradle.org/distributions/gradle-8.2.1-bin.zip

// after
distributionUrl=https\://services.gradle.org/distributions/gradle-8.8-bin.zip
```

<br>
<br>
<br>

# 성능 테스트: Virtual thread vs Platform thread

### 목표

* 두 가지 방식의 **처리 속도를 측정**하고 비교한다.
* 두 가지 방식의 **자원 사용량을 측정**하고 비교한다.

<br>

### 테스트 환경

#### 하드웨어

```
* CPU
  * Intel(R) Core(TM)i7-11600H @ 2.90GHz
  * 코어: 6
  * 논리 프로세서: 12
* 메모리: 32.0GB (RAM)
```

#### 소프트웨어

```
* OS: Windows 10
* JVM
  * JDK: Eclipse Temurin 21.0.3
  * GC: G1 GC
  * 힙 크기: 최소 8MB, 초기 508MB, 최대 8,128MB
```

#### 애플리케이션 환경

```
* Virtual Threads: On / Off
* Tomcat thread
  * min-spare: 10
  * max: 200
* HikariCP maximum-pool-size: 140
```

#### 데이터베이스 환경

```
* DB: MySQL 8.0.38
* max-connections: 151
```

#### 테스트 세부 사항

```
* 테스트 도구: k6
* 가상 유저: 150
* 지속 시간: 60s
```

<br>

### 시나리오
```
1. 30000명의 사용자 중 무작위 한 명이 로그인한다.
2. 응답을 받았다면 1초 대기 후 다시 로그인을 시도한다.
```

<br>

## 테스트 결과

* CPU usage, live thread는 최대치를 비교한다.

### Virtual thread

```java
1. avg=289.5ms  p(90)=312.02ms p(95)=354.52ms CPU usage=97% live thread=49 success=7,010
2. avg=276.87ms p(90)=304.48ms p(95)=322.89ms CPU usage=97% live thread=49 success=7,080
3. avg=330.41ms p(90)=379.67ms p(95)=419.43ms CPU usage=97% live thread=48 success=6,793
```

### Platform thread

```java
1. avg=523.81ms p(90)=963.91ms p(95)=1,050ms CPU usage=80% live thread=165 success=5,846
2. avg=502.37ms p(90)=886.91ms p(95)=1,040ms CPU usage=87% live thread=185 success=5,927
3. avg=578.66ms p(90)=1,030ms  p(95)=1,170ms CPU usage=81% live thread=185 success=5,651
```

<br>

## 결과 분석

### 두 가지 스레드의 평균
```java
virtual thread.  avg=298.92ms p(90)=332.05ms p(95)=365.61ms CPU usage=97% live thread=49  success=6,961
platform thread. avg=534.94ms p(90)=960.27ms p(95)=1,086ms  CPU usage=83% live thread=178 success=5,808
```

* Platform thread에 비해 **Virtual thread가 훨씬 더 높은 처리 속도**를 보여준다.
  * avg: **44.12% 향상**
  * p(90): **65.42% 향상**
  * p(95): **66.33% 향상**
* CPU usage는 83% -> 97%로 **Virtual thread가 16.87% 더 많이 사용**한다.
* live thread 수는 178 -> 49로 **Virtual thread가 72.47% 더 적게 사용**한다.

<br>
<br>
<br>

# 결론
* Virtual thread를 사용하면, **기존 하드웨어를 유지한 상태로 처리 속도를 향상할 수 있는 것이 큰 장점**이다.
* 하지만 Platform thread에 비해 **CPU 사용량이 높기 때문에 CPU-bound 작업이 많은 서비스라면 신중하게 결정**해야 한다.
* 현재 프로젝트에는 CPU-bound 작업이 적기 때문에 Virtual thread를 도입한다.