# Outline
해당 프로젝트에서 OAuth는 `spring-boot-starter-oauth2-client`를 이용해서 구현하고 있다.

Spring SecuritConfig에서 다음과 같이 설정을 하고 있다.

```java
.and()
.oauth2Login()
.successHandler(oAuthAuthenticationSuccessHandler)
.userInfoEndpoint()
.userService(principalOauth2UserService);
```

# Processing Logic
- client에서 OAuth 로그인 Redirect 요청을 한다.
  - /oauth2/authorization/google
  - /oauth2/authorization/ft
  - 해당 URL들은 `spring-boot-starter-oauth2-client`의 default 값이며 SecurityConfig에서 수정 할 수 있다.
- client는 OAuth Server에서 제공하는 로그인 URL을 통해 로그인을 한다.
- 로그인이 성공하면 SecurityConfig에서 userService로 설정한 `PrincipalOauth2UserService`의 `loadUser`가 호출된다.
- `PrincipalOauth2UserService`에는 OAuth로 로그인한, OAuth 서비스의 계정 정보가 넘어온다.
- `PrincipalOauth2UserService`에서 소셜 로그인 정보를 통해 이미 회원가입이 된 유저인지, 회원가입이 된 유저인지, 연동을 하려는 요청인지를 파악한다.
- 이후 `PrincipalOauth2UserService`에서 `SecurityContextHolder`에 UserDetails가 성공적으로 담기게 되면(우리 서비스에서는 UserDetails를 상속한 PrincipalDetails가 담긴다. `SecurityContextHolder`에는 UserDetails만 담길 수 있다.) SecurityConfig에서 successHandler로 설정한 `OAuthAuthenticationSuccessHandler`의 `onAuthenticationSuccess`가 호출된다.
- `OAuthAuthenticationSuccessHandler` 요청별로 분기를 타서 리다이렉트 시켜준다.

# Tables
- `SocialLogin`: 소셜 로그인 정보들이 담기는 테이블

# Classes
- `PrincipalOauth2UserService`: 로그인 성공 후 소셜 로그인 정보를 받고 처리를 하는 클래스
- `OAuthAuthenticationSuccessHandler`: `PrincipalOauth2UserService`에서 성공적으로 처리가 되었을때 사용되는 클래스
- `OAuth2UserInfo` 및 implementations: 여러 OAuth를 지원하는 서비스이므로 로그인 정보들을 담는 인터페이스를 하나 만들고 OAuth 별로 구현체를 달리하여 관리함
- `PrincipalDetails`: `UserDetails`를 상속한 클래스. OAuth 정보들을 포햠하여 `SecurityContextHolder`에 올리기 위해 구현함
