## 담당자

이용재

## 설명

- QueryDSL 사용 시 Q파일 인식 및 import 오류 문제

## 요약

> 버그에 대해 자세히 설명하세요.

- 기능: QueryDSL을 사용해 JPA 엔티티를 기반으로 동적 쿼리 작성
- 버그: Q파일은 생성되지만, 해당 파일 내에서 엔티티 클래스를 import하지 못하거나 IntelliJ에서 빨간 줄이 발생하는 문제

## 스크린샷 / GIF / 동영상
![스크린샷 2025-03-23 171138](https://github.com/user-attachments/assets/c0e7c62c-dba8-4bbf-8112-ce3ab2e6bb97)
![스크린샷 2025-03-23 180934](https://github.com/user-attachments/assets/012f0f26-099b-4fac-8489-eb5f01925aab)
![스크린샷 2025-03-23 205333](https://github.com/user-attachments/assets/67044942-c82a-411e-a647-79c4e4c608b2)


## 버그 재현 방법

### Where

- Order Entity Class
- QueryDSL Q타입 (QOrder)

### When

- Gradle 빌드 후 Q파일이 생성되었지만 IntelliJ에서 인식을 못할 때

### If
- Jakarta 전환 미완료 상태
- APT 설정 불완전
- IntelliJ 캐시 문제

### Happen
- Q파일에서 Order 클래스를 import하지 못하고 빨간 줄이 생김
- dsl.* 관련 import도 인식하지 못함

## 추가 정보
- 출처 URL: [🔗](https://velog.io/@jae-jang/Querydsl-Q-%ED%83%80%EC%9E%85-%ED%81%B4%EB%9E%98%EC%8A%A4-import-%EC%95%88%EB%90%A8-%ED%95%B4%EA%B2%B0-%EB%B0%A9%EB%B2%95)


## 해결 과정
build/generated/querydsl를 IntelliJ가 인식하지 못함
Gradle 설정이 불완전하거나 APT 설정 누락
IntelliJ의 캐시 문제
build system이 IntelliJ로 되어 있어 Q파일 import가 되지 않음

## 해결 방법

* Gradle 설정

`implementation 'com.querydsl:querydsl-jpa:5.1.0:jakarta'`

`annotationProcessor 'com.querydsl:querydsl-apt:5.1.0:jakarta'`

`annotationProcessor 'jakarta.persistence:jakarta.persistence-api'`

`annotationProcessor 'jakarta.annotation:jakarta.annotation-api'`

`def querydslDir = "$buildDir/generated/querydsl"`

`tasks.withType(JavaCompile).configureEach {`
    `options.annotationProcessorGeneratedSourcesDirectory = file(querydslDir)`
`}`

`sourceSets {`
    `main {`
        `java {`
            `srcDirs += querydslDir`
        `}`
    `}`
`}`

* 엔티티 클래스에 @QueryEntity 추가

* IntelliJ 설정
build/generated/querydsl 우클릭 → Mark Directory as → Generated Sources Root
그래도 빨간줄이 생기면:
File → Invalidate Caches / Restart → Invalidate and Restart

# 최종 해결책
Q파일은 생성되지만 import 오류 발생 시 → Settings > Build, Execution, Deployment > Build Tools > Gradle에서 Build and run using과 Run tests using을 모두 Gradle로 설정할 것