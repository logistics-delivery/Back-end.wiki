## 담당자

- 신다은

## 설명

- Gateway에서 로그인 후 발급된 JWT 토큰에서 
내부 Role값을 추출하여 인가처리를 진행하였으나 적용이되지않는 오류발생

## 요약

> 버그에 대해 자세히 설명하세요.
> 
- 기능: Gateway에서 로그인 후 발급된 JWT 토큰을 필터링한 후
- 버그: hasRole() 을 사용한 인가처리가 적용이되지않는 오류발생

## 스크린샷 / GIF / 동영상

![image](https://github.com/user-attachments/assets/d0e10015-0e20-42e7-8e6b-654308a1aca8) 

권한을 확인하지못해 401에러 발생

## 버그 재현 방법

### Where

- JwtAuthenticationFilter, SecurityConfig

### When

- JWT를 활용한 다른 서브모듈에서의 접근

### If

- hasRole()을 사용하여 권한을 확인할때

### Happen

- 권한인가가 적용되지않는 오류가 발생

## 추가 정보

- 출처 URL: [🔗](https://heesuk-ahn.github.io/spring/2019/08/11/spring-security-5-jwt-token-(2).html)

# 해결 과정

- @EnableWebFluxSecurity 를 사용해야하는 Gateway에서는 
ReactiveSecurityContextHolder를 사용하여 권한정보를 넣어주어야 한다는것을 알게됨

# 해결 방법
![image](https://github.com/user-attachments/assets/8ddfa39a-d8a3-46c8-9dfd-19040a520fc2)

JWT 필터링을 거쳐 필터가 반환될 때 ReactiveSecurityContextHolder에 권한정보를 추가하여 전달되도록 구현.
